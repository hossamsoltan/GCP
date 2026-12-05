# GCP Organization Logging to On-Premises Splunk

## 1. Objective

Centralize Google Cloud Platform (GCP) logs from the organization and
its child projects in an on-premises Splunk Enterprise instance.

The design uses an organization-level Cloud Logging sink to route
matching log entries to a central Pub/Sub topic. Splunk reads the
Pub/Sub subscription through the Splunk Add-on for Google Cloud
Platform.

## 2. Architecture and service responsibilities

``` text
GCP Organization
  └── Cloud Logging
       └── Organization-level aggregated Log Sink
            └── Pub/Sub Topic: gcp-org-logs-topic
                 └── Pull Subscription: splunk-pull-sub
                      └── Splunk Add-on for Google Cloud Platform
                           └── Splunk Index: gcp_logs
```

  -----------------------------------------------------------------------
  Component               Responsibility          Why it is used
  ----------------------- ----------------------- -----------------------
  Cloud Logging           Collects logs generated Provides the central
                          by GCP services and     source of GCP
                          resources.              operational and audit
                                                  log entries.

  Logs Router /           Selects and routes      Avoids creating a
  aggregated sink         matching log entries    separate export sink in
                          from the organization   every project.
                          and child resources.    

  Pub/Sub topic           Receives log messages   Decouples GCP log
                          exported by the sink.   production from Splunk
                                                  ingestion.

  Pub/Sub pull            Holds messages for a    Allows Splunk to pull
  subscription            consumer to retrieve.   messages and
                                                  acknowledge successful
                                                  processing.

  IAM                     Grants the sink and     Secures publishing and
                          Splunk reader only the  consumption.
                          permissions they need.  

  Splunk Add-on for       Authenticates to GCP    Connects Splunk to the
  Google Cloud Platform   and reads Pub/Sub       GCP ingestion pipeline.
                          messages.               

  Splunk index            Stores the ingested GCP Separates GCP data for
  (`gcp_logs`)            events.                 searching, dashboards,
                                                  alerts, and retention
                                                  policies.
  -----------------------------------------------------------------------

## 3. Configuration values

### Central logging project

-   Project ID: `gcp-central-logging-lab`
-   APIs enabled:
    -   Cloud Logging API
    -   Pub/Sub API
    -   Cloud Monitoring API

### Pub/Sub

-   Topic: `gcp-org-logs-topic`
-   Subscription: `splunk-pull-sub`
-   Delivery type: Pull
-   Message retention: 7 days
-   Acknowledgment deadline: 60 seconds
-   Subscription expiration: Never
-   Retry policy: Retry immediately
-   Dead lettering: Disabled
-   Message ordering: Disabled
-   Exactly-once delivery: Disabled

### Organization sink

-   Sink name: `org-all-logs-to-splunk`
-   Destination:
    `pubsub.googleapis.com/projects/gcp-central-logging-lab/topics/gcp-org-logs-topic`
-   Scope: Organization and child resources
-   Inclusion filter: Empty
-   Exclusion filters: None
-   Intercepting: Disabled

### IAM identities and roles

-   Sink writer identity observed in the lab:
    `serviceAccount:service-776704726592@gcp-sa-logging.iam.gserviceaccount.com`
-   Splunk reader service account:
    `splunk-gcp-reader@gcp-central-logging-lab.iam.gserviceaccount.com`
-   Sink writer role on the topic: `roles/pubsub.publisher`
-   Splunk reader role on the subscription: `roles/pubsub.subscriber`
-   Additional role, if required for subscription discovery by the
    add-on: `roles/pubsub.viewer` on the central logging project
-   Organization-level role required to create the aggregated sink:
    `roles/logging.configWriter`

> **Important:** Use the actual Writer Identity displayed in the sink
> details. Verify it before granting access; do not rely on a copied
> example if the sink is recreated.

### Splunk

-   Splunk Web: `http://localhost:8000` (use the actual Splunk server
    address when accessing remotely)
-   Index: `gcp_logs`
-   Input name: `gcp-organization-logs`
-   Add-on: Splunk Add-on for Google Cloud Platform
-   Pub/Sub region in the add-on: `Global`
-   Lab index size limit: 20,000 MB
-   Lab index paths:
    -   Home: `D:\SplunkData\gcp_logs\db`
    -   Cold: `D:\SplunkData\gcp_logs\colddb`
    -   Thawed: `D:\SplunkData\gcp_logs\thaweddb`

The 20 GB limit is a lab setting, not a production sizing
recommendation.

------------------------------------------------------------------------

# 4. Implementation procedure

Follow the steps in this order. Complete and validate the GCP pipeline
before configuring Splunk. This isolates GCP routing/IAM issues from
Splunk-side issues.

## Step 1 --- Prepare the central logging project

**Purpose:** Provide one dedicated project to host the Pub/Sub resources
and Splunk reader identity.

1.  Select project `gcp-central-logging-lab`.
2.  Confirm that the following APIs are enabled:
    -   Cloud Logging API
    -   Pub/Sub API
    -   Cloud Monitoring API
3.  Set the active project in Cloud Shell:

``` bash
gcloud config set project gcp-central-logging-lab
```

**Validation:** Confirm the command reports `gcp-central-logging-lab` as
the active project.

## Step 2 --- Create the Pub/Sub topic

**Service:** Pub/Sub Topic\
**Purpose:** Receive log messages exported by the organization-level
sink.

1.  In the GCP Console, open **Pub/Sub → Topics**.
2.  Confirm the selected project is `gcp-central-logging-lab`.
3.  Create topic `gcp-org-logs-topic`.
4.  Use these settings:
    -   Add a default subscription: Disabled
    -   Message retention on topic: Disabled
    -   Schema: None
    -   Encryption: Google-managed key
5.  Leave other settings at their defaults.

**Validation:** Confirm that `gcp-org-logs-topic` exists in the central
logging project.

**Optional storage-policy note:** The original lab notes mention a topic
message-storage policy restricted to `me-central2`. This is not the same
as the Pub/Sub subscription's region setting. Apply a topic storage
policy only if it is an explicit organizational or data-residency
requirement, and confirm the required allowed regions before creating or
changing the topic. The lab topic was created without a configured
topic-level storage policy.

## Step 3 --- Create the pull subscription

**Service:** Pub/Sub Subscription\
**Purpose:** Provide Splunk with a durable pull endpoint for reading
topic messages.

1.  Open **Pub/Sub → Subscriptions** in `gcp-central-logging-lab`.
2.  Create subscription `splunk-pull-sub`.
3.  Select topic `gcp-org-logs-topic`.
4.  Configure:
    -   Delivery type: Pull
    -   Message retention: 7 days
    -   Acknowledgment deadline: 60 seconds
    -   Expiration: Never expire
    -   Retry policy: Retry immediately
    -   Dead lettering: Disabled
    -   Message ordering: Disabled
    -   Exactly-once delivery: Disabled
    -   Retain acknowledged messages: Disabled
5.  Leave other settings at their defaults.

**Validation:** Confirm the subscription exists and references the
correct topic.

## Step 4 --- Obtain organization-level permission to create the sink

**Service:** Cloud IAM\
**Purpose:** Allow the authorized administrator to create an
organization-level aggregated logging sink.

Creating a sink at the organization level requires organization-level
permissions. The lab notes used `roles/logging.configWriter`.

1.  Ask an Organization IAM administrator to grant the required role to
    the administrator account that will create the sink.
2.  Grant `Logs Configuration Writer` (`roles/logging.configWriter`) at
    the organization resource, not merely on the central logging
    project.
3.  In the lab, the account used for this permission was
    `admin@hossamsultan.com`.

**Validation:** The account can open the organization-level Logs Router
and create a sink.

> If you do not have organization IAM permissions, this is an
> administrator prerequisite. Project-level permissions in
> `gcp-central-logging-lab` do not replace organization-level
> permission.

## Step 5 --- Create the organization-level aggregated log sink

**Service:** Cloud Logging -- Logs Router\
**Purpose:** Export eligible logs from the organization and its child
projects to the central Pub/Sub topic.

1.  Open **Logging → Logs Router**.
2.  Use the resource selector to select the organization
    `hossamsultan.com`.
3.  Do **not** select `gcp-central-logging-lab` as the source.
4.  Review existing sinks. Do not modify or delete `_Required`,
    `_Default`, or other existing sinks.
5.  Create a new sink with:
    -   Name: `org-all-logs-to-splunk`
    -   Description:
        `Centralize GCP organization logs and audit events for on-premises Splunk`
6.  Select destination service **Cloud Pub/Sub topic**.
7.  Select:
    -   Project: `gcp-central-logging-lab`
    -   Topic: `gcp-org-logs-topic`
8.  Enable the option to include logs ingested by this organization and
    all child resources.
9.  Leave the inclusion filter empty to route all eligible entries.
10. Leave exclusion filters empty.
11. Keep **Intercepting** disabled so the sink does not intercept
    child-project logs or disrupt their existing routing.
12. Create the sink.

**Validation:** Open the sink details and confirm: - The sink exists at
the organization level. - The destination is the central topic. - It
includes child resources. - Intercepting is disabled. - A Writer
Identity has been generated.

## Step 6 --- Grant the sink Writer Identity permission to publish

**Service:** Cloud IAM + Pub/Sub\
**Purpose:** Authorize Cloud Logging to publish routed log messages to
the topic.

1.  Open the details of `org-all-logs-to-splunk`.
2.  Copy its exact **Writer Identity**.
3.  Switch to project `gcp-central-logging-lab`.
4.  Open **Pub/Sub → Topics → gcp-org-logs-topic → Permissions**.
5.  Grant access to the sink Writer Identity.
    -   If the console does not accept the `serviceAccount:` prefix,
        enter the service account email without that prefix.
6.  Assign `Pub/Sub Publisher` (`roles/pubsub.publisher`) directly on
    the topic.
7.  Save.

**Validation:** Confirm the Writer Identity appears in the topic's
permissions with `roles/pubsub.publisher`.

**Least-privilege note:** Grant the role on the topic rather than across
the whole project.

## Step 7 --- Verify organization log routing before configuring Splunk

**Service:** Cloud Logging + Pub/Sub\
**Purpose:** Prove that the sink can route logs into the central topic
before introducing Splunk as another possible failure point.

### 7.1 Generate a controlled test entry

Run in Cloud Shell:

``` bash
gcloud logging write splunk-org-test "Organization logging test from test-resources-513008" --severity=NOTICE --project=test-resources-513008
```

This creates a test log entry in the specified project's Cloud Logging.
It is a routing test; it is **not** itself an Admin Activity audit
event.

### 7.2 Pull messages from the subscription

Run:

``` bash
gcloud pubsub subscriptions pull splunk-pull-sub --project=gcp-central-logging-lab --limit=20 --auto-ack
```

Check the returned messages for the test entry.

> `--auto-ack` acknowledges messages returned by this test command. Use
> it only for deliberate validation. If you want to inspect messages
> without acknowledging them, omit `--auto-ack` and manage
> acknowledgments appropriately.

### 7.3 Validate more than one child project

Repeat the logging-write test in each project that should be covered.
For example:

``` bash
gcloud logging write splunk-org-test "Logging test from Hub Security Project" --severity=NOTICE --project=gcp-hub-security-2026
```

``` bash
gcloud logging write splunk-org-test "Logging test from Shared VPC Host Project" --severity=NOTICE --project=gcp-network-host-2026
```

Use the exact project IDs from your organization for any additional
projects.

**Validation:** Confirm that messages from the tested projects arrive
through the same central subscription.

**Important distinction:** These controlled entries prove the
organization sink and Pub/Sub route are working. They do not prove that
every audit-log category is enabled or that every expected service is
generating logs. Review the organization's audit logging configuration
separately, particularly Data Access audit logs, which may require
explicit enablement and can increase ingestion volume and cost.

## Step 8 --- Create the Splunk reader service account

**Service:** Google Cloud IAM Service Account\
**Purpose:** Give Splunk a dedicated identity for consuming messages
from the central subscription.

1.  In project `gcp-central-logging-lab`, open **IAM & Admin → Service
    Accounts**.
2.  Create:
    -   Name: `splunk-gcp-reader`
    -   ID: `splunk-gcp-reader`
    -   Description:
        `Read centralized GCP organization logs from Pub/Sub for on-premises Splunk`
3.  Do not grant broad project roles during creation.
4.  Finish creating the service account.

**Validation:** Confirm this service account exists:

``` text
splunk-gcp-reader@gcp-central-logging-lab.iam.gserviceaccount.com
```

## Step 9 --- Grant the Splunk reader its Pub/Sub permissions

**Service:** Pub/Sub IAM\
**Purpose:** Allow Splunk to consume messages without giving it
publishing or administrative permissions.

1.  Open **Pub/Sub → Subscriptions → splunk-pull-sub → Permissions**.
2.  Add principal:
    `splunk-gcp-reader@gcp-central-logging-lab.iam.gserviceaccount.com`
3.  Assign `Pub/Sub Subscriber` (`roles/pubsub.subscriber`) on this
    subscription.
4.  Save.

If the Splunk add-on needs to discover/list subscriptions and reports a
permission error, also grant `Pub/Sub Viewer` (`roles/pubsub.viewer`) on
the central logging project. This was added during lab troubleshooting.
Do not grant it pre-emptively if the add-on works with the
subscription-level Subscriber permission alone.

**Validation:** Confirm the reader has Subscriber on `splunk-pull-sub`.
If required, confirm Viewer is scoped to the central logging project.

## Step 10 --- Create the Splunk index

**Service:** Splunk Enterprise Indexer\
**Purpose:** Store GCP events separately from other Splunk data.

1.  Open Splunk Web on the Splunk server.
2.  Navigate to **Settings → Indexes → New Index**.
3.  Configure:
    -   Index name: `gcp_logs`
    -   Data type: Events
    -   Home path: `D:\SplunkData\gcp_logs\db`
    -   Cold path: `D:\SplunkData\gcp_logs\colddb`
    -   Thawed path: `D:\SplunkData\gcp_logs\thaweddb`
    -   Maximum index size: `20000 MB` (lab value)
4.  Leave other settings at their defaults.
5.  Save.
6.  Confirm `gcp_logs` is enabled.

**Production consideration:** Confirm the target directories exist, the
Splunk service account can write to them, and the disk has sufficient
capacity. Size the index and retention based on measured daily
ingestion, retention requirements, and available storage. Do not copy
the 20 GB lab limit into production without capacity planning.

## Step 11 --- Install the Splunk Google Cloud add-on

**Service:** Splunk Add-on for Google Cloud Platform\
**Purpose:** Provide the supported input and authentication
configuration for reading GCP Pub/Sub messages.

1.  Download the official add-on from Splunkbase:
    https://splunkbase.splunk.com/app/3088
2.  Install it in the Splunk environment according to your Splunk
    deployment topology.
3.  Restart Splunk if the installation requests it.
4.  Confirm the add-on is available.

**Production consideration:** In a distributed Splunk deployment,
install/configure the add-on on the appropriate data collection tier
according to the add-on's current deployment guidance. Do not assume
that installing it only on a search head will provide the correct
ingestion architecture.

## Step 12 --- Configure Google Cloud authentication in Splunk

**Service:** Splunk Add-on credentials + GCP IAM\
**Purpose:** Let the add-on authenticate as `splunk-gcp-reader`.

1.  Open the add-on's **Configuration → Google Credentials** page.
2.  Select **Add**.
3.  Configure:
    -   Name: `splunk-gcp-reader`
    -   Account type: Service Account
    -   Google Cloud environment: Commercial Google Cloud
    -   Allowed Resource Locations: Leave empty unless required by
        policy
    -   Allowed BigQuery Locations: Leave empty unless required by
        policy
    -   Google API Endpoints: `{}` unless your environment requires
        custom endpoints
4.  Supply credentials for:
    `splunk-gcp-reader@gcp-central-logging-lab.iam.gserviceaccount.com`
5.  Save the credential configuration.

### Authentication choice

-   **Lab method:** A service-account JSON key can be used for initial
    testing if permitted by your organization's security policy. Create
    a JSON key from the service account's **Keys** tab and enter the
    complete JSON credential content in the add-on's credentials field.
-   **Production preference:** Prefer Workload Identity Federation or
    another keyless, organization-approved authentication method where
    supported by the Splunk add-on and deployment environment.
-   If a JSON key is unavoidable, restrict the service account, protect
    the key as a secret, limit who can access it, rotate it, and never
    commit it to Git or store it in the repository.

**Validation:** The add-on should save the credential without an
authentication error.

## Step 13 --- Create and enable the Pub/Sub input

**Service:** Splunk Add-on for Google Cloud Platform\
**Purpose:** Poll the central subscription and write retrieved events to
the `gcp_logs` index.

1.  Open the add-on's **Inputs** page.
2.  Select **Create New Input**.
3.  Choose **Cloud Pub/Sub**, not Cloud Pub/Sub Lite.
4.  Configure:
    -   Input name: `gcp-organization-logs`
    -   Google credentials: `splunk-gcp-reader`
    -   Project ID: `gcp-central-logging-lab`
    -   Pub/Sub subscription: `splunk-pull-sub`
    -   Index: `gcp_logs`
    -   Pub/Sub region: `Global`
    -   Status: Enabled
5.  Save the input.

**Validation:** Confirm the input is enabled and does not report
authentication, permission, subscription, or ingestion errors.

## Step 14 --- Verify events in Splunk

**Service:** Splunk Search\
**Purpose:** Confirm that messages have moved through the complete
pipeline and are searchable.

1.  Open Splunk Search.
2.  Search the target index:

``` spl
index=gcp_logs
```

3.  Search for the controlled test event:

``` spl
index=gcp_logs "splunk-org-test"
```

4.  Confirm that events from the tested GCP projects are present.
5.  Inspect event fields and timestamps to confirm that the data is
    being parsed and indexed as expected.

**End-to-end success criteria:**

-   Organization-level sink exists and includes child projects.
-   Sink Writer Identity has Publisher on the central topic.
-   Test messages arrive in `splunk-pull-sub`.
-   Splunk reader has the required subscription permissions.
-   Splunk add-on input is enabled without errors.
-   Events are searchable in `index=gcp_logs`.

------------------------------------------------------------------------

# 5. Troubleshooting sequence

Use this order to avoid repeating steps or changing working components
unnecessarily.

1.  **No messages in Pub/Sub**
    -   Confirm the sink is created at the organization resource, not
        the central project.
    -   Confirm the child-resource inclusion option is enabled.
    -   Confirm the destination topic is correct.
    -   Confirm the sink Writer Identity has `roles/pubsub.publisher` on
        that topic.
    -   Generate a new controlled test log and pull again.
2.  **Sink creation is denied**
    -   Confirm the creating account has `roles/logging.configWriter` at
        the organization level.
    -   Ask an Organization IAM administrator to grant it if necessary.
    -   Project-level IAM on the central logging project is not
        sufficient for organization-level sink creation.
3.  **Splunk cannot access the subscription**
    -   Confirm the configured service account email is correct.
    -   Confirm `roles/pubsub.subscriber` is granted on
        `splunk-pull-sub`.
    -   If the add-on specifically reports a subscription discovery/list
        permission error, grant `roles/pubsub.viewer` on the central
        logging project and retry.
    -   Recheck the add-on's selected project and subscription ID.
4.  **Splunk authentication fails**
    -   Confirm the selected credential entry is `splunk-gcp-reader`.
    -   Confirm the credential belongs to the same service account that
        has Pub/Sub permissions.
    -   If using a JSON key, verify that the complete JSON was entered
        and that the key is still valid and not disabled.
    -   For production, prefer a supported keyless authentication
        method.
5.  **Messages arrive in Pub/Sub but not in Splunk**
    -   Confirm the add-on is installed and the Splunk service restart
        completed if required.
    -   Confirm the input type is Cloud Pub/Sub, not Pub/Sub Lite.
    -   Confirm the input is enabled and uses `splunk-pull-sub`.
    -   Confirm the destination index `gcp_logs` exists and is enabled.
    -   Review the add-on and Splunk logs for input, authentication,
        permission, or indexing errors.
6.  **Test event is not found in Splunk**
    -   First check whether it is still available in Pub/Sub.
    -   If the subscription message was acknowledged, it may no longer
        be available for another pull.
    -   Generate a new test event, allow the input to collect it, then
        search again.
    -   Check the search time range and confirm the search targets
        `index=gcp_logs`.

------------------------------------------------------------------------

# 6. Production readiness checklist

Before applying this design to production, review the following:

-   [ ] Confirm the correct GCP organization and all in-scope
    folders/projects.
-   [ ] Confirm organization-level ownership and approval for the
    aggregated sink.
-   [ ] Review audit log requirements, including Admin Activity, System
    Event, Policy Denied, and required Data Access categories.
-   [ ] Decide whether all eligible logs are required or whether
    inclusion/exclusion filters are needed to control volume.
-   [ ] Confirm data residency and Pub/Sub message-storage policy
    requirements.
-   [ ] Confirm Pub/Sub retention, retry, dead-letter, and backlog
    monitoring requirements.
-   [ ] Use least-privilege IAM grants for the sink writer and Splunk
    reader.
-   [ ] Use keyless authentication where supported; otherwise secure and
    rotate JSON keys.
-   [ ] Size Splunk index storage and retention using measured ingestion
    volume.
-   [ ] Monitor Pub/Sub undelivered message count/oldest unacked message
    age and Splunk input health.
-   [ ] Define alerting and operational ownership for ingestion
    failures.
-   [ ] Test recovery after a Splunk outage and confirm the subscription
    retention window is sufficient.
-   [ ] Document any projects or log categories intentionally excluded
    from collection.

## 7. Operational notes

-   The organization sink routes eligible log entries; it does not
    automatically enable every possible audit-log category. Data Access
    audit logging may need separate configuration.
-   The Pub/Sub topic is the handoff point between GCP and Splunk. The
    subscription is the consumer's delivery/acknowledgment mechanism.
-   The sink Writer Identity publishes; the Splunk reader service
    account consumes. These are separate identities with different
    roles.
-   Do not delete or modify the existing `_Required`, `_Default`, or
    other project logging sinks as part of this integration.
-   Keep credentials, service-account key files, and other secrets out
    of source control. Add relevant secret-file patterns to `.gitignore`
    and use your organization's approved secret store.
-   The test commands validate routing. They should not be described as
    proof that every audit event type is being collected.

## 8. References

-   [Splunk Add-on for Google Cloud Platform --
    Splunkbase](https://splunkbase.splunk.com/app/3088)
-   [Google Cloud Logging
    documentation](https://cloud.google.com/logging/docs)
-   [Google Cloud Logging
    sinks](https://cloud.google.com/logging/docs/export)
-   [Pub/Sub documentation](https://cloud.google.com/pubsub/docs)
-   [Google Cloud IAM documentation](https://cloud.google.com/iam/docs)
