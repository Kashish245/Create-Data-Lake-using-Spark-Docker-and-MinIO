# Local Data Lakehouse Project

## Project Overview

This project provides a simple, self-contained environment for building and working with a data lakehouse on your local machine. It combines the flexibility of object storage with the robust processing capabilities of a data warehouse, making it perfect for learning and developing data pipelines without needing a cloud provider.

## Technologies Used

* *Docker*: For containerizing and managing all services, ensuring a consistent and isolated environment.
* *MinIO: An open-source, S3-compatible object storage server that acts as the **Data Lake* layer for storing data.
* *Apache Spark (PySpark)*: A powerful analytics engine used for large-scale data processing and ETL (Extract, Transform, Load) tasks.
* *Jupyter Notebook*: An interactive environment for writing and running Spark code.

---

## Getting Started

### Prerequisites

* *Docker* must be installed on your machine.

### Setup Instructions

1.  *Clone the Repository*:
    Navigate to your preferred directory in the terminal and clone the project:
    bash
    git clone <repository_url>
    cd lakehouse-project
    

2.  *Start the Services*:
    Run the following command in the project's root directory to start all services in the background:
    bash
    docker-compose up -d
    

---

## How to Use the Environment

Once the services are running, you can access them via your web browser:

### 1. MinIO Console (The Data Lake)
* Go to: http://localhost:9001
* *Login*:
    * *Username*: minioadmin
    * *Password*: minioadmin
* *Action*: Create a new bucket named datalake and upload your data files (e.g., students.csv).

### 2. Jupyter Notebook (The Processing Engine)
* Go to: http://localhost:8888
* *Action*: Create a new Python notebook and use PySpark to connect to your MinIO data lake. The code in the notebooks directory will guide you on how to read and process data from the datalake bucket.

---
