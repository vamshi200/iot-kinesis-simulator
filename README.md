# IoT Kinesis Simulator | Real-Time Cloud Data Pipeline

[![GitHub Actions](https://github.com/vamshi200/iot-kinesis-simulator/actions/workflows/deploy.yml/badge.svg)](https://github.com/vamshi200/iot-kinesis-simulator/actions/workflows/deploy.yml)
![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Data%20Firehose-FF9900?logo=amazonwebservices&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A cloud-native IoT telemetry project that simulates sensor readings in Python and streams JSON events into **Amazon Data Firehose (formerly Amazon Kinesis Data Firehose)**. The project demonstrates how a lightweight event producer can be connected to managed cloud ingestion, durable object storage, and downstream analytics without physical IoT hardware.

| Project at a glance | Details |
| --- | --- |
| Domain | Internet of Things (IoT), streaming data engineering, cloud computing |
| Event producer | Python and Boto3 |
| Ingestion | Amazon Data Firehose, Direct PUT |
| Telemetry | Sensor ID, temperature, humidity, UTC timestamp |
| Simulation cadence | One event per loop, with a two-second pause after each successful send |
| Storage and analytics | Amazon S3 and Amazon Athena (configured separately in AWS) |
| Automation | GitHub Actions workflow scaffold |
| License | MIT |

## Table of contents

- [Project overview](#project-overview)
- [Problem statement and use case](#problem-statement-and-use-case)
- [System architecture](#system-architecture)
- [How the pipeline works](#how-the-pipeline-works)
- [Sensor data model](#sensor-data-model)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Getting started](#getting-started)
- [Analyze the data with Athena](#analyze-the-data-with-athena)
- [Optional dashboard integration](#optional-dashboard-integration)
- [GitHub Actions and deployment](#github-actions-and-deployment)
- [Validation and troubleshooting](#validation-and-troubleshooting)
- [Design trade-offs and production roadmap](#design-trade-offs-and-production-roadmap)
- [Security and cost considerations](#security-and-cost-considerations)
- [License and author](#license-and-author)

## Project overview

Internet of Things systems collect measurements from connected devices such as environmental sensors, industrial machines, smart buildings, and energy meters. Instead of waiting for manually uploaded files, these devices generate continuous streams of telemetry that can be stored and analyzed over time.

This project explores that data lifecycle using simulated sensor readings and AWS managed services. The Python program generates synthetic measurements, serializes them as JSON, and transmits them to a Firehose delivery stream using Boto3. A correctly configured Firehose stream then buffers incoming events and writes them to Amazon S3. Athena can query the stored data using SQL, enabling historical analysis and investigation of sensor behavior.

The repository provides the event producer, an example S3 import manifest, and a GitHub Actions workflow scaffold. AWS infrastructure must be provisioned separately; a live AWS deployment is not automatically created by cloning this repository.

## Problem statement and use case

### Smart manufacturing and environmental monitoring

Consider a manufacturing facility where connected sensors periodically measure temperature and humidity. Operators need to recognize abnormal environmental conditions, understand trends, and retain historical readings without maintaining a custom ingestion server or database for every sensor.

An effective telemetry pipeline should:

- Accept continuously arriving sensor messages.
- Keep records in a consistent, machine-readable format.
- Decouple the event producer from downstream storage.
- Retain measurements for historical analysis.
- Support future extensions for anomaly detection, operational dashboards, and alerting.

This simulator provides a small-scale prototype for that problem. It can also be adapted to smart buildings, greenhouse monitoring, cold-chain logistics, and other IoT applications.

The readings are randomly generated for demonstration purposes. They do not represent real physical devices, actual facility conditions, or a trained predictive-maintenance system.

## System architecture

```mermaid
flowchart TD
    A["Virtual sensor generator<br/>Python: send_data.py"] --> B["JSON serialization<br/>One newline-delimited event"]
    B -->|"Boto3: PutRecord"| C["Amazon Data Firehose<br/>iot-sensor-firehose"]
    C -->|"Buffered delivery"| D[("Amazon S3<br/>Raw telemetry objects")]
    D --> E["Amazon Athena<br/>SQL analysis"]
    E -.-> F["Optional BI dashboards<br/>Temperature trends and aggregates"]
    C -.-> G["CloudWatch<br/>Delivery metrics and optional delivery logs"]
```

**Architecture scope:** The Python producer and its direct Firehose API call are implemented in this repository. S3 delivery, Athena queries, and monitoring depend on configuring the corresponding AWS services. Dashed connections represent optional integrations.

### Why Firehose?

Amazon Data Firehose provides managed delivery of streaming data to supported destinations such as Amazon S3. It handles delivery buffering and batching, so the Python producer does not have to create and upload an S3 object for every sensor measurement.

**Firehose vs. Kinesis Data Streams:** The current implementation calls the Firehose `PutRecord` API directly. It does not create or publish to a separate Kinesis Data Streams stream. Kinesis Data Streams could be introduced in an expanded architecture when multiple independent consumers or stream replay are required.

## How the pipeline works

### 1. Generate synthetic sensor readings

[`send_data.py`](./send_data.py) uses Python's `random` module to select a sensor identifier from five possible IDs and generate temperature and humidity values. A UTC timestamp is added to each event.

### 2. Serialize the event

Each measurement is converted into JSON using `json.dumps()`. The script appends a newline to the serialized record so that concatenated records can be read individually from destination files.

### 3. Send the record to AWS

The script initializes a Boto3 Firehose client in the `us-east-1` region and sends one event to the `iot-sensor-firehose` delivery stream:

```python
firehose.put_record(
    DeliveryStreamName="iot-sensor-firehose",
    Record={"Data": json.dumps(data) + "\n"}
)
```

The loop pauses for two seconds after the API call completes, then generates another record. In the absence of API latency, that corresponds to a nominal maximum of roughly 30 events per minute per running producer; the actual rate depends on request latency and successful calls.

### 4. Buffer and store the telemetry

When configured with Amazon S3 as its destination, Firehose groups incoming records into objects based on its buffering settings. The resulting objects may contain multiple newline-separated JSON events. This reduces the overhead of storing every small event as an individual S3 object.

### 5. Query historical readings

With an Athena external table pointing to the correct S3 data prefix, the same JSON records can be queried without loading them into a dedicated relational database.

For example, average temperature and humidity can be calculated by sensor ID, and temperature readings above a selected threshold can be identified for further analysis.

## Sensor data model

Example generated payload (illustrative):

```json
{
  "sensor_id": "SENSOR-3",
  "temperature": 28.74,
  "humidity": 64,
  "timestamp": "2025-06-21T14:11:22.123456"
}
```

| Field | Data type | Generated value / meaning |
| --- | --- | --- |
| `sensor_id` | String | `SENSOR-1` through `SENSOR-5` |
| `temperature` | Number | Random value between 20.0 and 40.0, rounded to two decimal places; interpreted as degrees Celsius |
| `humidity` | Integer | Random value between 30 and 80; interpreted as relative humidity percent |
| `timestamp` | String | ISO-formatted UTC datetime produced by `datetime.utcnow().isoformat()` |

**Timestamp detail:** The current code generates UTC values without an explicit timezone suffix. Consumers should interpret them as UTC. A production implementation should emit timezone-aware timestamps with an explicit offset or `Z`.

An example S3 object containing three events:

```jsonl
{"sensor_id":"SENSOR-1","temperature":26.42,"humidity":61,"timestamp":"2025-06-21T14:11:22.123456"}
{"sensor_id":"SENSOR-3","temperature":34.18,"humidity":47,"timestamp":"2025-06-21T14:11:24.234567"}
{"sensor_id":"SENSOR-1","temperature":27.86,"humidity":63,"timestamp":"2025-06-21T14:11:26.345678"}
```

This newline-delimited JSON format (NDJSON) is convenient for processing and SQL-based analytics.

## Technology stack

| Technology | Role |
| --- | --- |
| Python | Synthetic sensor simulation, event generation, and orchestration loop |
| Boto3 | AWS SDK for Python; invokes the Firehose API |
| Amazon Data Firehose | Managed streaming data ingestion, buffering, and delivery |
| Amazon S3 | Persistent object storage for telemetry (AWS configuration required) |
| Amazon Athena | Serverless SQL queries over files in S3 (optional setup) |
| AWS IAM | Authentication and least-privilege authorization |
| Amazon CloudWatch | Monitoring and delivery troubleshooting (AWS configuration required) |
| GitHub Actions | Automated checkout, Python setup, dependency installation, and authentication scaffold |
| Amazon QuickSight / Quick Sight | Optional visualization and reporting integration |

## Repository structure

```text
iot-kinesis-simulator/
├── send_data.py                # Python telemetry simulator and Firehose producer
├── manifest.json               # Example S3 import manifest for BI tools
├── .github/
│   └── workflows/
│       └── deploy.yml           # GitHub Actions deployment scaffold
├── LICENSE                     # MIT License
└── README.md                   # Project documentation
```

## Getting started

### Prerequisites

- Python 3 installed; the existing workflow uses Python 3.9.
- An AWS account with permission to create or use an S3 bucket and Firehose stream.
- AWS CLI installed for configuring and verifying credentials.
- Git installed.

### 1. Clone and install dependencies

```bash
git clone https://github.com/vamshi200/iot-kinesis-simulator.git
cd iot-kinesis-simulator

python3 -m venv .venv
source .venv/bin/activate
python -m pip install boto3
```

On Windows PowerShell, activate the virtual environment with `.venv\Scripts\Activate.ps1` instead.

### 2. Authenticate to AWS

Use your organization's approved AWS CLI authentication method, such as IAM Identity Center or a configured AWS profile. For example:

```bash
aws configure sso --profile iot-demo
aws sso login --profile iot-demo
export AWS_PROFILE=iot-demo
aws sts get-caller-identity
```

Replace the example profile name `iot-demo` with your configured profile name. Boto3 uses the AWS SDK credential provider chain. Do not store credentials in the Python script or commit them to GitHub.

The producer must be authorized to call `firehose:PutRecord` on the intended delivery stream. The Firehose delivery role is separate and needs the necessary permissions to write to its S3 destination.

### 3. Configure AWS resources

Use the AWS Management Console:

1. In Amazon S3, create a bucket with a unique name, keep public access blocked, and enable appropriate encryption.
2. In Amazon Data Firehose, create a Firehose stream with **Direct PUT** as the source and **Amazon S3** as the destination.
3. Set the stream name to `iot-sensor-firehose` and choose the `us-east-1` region to match the script.
4. Select your S3 bucket and a data prefix such as `telemetry/`. Keep any error output in a separate prefix.
5. Configure buffering and an IAM delivery role with access to the destination. For this JSON example, leave format conversion and optional transformations disabled. The producer already supplies newline separators.
6. Wait until the stream is active.

If you use a different region or delivery stream name, update those two values in [`send_data.py`](./send_data.py). Update the bucket reference in [`manifest.json`](./manifest.json) if you choose to use it for visualization.

Verify the delivery stream:

```bash
aws firehose describe-delivery-stream \
  --delivery-stream-name iot-sensor-firehose \
  --region us-east-1 \
  --query 'DeliveryStreamDescription.DeliveryStreamStatus'
```

### 4. Start the simulator

```bash
python send_data.py
```

Example console output (the actual values will vary):

```text
Sending: {'sensor_id': 'SENSOR-2', 'temperature': 27.36, 'humidity': 58, 'timestamp': '2025-06-21T14:11:22.123456'}
Sending: {'sensor_id': 'SENSOR-5', 'temperature': 33.81, 'humidity': 72, 'timestamp': '2025-06-21T14:11:24.234567'}
```

The producer runs continuously until stopped with `Ctrl+C`. The console message is printed before the API request, so seeing it alone does not prove that Firehose accepted or delivered the record.

### 5. Verify data in Amazon S3

Wait for Firehose to flush its buffer, then open the destination bucket in the S3 console or run:

```bash
aws s3 ls s3://YOUR-BUCKET/telemetry/ --recursive
```

Replace `YOUR-BUCKET` and the example prefix with your configured values. Inspect an object to verify that it contains newline-separated JSON. The actual S3 object paths and delivery delay depend on the Firehose configuration.

## Analyze the data with Athena

Athena can run SQL against the JSON telemetry stored in S3. This is an optional AWS setup rather than an automatically deployed part of the repository.

In the Athena query editor, configure a query-results location (separate from the raw telemetry path), then create a database and external table. Update the S3 location to match your actual data prefix.

```sql
CREATE DATABASE IF NOT EXISTS iot_analytics;

CREATE EXTERNAL TABLE IF NOT EXISTS iot_analytics.sensor_telemetry (
    sensor_id STRING,
    temperature DOUBLE,
    humidity INT,
    `timestamp` STRING
)
ROW FORMAT SERDE 'org.apache.hive.hcatalog.data.JsonSerDe'
STORED AS TEXTFILE
LOCATION 's3://YOUR-BUCKET/telemetry/';
```

### Inspect recently generated readings

```sql
SELECT sensor_id, temperature, humidity, "timestamp"
FROM iot_analytics.sensor_telemetry
ORDER BY "timestamp" DESC
LIMIT 20;
```

### Compare average measurements by sensor

```sql
SELECT
    sensor_id,
    COUNT(*) AS total_readings,
    ROUND(AVG(temperature), 2) AS avg_temperature_c,
    ROUND(AVG(humidity), 2) AS avg_humidity_pct,
    MAX(temperature) AS max_temperature_c
FROM iot_analytics.sensor_telemetry
GROUP BY sensor_id
ORDER BY sensor_id;
```

### Identify high-temperature readings

```sql
SELECT sensor_id, temperature, humidity, "timestamp"
FROM iot_analytics.sensor_telemetry
WHERE temperature > 35
ORDER BY temperature DESC;
```

The threshold of 35°C is an illustrative analysis rule, not a validated safety limit or an implemented real-time alerting system.

## Optional dashboard integration

The repository includes [`manifest.json`](./manifest.json), an S3 import manifest referencing the example bucket `vamshi-iot-data-2025`. The manifest follows the general QuickSight S3 import structure; it is not required by Athena. For JSON imports, AWS recommends specifying only the format in the global upload settings. For a new dataset, use your own bucket and data prefix, and adapt the manifest as shown below:

```json
{
  "fileLocations": [
    {
      "URIPrefixes": [
        "s3://YOUR-BUCKET/telemetry/"
      ]
    }
  ],
  "globalUploadSettings": {
    "format": "JSON"
  }
}
```

A BI dashboard can also use Athena as its source. Potential dashboard visuals include:

- Temperature and humidity trends over time.
- Average and maximum temperature by sensor ID.
- Event counts by sensor.
- Readings above a user-defined threshold.

No dashboard definition or deployed dashboard is included in this repository.

## GitHub Actions and deployment

The workflow in [`.github/workflows/deploy.yml`](./.github/workflows/deploy.yml) runs on pushes to the `main` branch.

| Step | Workflow behavior |
| --- | --- |
| Checkout | Retrieves repository contents |
| Set up Python | Configures Python 3.9 on an Ubuntu runner |
| Install dependencies | Installs Boto3 |
| Configure AWS credentials | Uses the configured GitHub Actions secrets and `us-east-1` region |
| Deployment step | Prints a placeholder success message |

The current workflow authenticates to AWS when credentials are configured, but its final step does not provision infrastructure, start the simulator, or perform an end-to-end deployment. The workflow badge reports GitHub Actions status, not proof of a running AWS pipeline.

For future deployment automation, use infrastructure as code (such as AWS CDK, CloudFormation, or Terraform), automated tests, and short-lived AWS credentials through GitHub Actions OIDC instead of long-lived access keys.

## Validation and troubleshooting

### End-to-end validation checklist

- [ ] AWS CLI resolves the intended AWS account and role.
- [ ] The Firehose stream is active, with a Direct PUT source and an S3 destination.
- [ ] The Python simulator runs without SDK or authorization errors.
- [ ] Firehose incoming-record and successful delivery metrics increase.
- [ ] S3 objects appear after the configured buffering period.
- [ ] Each record contains the four expected telemetry fields.
- [ ] Athena can query the configured data prefix and return sensor readings.

| Symptom | Likely cause / action |
| --- | --- |
| `ModuleNotFoundError: No module named 'boto3'` | Activate the virtual environment and install Boto3. |
| Credential or access denied error | Verify the AWS profile, account, region, and IAM permissions. |
| Resource not found | Make sure the Firehose stream exists in the region and matches the hardcoded name. |
| Records printed but no S3 objects | Wait for the buffer to flush; check Firehose metrics, delivery role permissions, and delivery errors. |
| Athena returns no rows | Confirm the table location points to the actual telemetry prefix. |
| Athena JSON parsing errors | Ensure the selected prefix contains newline-delimited JSON data only, not manifests or error output. |
| GitHub Actions fails at AWS authentication | Ensure the required repository secrets or a configured OIDC role are available; the workflow currently expects secrets. |

To troubleshoot delivery, inspect Firehose monitoring metrics in CloudWatch (such as incoming records, delivery success, and data freshness) and enable delivery error logging if needed.

## Design trade-offs and production roadmap

This project intentionally begins with a small, understandable producer and managed delivery service. The design demonstrates event ingestion, separation of compute from storage, structured telemetry, and downstream analytical access.

| Current design | Production enhancement |
| --- | --- |
| One synchronous `PutRecord` request per event | Batch or parallelize sends with `PutRecordBatch`, while handling partial failures and backpressure |
| Five possible synthetic sensor IDs | Configurable device populations, realistic time-series patterns, and load testing |
| Hardcoded region and stream name | Environment variables or external configuration |
| UTC datetime without timezone marker | Explicit timezone-aware UTC timestamps and unique event IDs |
| No application-level failure handling | Bounded retry policy, structured logs, failure routing, graceful shutdown, and deduplication strategy |
| Raw JSON storage | Partition-aware layouts, compression, and optional Parquet conversion for analytics |
| Direct Firehose delivery | Add Kinesis Data Streams and separate consumers when replay or parallel real-time processing is needed |
| No implemented anomaly processing | Add optional AWS Lambda processing or an independent stream consumer for validation and alerts |
| Deployment workflow placeholder | Infrastructure as code, automated tests, and repeatable deployments |

### Scaling considerations

The current event rate is intentionally low, and no throughput benchmark is included. At higher ingestion rates, batching, request limits, error handling, buffering latency, and data format choices become important.

Firehose is suitable for managed delivery to storage and analytics destinations, but buffered S3 delivery is not equivalent to instantaneous per-event processing. Applications requiring immediate decisions can use a separate event-processing architecture.

No claim of tested production-scale performance or actual anomaly-detection accuracy is made by this project.

## Security and cost considerations

- Keep S3 buckets private and enforce encryption and least-privilege access.
- Separate producer credentials from Firehose's AWS service delivery role.
- Prefer temporary credentials and AWS IAM roles rather than permanent access keys.
- Never commit AWS credentials, secrets, or personal telemetry to the repository.
- Monitor API failures and delivery freshness; design retries to account for possible duplicate events.
- AWS ingestion, storage, queries, monitoring, and optional BI services may incur charges. Stop the simulator after testing and remove unused AWS resources and sample data when no longer required.

## What this project demonstrates

- Python-based event generation and AWS SDK integration.
- Event-driven cloud architecture and managed streaming ingestion.
- Consistent JSON telemetry schemas and data-lake storage patterns.
- SQL-based exploration of sensor time-series data.
- IAM-aware resource integration, cloud observability, and an introduction to deployment automation.

## Reference documentation

- [Amazon Data Firehose — Send data with an AWS SDK](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-sdk.html)
- [Amazon Data Firehose — Data delivery behavior](https://docs.aws.amazon.com/firehose/latest/dev/basic-deliver.html)
- [Amazon Athena — JSON SerDe libraries](https://docs.aws.amazon.com/athena/latest/ug/json-serde.html)
- [Quick Sight — Supported S3 manifest formats](https://docs.aws.amazon.com/quick/latest/userguide/supported-manifest-file-format.html)

## License and author

This project is released under the [MIT License](./LICENSE).

**Author:** Vamshi Kardhanoori  
**GitHub:** [vamshi200](https://github.com/vamshi200)

Contributions and suggestions are welcome.
