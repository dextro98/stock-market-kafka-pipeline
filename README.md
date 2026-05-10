# Stock Market Real-Time Data Pipeline with Kafka

A real-time data engineering project that streams stock market data using Apache Kafka, with AWS as the storage and analytics backbone.

## Architecture

Stock Data (CSV)  →  Kafka Producer (EC2)  →  Kafka Topic
↓
Kafka Consumer
↓
AWS S3 (raw)
↓
AWS Glue Crawler
↓
AWS Athena (SQL)

## Tech Stack

- **Apache Kafka** — message broker for real-time streaming
- **Python** (kafka-python, pandas, s3fs) — producer & consumer logic
- **Jupyter Notebook** — development environment
- **AWS EC2** — hosts the Kafka broker
- **AWS S3** — stores streamed data
- **AWS Glue** — crawls and catalogs S3 data
- **AWS Athena** — queries the data with SQL

## Project Structure

| File | Description |
|------|-------------|
| `KafkaProducer.ipynb` | Reads stock data and publishes events to a Kafka topic |
| `KafkaConsumer.ipynb` | Subscribes to the Kafka topic and writes records to S3 |
| `indexProcessed.csv` | Sample stock index dataset used as the data source |
| `command_kafka.txt` | Shell commands for starting Zookeeper, Kafka, and creating topics on EC2 |

## How It Works

1. **Producer** reads rows from `indexProcessed.csv`, simulates a real-time stream, and pushes each record as a JSON message to a Kafka topic.
2. **Kafka broker** runs on an EC2 instance, hosting the topic.
3. **Consumer** subscribes to the topic and writes incoming messages as JSON files to an S3 bucket.
4. **AWS Glue** crawls the S3 bucket to infer schema and populate the Data Catalog.
5. **Athena** queries the cataloged data using standard SQL.

## Setup

### Prerequisites
- AWS account with S3, EC2, Glue, and Athena access
- Python 3.8+
- An EC2 instance (t2.micro is fine) running Kafka

### Local installation
```bash
pip install kafka-python pandas s3fs boto3
```

### Running the pipeline
1. SSH into your EC2 instance and start Zookeeper + Kafka (see `command_kafka.txt`)
2. Create a Kafka topic
3. Update the bootstrap server IP in both notebooks
4. Run `KafkaProducer.ipynb` to start streaming
5. Run `KafkaConsumer.ipynb` to consume and write to S3
6. Configure Glue Crawler → run it → query data in Athena

## Future Improvements

- Containerize with Docker
- Add schema validation with Avro / Schema Registry
- Build a dashboard on top of Athena results
- Replace CSV source with a live market data API

## License

MIT