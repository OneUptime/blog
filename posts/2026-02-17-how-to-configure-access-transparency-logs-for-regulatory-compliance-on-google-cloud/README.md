# How to Configure Access Transparency Logs for Regulatory Compliance

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: GCP, Access Transparency, Compliance, Audit Logging, Security

Description: Learn how to configure and use Google Cloud Access Transparency logs to track when Google personnel access your data, supporting regulatory audits with documented coverage and approval controls.

---

When regulators ask "who has accessed your data?", they do not just mean your own employees. They mean everyone - including your cloud provider's personnel. Access Transparency is Google Cloud's answer to this question. It records covered Google personnel access to customer content, including the reason for access.

These records can support an audit of provider access. They do not establish compliance on their own: map supported services, exclusions, retention, access review, and evidence handling to your organization’s requirements. [Access Transparency overview](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/overview)

## What Access Transparency Logs Capture

Access Transparency logs are different from Cloud Audit Logs. Audit Logs capture actions taken by your users and service accounts. Access Transparency logs capture covered Google personnel actions. Do not interpret this as a log of every automated operation: ordinary system access is among the documented exclusions. [Access Transparency exclusions](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/exclusions)

Each log entry includes the justification for the access (such as a support ticket number), the resource and action, the time of the action, and accessor information such as the Google employee's office country, physical location country, employing entity, and job category.

## Prerequisites

Access Transparency is a default security control for every Google Cloud organization. It is included at no extra charge. Verify the organization’s actual setting before relying on it; standalone projects lack the required organization scope. External storage and analysis can incur their own charges. [Default setting](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/enable), [Pricing](https://cloud.google.com/assured-workloads/access-transparency/pricing)

Reading the setting needs the Access Approval Viewer role (`roles/accessapproval.viewer`). Administering it needs the Access Transparency Admin role (`roles/axt.admin`). Grant either at the organization level.

```bash
# Verify your organization setup

gcloud organizations list

# Verify that you have roles/accessapproval.viewer (to read the setting)
# or roles/axt.admin (to administer it) at the organization level
# Navigate to: console.cloud.google.com/iam-admin/iam
```

## Step 1: Confirm Access Transparency Is Active

Access Transparency is an organization-level control that Google enables by default, so for most organizations this is a confirmation step rather than an enablement step. There is no gcloud command or API call that turns it on - confirm it from the console using either of two paths.

```bash
# There is no gcloud access-transparency enable command.
# Confirm from the console instead, using either path:
#
#   Security > Access Approval  -> check the Home tab
#   IAM > Settings              -> check Access Transparency
```

If the setting reads as disabled, use the documented IAM > Settings path with an Access Transparency administrator to resolve it. The Access Approval page may be inaccessible until Access Transparency is re-enabled. Reading logs requires separate log-viewing permissions, such as Private Logs Viewer (`roles/logging.privateLogViewer`). [Verify the setting](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/enable), [Read logs](https://docs.cloud.google.com/assured-workloads/access-transparency/docs/reading-logs)

Access Transparency is separate from Access Approval, but they complement each other well. Use the Access Approval API only for Access Approval settings, not for enabling Access Transparency.

## Step 2: Configure Log Routing

By default, Access Transparency logs appear in Cloud Logging. Route them to long-term storage for compliance purposes.

```bash
# Create a BigQuery dataset for Access Transparency log analysis
bq mk --dataset \
  --location=US \
  --description="Access Transparency logs for compliance" \
  audit-project:access_transparency_logs

# Create an organization-level log sink for Access Transparency logs
gcloud logging sinks create access-transparency-sink \
  --organization=ORG_ID \
  --log-filter='log_id("cloudaudit.googleapis.com/access_transparency")' \
  --destination="bigquery.googleapis.com/projects/audit-project/datasets/access_transparency_logs" \
  --include-children

# Get the sink's service account and grant it BigQuery access
SINK_SA=$(gcloud logging sinks describe access-transparency-sink \
  --organization=ORG_ID --format="value(writerIdentity)")

printf '%s\n' "$SINK_SA"
```

In BigQuery, open the destination dataset’s **Sharing > Permissions**, add the sink service account printed above, and grant **BigQuery Data Editor** on that dataset. Preserve existing access entries. The `bq add-iam-policy-binding` command does not support datasets. Verify sink delivery and check export errors before treating the archive as complete. [Dataset access](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam), [Sink destination permissions](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)

Also export to Cloud Storage for long-term archival. Replace the example bucket name with a globally unique name and choose its location and retention period from your actual requirements:

```bash
# Create a GCS bucket for long-term log archival
gcloud storage buckets create gs://access-transparency-archive \
  --location=us-central1 \
  --uniform-bucket-level-access \
  --retention-period=31536000  # 1 year retention

# Create a second sink for archival
gcloud logging sinks create access-transparency-archive \
  --organization=ORG_ID \
  --log-filter='log_id("cloudaudit.googleapis.com/access_transparency")' \
  --destination="storage.googleapis.com/access-transparency-archive" \
  --include-children

# Grant the archive sink permission to write to the bucket
ARCHIVE_SINK_SA=$(gcloud logging sinks describe access-transparency-archive \
  --organization=ORG_ID --format="value(writerIdentity)")

gcloud storage buckets add-iam-policy-binding gs://access-transparency-archive \
  --member="$ARCHIVE_SINK_SA" \
  --role="roles/storage.objectCreator"
```

## Step 3: Set Up Access Approval

Access Approval applies an approval policy to supported, enrolled services. Inspect the current enrollment and effective policy, including inherited settings; do not infer them from Access Transparency being enabled. Updating approval settings requires a suitable role such as `roles/accessapproval.admin`. [Access Approval overview](https://docs.cloud.google.com/assured-workloads/access-approval/docs/overview), [Roles](https://docs.cloud.google.com/iam/docs/roles-permissions/accessapproval)

### Pick an operating mode first

The settings API exposes three approval policies and a policy-inheritance option. The table describes policy behavior for covered requests; product exclusions and emergency auto-approval can still apply. [Policy values](https://docs.cloud.google.com/assured-workloads/access-approval/docs/reference/rest/v1/AccessApprovalSettings), [CLI flags](https://docs.cloud.google.com/sdk/gcloud/reference/access-approval/settings/update)

| Mode | `gcloud --approval_policy` | API `justificationBasedApprovalPolicy` | Behavior |
| --- | --- | --- | --- |
| Transparency | `transparency` | `JUSTIFICATION_BASED_APPROVAL_ENABLED_ALL` | Audit-only policy: covered accesses are pre-approved. |
| Streamlined Support | `streamlined-support` | `JUSTIFICATION_BASED_APPROVAL_ENABLED_EXTERNAL_JUSTIFICATIONS` | Customer-initiated support reasons are pre-approved; other covered requests require approval. |
| Access Approval | `access-approval` | `JUSTIFICATION_BASED_APPROVAL_NOT_ENABLED` | Covered requests require customer approval, subject to documented exceptions. |

Choose the mode with your security and support owners. Transparency mode can help observe requests where automatic approval is permitted, but switching to it weakens an existing manual-approval control. Keep a required approval policy in place when your obligations demand it, and maintain reachable approvers so support requests do not stall. The examples below are alternative policy choices, not a sequence to run blindly. [Approval exclusions and support timing](https://docs.cloud.google.com/assured-workloads/access-approval/docs/overview)

```bash
# Example only where audit-only approval is an accepted policy
gcloud access-approval settings update \
  --organization=ORG_ID \
  --approval_policy=transparency \
  --enrolled_services=all \
  --notification_emails="security-team@company.com,compliance@company.com"
```

```bash
# Alternative: pre-approve customer-initiated support requests
gcloud access-approval settings update \
  --organization=ORG_ID \
  --approval_policy=streamlined-support

# Alternative: require approval for covered requests
gcloud access-approval settings update \
  --organization=ORG_ID \
  --approval_policy=access-approval
```

The same audit-only policy change through REST requires an explicit `updateMask`. If the mask is omitted, the documented default updates only `notificationEmails`. [Update method](https://docs.cloud.google.com/assured-workloads/access-approval/docs/reference/rest/v1/organizations/updateAccessApprovalSettings)

```bash
curl -X PATCH \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  -d '{
        "approvalPolicy": {
          "justificationBasedApprovalPolicy": "JUSTIFICATION_BASED_APPROVAL_ENABLED_ALL"
        }
      }' \
  "https://accessapproval.googleapis.com/v1/organizations/ORG_ID/accessApprovalSettings?updateMask=approvalPolicy"
```

### Enrollment and notifications

Enrolled services and notification emails are set separately from the mode. Get the notification list right before you leave Transparency mode - in the stricter modes an unread inbox turns into a blocked support case.

```python
from google.cloud import accessapproval_v1
from google.protobuf.field_mask_pb2 import FieldMask

def configure_access_approval(org_id):
    """Configure Access Approval enrollment and notification settings.

    Set the operating mode separately, with
    `gcloud access-approval settings update --approval_policy=...` or the
    REST API; this example only updates enrollment and notifications.
    """
    client = accessapproval_v1.AccessApprovalClient()

    settings = accessapproval_v1.AccessApprovalSettings()
    settings.name = f"organizations/{org_id}/accessApprovalSettings"

    # Enroll all services supported by Access Approval
    settings.enrolled_services = [
        accessapproval_v1.EnrolledService(
            cloud_product="all",
            enrollment_level=accessapproval_v1.EnrollmentLevel.BLOCK_ALL,
        )
    ]

    # Email notifications for approval requests
    settings.notification_emails = [
        "security-team@company.com",
        "on-call-approver@company.com",
    ]

    response = client.update_access_approval_settings(
        settings=settings,
        update_mask=FieldMask(paths=["enrolled_services", "notification_emails"]),
    )
    print(f"Access Approval configured: {response.name}")
    return response
```

Read the settings back after any update and inspect the enrollment and effective policy before relying on the result:

```bash
gcloud access-approval settings get --organization=ORG_ID
```

## Step 4: Build a Compliance Dashboard

Create a BigQuery dashboard for the routed records. Inspect the actual destination schema before using these queries: the examples assume date-sharded tables and a `jsonpayload_audit_transparencylog` payload column. Adapt that identifier to your exported schema. The first query expands each reason/access pair; its counts are pairs, not distinct access events. [Routed log schemas](https://docs.cloud.google.com/logging/docs/export/bigquery)

```sql
-- Query to summarize Access Transparency events by justification type
SELECT
  reason.type AS reason_type,
  reason.detail AS reason_detail,
  access.methodname AS access_method,
  COUNT(*) AS reason_access_pairs,
  MIN(timestamp) AS first_access,
  MAX(timestamp) AS last_access
FROM `audit-project.access_transparency_logs.cloudaudit_googleapis_com_access_transparency_*`,
UNNEST(jsonpayload_audit_transparencylog.reason) AS reason,
UNNEST(jsonpayload_audit_transparencylog.accesses) AS access
WHERE _TABLE_SUFFIX >= FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY))
GROUP BY reason_type, reason_detail, access_method
ORDER BY reason_access_pairs DESC;
```

```sql
-- Query to identify access events by Google personnel location
SELECT
  jsonpayload_audit_transparencylog.location.principalphysicallocationcountry AS accessor_country,
  resource.type AS resource_type,
  COUNT(*) AS access_count
FROM `audit-project.access_transparency_logs.cloudaudit_googleapis_com_access_transparency_*`
WHERE _TABLE_SUFFIX >= FORMAT_DATE('%Y%m%d', DATE_SUB(CURRENT_DATE(), INTERVAL 90 DAY))
GROUP BY accessor_country, resource_type
ORDER BY access_count DESC;
```

## Step 5: Set Up Alerts for Anomalous Access

Configure alerts for access patterns that might indicate a problem or that your compliance team should investigate.

```python
from google.cloud import monitoring_v3
from google.protobuf import duration_pb2

def create_access_alerts(project_id):
    """Create monitoring alerts for unusual Access Transparency events."""
    client = monitoring_v3.AlertPolicyServiceClient()

    # Alert for access from unexpected countries
    unexpected_location_alert = monitoring_v3.AlertPolicy()
    unexpected_location_alert.display_name = "AT - Access from Unexpected Location"
    unexpected_location_alert.conditions = [
        monitoring_v3.AlertPolicy.Condition(
            display_name="Access from non-standard location",
            condition_matched_log=monitoring_v3.AlertPolicy.Condition.LogMatch(
                filter=(
                    'log_id("cloudaudit.googleapis.com/access_transparency") AND '
                    'jsonPayload.location.principalPhysicalLocationCountry!="US" AND '
                    'jsonPayload.location.principalPhysicalLocationCountry!="IE" AND '
                    'jsonPayload.location.principalPhysicalLocationCountry!="GB" AND '
                    'jsonPayload.location.principalPhysicalLocationCountry!="DE"'
                ),
            ),
        )
    ]
    unexpected_location_alert.combiner = (
        monitoring_v3.AlertPolicy.ConditionCombinerType.OR
    )
    unexpected_location_alert.notification_channels = [
        f"projects/{project_id}/notificationChannels/CHANNEL_ID"
    ]
    unexpected_location_alert.alert_strategy = monitoring_v3.AlertPolicy.AlertStrategy(
        notification_rate_limit=monitoring_v3.AlertPolicy.AlertStrategy.NotificationRateLimit(
            period=duration_pb2.Duration(seconds=300),
        ),
        auto_close=duration_pb2.Duration(seconds=604800),
    )

    client.create_alert_policy(
        name=f"projects/{project_id}",
        alert_policy=unexpected_location_alert,
    )

    # Alert for any Access Transparency event that should be reviewed
    access_event_alert = monitoring_v3.AlertPolicy()
    access_event_alert.display_name = "AT - Access Transparency Event"
    access_event_alert.conditions = [
        monitoring_v3.AlertPolicy.Condition(
            display_name="Access Transparency event observed",
            condition_matched_log=monitoring_v3.AlertPolicy.Condition.LogMatch(
                filter='log_id("cloudaudit.googleapis.com/access_transparency")',
            ),
        )
    ]
    access_event_alert.combiner = (
        monitoring_v3.AlertPolicy.ConditionCombinerType.OR
    )
    access_event_alert.notification_channels = [
        f"projects/{project_id}/notificationChannels/CHANNEL_ID"
    ]
    access_event_alert.alert_strategy = monitoring_v3.AlertPolicy.AlertStrategy(
        notification_rate_limit=monitoring_v3.AlertPolicy.AlertStrategy.NotificationRateLimit(
            period=duration_pb2.Duration(seconds=300),
        ),
        auto_close=duration_pb2.Duration(seconds=604800),
    )

    client.create_alert_policy(
        name=f"projects/{project_id}",
        alert_policy=access_event_alert,
    )
    print("Access Transparency alerts created")
```

## Step 6: Generate Compliance Reports

Generate a report of expanded reason/access rows for review. Its row count is not a distinct-event count: a log entry can have several reasons or accesses. Use trusted project/dataset identifiers and validated timestamp inputs in this illustrative query; use BigQuery query parameters when accepting dates from callers.

```python
from google.cloud import bigquery
from datetime import datetime, timezone

def generate_compliance_report(project_id, dataset_id, start_date, end_date):
    """Generate a compliance report of all Access Transparency events."""
    client = bigquery.Client(project=project_id)

    query = f"""
    SELECT
        timestamp,
        resource.type AS resource_type,
        resource.labels.project_id AS project_id,
        reason.type AS access_reason,
        reason.detail AS access_detail,
        jsonpayload_audit_transparencylog.location.principalphysicallocationcountry AS accessor_country,
        access.methodname AS method,
        access.resourcename AS accessed_resource
    FROM `{project_id}.{dataset_id}.cloudaudit_googleapis_com_access_transparency_*`,
    UNNEST(jsonpayload_audit_transparencylog.reason) AS reason,
    UNNEST(jsonpayload_audit_transparencylog.accesses) AS access
    WHERE timestamp BETWEEN '{start_date}' AND '{end_date}'
    ORDER BY timestamp
    """

    results = client.query(query)

    report = {
        "report_type": "Access Transparency Compliance Report",
        "period": {"start": start_date, "end": end_date},
        "generated_at": datetime.now(timezone.utc).isoformat(),
        "total_rows": 0,
        "events": [],
    }

    for row in results:
        report["total_rows"] += 1
        report["events"].append({
            "timestamp": row.timestamp.isoformat(),
            "resource_type": row.resource_type,
            "project": row.project_id,
            "reason": row.access_reason,
            "detail": row.access_detail,
            "country": row.accessor_country,
            "method": row.method,
            "accessed_resource": row.accessed_resource,
        })

    return report
```

Preserve the log records, approval decisions, export health checks, and review outcomes together. Document supported-service coverage and exclusions alongside the report so a missing record is not mistaken for proof that no access occurred. Choose approval policies and retention based on your requirements, and verify those settings after changes.
