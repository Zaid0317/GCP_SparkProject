<<<<<<< HEAD
# GCP_SparkProject

=======
>>>>>>> a69c72d (GCP Dataproc spark project)
# GCP Spark Project

This repository contains a practical PySpark learning project focused on big data processing, data engineering workflows, and performance optimization using Spark SQL, DataFrames, RDDs, Hive, and HDFS.

The notebooks explore how to ingest, clean, transform, aggregate, cache, and serve e-commerce data using the Olist Brazilian E-commerce dataset.

## Project Objective

The goal of this project is to build hands-on experience with:

- Spark session setup and environment configuration
- Data ingestion from HDFS and CSV files
- DataFrame and RDD operations in PySpark
- Data cleaning and transformation
- Handling nulls, duplicates, dates, and schema issues
- SQL and table creation in Spark/Hive
- Managed vs external tables
- Caching and persistence strategies
- Repartitioning and coalescing
- Join optimization and aggregation
- Data serving with Parquet/CSV and Hive tables

## Tech Stack

- Python
- PySpark
- Apache Spark SQL
- Hadoop HDFS
- Hive Metastore
- Google Cloud Storage / Dataproc concepts
- Parquet and CSV formats

## Dataset

The project primarily uses the Olist Brazilian E-commerce dataset, which contains tables such as:

- customers
- orders
- order items
- payments
- reviews
- products
- sellers
- geolocation
- category translation

The datasets are loaded from HDFS paths such as /data/olist/ and used for exploration, cleaning, and business analysis.

## Learning Modules

### Module 1: Data Ingestion and Exploration

Notebook: Module1-Data ingestion and exploration.ipynb

Topics:
- Spark environment setup
- HDFS data access
- Reading multiple CSV files into Spark DataFrames
- Schema inspection
- Basic null checks and data profiling
- Customer, order, payment, and product analysis
- Delivery time calculations

### Module 2: Data Cleaning and Transformation

Notebook: Module2- Data cleaning and transformation.ipynb

Topics:
- Missing value detection and handling
- Drop/fill/impute strategies
- Data type standardization
- Duplicate removal
- Working with null and invalid values
- Feature preparation for downstream analysis

### Module 3: Data Integration and Aggregation

Notebook: Module3- Data integration and aggregation.ipynb

Topics:
- Joins across multiple datasets
- Building a full order fact table
- Revenue and seller analysis
- Customer ordering trends
- Review analytics
- Aggregation and grouped summaries
- Window functions and ranking

### Module 4: Property Optimization

Notebook: Module4- Property optimization.ipynb

Topics:
- Spark performance tuning
- Broadcast joins
- Sort-merge joins
- Repartitioning and bucketed joins
- Handling data skew
- Optimizing Spark SQL execution

### Module 5: Data Serving Layer

Notebook: Module5- Data serving layer.ipynb

Topics:
- Saving processed data as Parquet
- Writing to Hive tables
- Saving as CSV for downstream access
- Serving analytical data for reporting and consumption

## Additional Notebooks and Practice Topics

These notebooks complement the main modules and cover Spark fundamentals in smaller, focused exercises:

- creating dataframe in spark.ipynb
  - Creating DataFrames from CSV and RDDs
- data handling.ipynb
  - DataFrame operations, casting, filtering, and formatting
- handling date in pyspark.ipynb
  - Parsing and cleaning date columns
- Date Handling.ipynb
  - Date-related transformations in Spark
- Spark dataframe operation.ipynb
  - Common DataFrame operations
- Sql in spark.ipynb
  - Spark SQL and table management
- Managed vs External.ipynb
  - Managed and external tables in Hive
- Spark table.ipynb
  - Temporary, global temporary, and persistent tables
- Spark table caching.ipynb
  - Table-level caching and uncache operations
- Caching DF in spark.ipynb
  - DataFrame caching behavior with small files
- Caching DF in spark_2.ipynb
  - DataFrame caching behavior with large files
- Caching in spark.ipynb
  - RDD caching and performance comparison
- Repartition vs Coalesce.ipynb
  - Partitioning strategies for performance tuning
- transformation-wide&narrow.ipynb
  - Wide vs narrow transformations in Spark
- write_in_spark.ipynb
  - Writing processed data back to storage

## Suggested Learning Flow

1. Start with the basics notebooks for DataFrame creation and data handling.
2. Learn date handling and SQL/table concepts.
3. Move to the module notebooks for the Olist data pipeline.
4. Practice caching, partitioning, and optimization notebooks.
5. Finish with the serving-layer notebooks to understand data persistence and downstream use.

## Repository Structure

```text
GCP-SparkProject/
├── Module1-Data ingestion and exploration.ipynb
├── Module2- Data cleaning and transformation.ipynb
├── Module3- Data integration and aggregation.ipynb
├── Module4- Property optimization.ipynb
├── Module5- Data serving layer.ipynb
├── creating dataframe in spark.ipynb
├── data handling.ipynb
├── Date Handling.ipynb
├── handling date in pyspark.ipynb
├── Managed vs External.ipynb
├── Repartition vs Coalesce.ipynb
├── Spark dataframe operation.ipynb
├── Spark table.ipynb
├── Spark table caching.ipynb
├── Sql in spark.ipynb
├── transformation-wide&narrow.ipynb
├── write_in_spark.ipynb
├── Caching DF in spark.ipynb
├── Caching DF in spark_2.ipynb
├── Caching in spark.ipynb
├── README.md
├── requirement.txt
└── Hive command.txt
```

## Setup Instructions

1. Create a Python environment.
2. Install required dependencies:

```bash
pip install -r requirement.txt
```

3. Open the notebooks in Jupyter or VS Code with notebook support.
4. Ensure Spark and Hadoop/Hive access are configured in your environment.
5. Run the notebooks in order for a guided learning path.

## Notes

- Some notebooks assume HDFS data is available under paths such as /data/ and /data/olist/.
- The project was built as an educational and hands-on practice repository for Spark fundamentals and tuning.
- The examples focus on understanding Spark execution, data engineering patterns, and performance trade-offs.

## Conclusion

This project is a complete learning resource for understanding how Spark is used in real-world big data engineering workflows. It covers the full lifecycle of working with large datasets: ingestion, profiling, cleaning, joining, optimization, persistence, and serving.
