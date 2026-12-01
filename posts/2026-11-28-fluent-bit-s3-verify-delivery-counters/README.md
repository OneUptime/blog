# How to Verify Fluent Bit S3 Delivery Independently of Generic Output Success Counters

Author: [nawazdhandala](https://www.github.com/nawazdhandala)

Tags: Fluent Bit, AWS S3, Monitoring, Logging

Description: Verify Fluent Bit S3 delivery with unique canary records, completed-object inspection, and content checks instead of relying on generic output success metrics.

A rising Fluent Bit output success counter does not prove that an S3 object contains your logs. The S3 plugin accepts chunks into its own local spool and performs uploads separately. Its documentation explicitly warns against interpreting generic output success, retry, and error metrics as S3 delivery results.

Use those metrics only within their documented scope. For delivery evidence, follow a uniquely identifiable record into a completed object and read it back.

## Define the stage you are verifying

There are several distinct observations:

| Observation | What it establishes |
| --- | --- |
| Input counter rises | An input accepted records |
| S3 spool receives data | Data reached local plugin buffering |
| Upload-part operation succeeds | One multipart part reached S3 |
| Completed object can be read | An object is accessible to the reader |
| Expected marker is in that object | The tested record reached the object |

The [S3 output reference](https://docs.fluentbit.io/manual/data-pipeline/outputs/s3) explains the separate flush and uploader paths. AWS's [multipart upload documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) describes why uploading parts is insufficient: completion constructs the accessible object.

Choose a delivery deadline that includes buffering, `upload_timeout`, scheduling, and expected retry delays. The timeout triggers upload work; it is not a maximum end-to-end latency promise.

## Generate a unique test record

For an isolated test collector, create a fresh identifier and writable spool directory:

```bash
export S3_CANARY_ID="$(python3 -c 'import uuid; print(uuid.uuid4())')"
export S3_CANARY_DIR="$(mktemp -d)"
export S3_CANARY_BUCKET='replace-with-your-test-bucket'
export AWS_REGION='us-east-1'
```

Save this configuration as `s3-canary.yaml`:

```yaml
service:
  flush: 1
  log_level: info

pipeline:
  inputs:
    - name: dummy
      tag: delivery.check
      samples: 1
      dummy: '{"canary_id":"${S3_CANARY_ID}","message":"s3-delivery-check"}'
  outputs:
    - name: s3
      match: delivery.check
      bucket: ${S3_CANARY_BUCKET}
      region: ${AWS_REGION}
      store_dir: ${S3_CANARY_DIR}/s3
      store_dir_limit_size: 10000000
      use_put_object: true
      total_file_size: 1048576
      upload_timeout: 30s
      s3_key_format: '/canary/fluent-bit/${S3_CANARY_ID}/$UUID.json'
```

The [Dummy input](https://docs.fluentbit.io/manual/data-pipeline/inputs/dummy) emits one synthetic record. The [environment substitution feature](https://docs.fluentbit.io/manual/administration/configuring-fluent-bit/yaml/environment-variables-section) supplies the per-run values.

This small test explicitly uses PutObject and no compression to simplify inspection. It does not validate a production multipart configuration. The S3 output requires a leading slash in `s3_key_format`; that separator is not part of the object key used by the AWS CLI. The [versioned output source](https://github.com/fluent/fluent-bit/blob/v5.2.1/plugins/out_s3/s3.c) contains the validation and request construction.

Run the collector from the same environment:

```bash
fluent-bit -c s3-canary.yaml
```

Keep it running through the test window. `samples: 1` stops input generation, not the process. Use a separate shell with the same exported values for inspection, or record those values before starting.

## Read the object using an independent observer

The observer needs appropriate read access, including `s3:ListBucket` and `s3:GetObject`; use a separate inspection identity if the collector's role is intentionally write-only. Encrypted objects may require additional key permissions.

List the narrow run-specific prefix:

```bash
aws s3api list-objects-v2 \
  --bucket "$S3_CANARY_BUCKET" \
  --prefix "canary/fluent-bit/$S3_CANARY_ID/" \
  --query 'Contents[].[Key,Size,LastModified]' \
  --output table
```

The [ListObjectsV2 CLI reference](https://docs.aws.amazon.com/cli/latest/reference/s3api/list-objects-v2.html) documents prefix filtering and permissions. A successful list with no matching objects differs from an access-denied response; do not count permission errors as evidence of missing delivery.

Choose an exact returned key and download it to the disposable test directory:

```bash
aws s3api get-object \
  --bucket "$S3_CANARY_BUCKET" \
  --key 'KEY_FROM_LISTING' \
  "$S3_CANARY_DIR/object.json"
```

Then inspect the content:

```python
import json
import os
from pathlib import Path

path = Path(os.environ["S3_CANARY_DIR"]) / "object.json"
expected = os.environ["S3_CANARY_ID"]
with path.open() as source:
    records = [json.loads(line) for line in source if line.strip()]
matches = [record for record in records if record.get("canary_id") == expected]
if not matches:
    raise SystemExit("Expected canary is absent from this object")
print("matching records:", len(matches))
```

The [GetObject documentation](https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object.html) describes object retrieval and its permission-dependent errors. If the prefix contains multiple objects, inspect each relevant object; finding no match in one file does not establish that the record is missing everywhere.

## Extend the check to the real path

The dummy test proves the configured output path for that test instance. Repeat with a fresh identifier emitted by the real application through its normal logging path to include Tail, parsers, filters, routing, and production upload settings. Decode the actual object format, including compression, before searching its content.

For ongoing monitoring, record marker creation time, first verified arrival, collector identity, and object key. Alert on late or absent markers and unexpected duplicates. Reconcile sequence numbers over a longer interval when completeness matters; a single successful canary does not prove every record arrived.

If the deadline expires, inspect spool growth and S3-specific errors, then distinguish upload failure from observer permissions or an incorrect prefix. Once an object is successfully written, Amazon S3 provides [strong read-after-write and listing consistency](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html#ConsistencyModel); buffered data that has not completed uploading is a different stage. Use that distinction to investigate the right boundary instead of treating a healthy generic counter as the end of the delivery check.
