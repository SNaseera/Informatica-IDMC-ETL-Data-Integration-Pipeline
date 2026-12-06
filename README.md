# Informatica-IDMC-ETL-Data-Integration-Pipeline

A simple end-to-end ETL pipeline built using **Informatica Intelligent Data Management Cloud (IDMC)**.

The pipeline extracts order data from a MySQL database, enriches it with customer information from a CSV file, and writes the transformed data to a new CSV file. The workflow is automated using an IDMC Mapping Task, Taskflow, and Scheduler.

---

## Project Overview

This project demonstrates how to integrate structured data from multiple sources using Informatica Cloud.

### Source Systems

- MySQL 8 Community Edition
- Database: `ecom_db`
- Table: `orders`

Columns:

| Column |
|---------|
| order_id |
| customer_id |
| order_date |
| order_status |
| created_at |

Second source:

- Local CSV file (`customers.csv`)

Columns:

| customer_id | f_name | l_name |

---

## Objective

Join customer information with order records to produce an enriched output file.

Output Columns:

- order_id
- customer_id
- f_name
- l_name

---

## ETL Workflow

![ETL Workflow](docs/architecture.png)

---

## Mapping Logic

1. Read orders from MySQL.
2. Read customer details from a local CSV file.
3. Convert the CSV `customer_id` datatype from String to Integer using an Expression transformation.
4. Join both datasets using `customer_id`.
5. Map required fields.
6. Write the enriched dataset to a CSV file.

---

## IDMC Components Used

| Component | Purpose |
|------------|---------|
| MySQL Connection | Read orders table |
| Flat File Source Connection | Read customer CSV |
| Flat File Target Connection | Write output CSV |
| Expression Transformation | Datatype conversion |
| Joiner Transformation | Join datasets |
| Mapping | ETL logic |
| Mapping Task | Execute mapping |
| Taskflow | Orchestrate execution |
| Schedule | Automate execution |
| Secure Agent | Execute locally |

---

## Runtime Environment

- Informatica Intelligent Data Management Cloud (Free Trial)
- Secure Agent installed locally
- MySQL 8 Community Edition
- Windows Operating System

---

## Challenges & Learnings

### 1. MySQL Authentication

The Mapping worked correctly, but executing the Mapping Task required resolving authentication issues.

The default MySQL 8 authentication mechanism differed from the connector expectations.

**Solution**

Created a dedicated MySQL user with the required database privileges and compatible authentication settings.

---

### 2. ODBC Configuration

Mapping Task execution required proper ODBC configuration on the Secure Agent machine.

This highlighted the difference between validating a mapping and executing it through a runtime environment.

---

### 3. Time Zone Scheduling

Initially, scheduled Taskflows were not triggering at the expected IST time because the trial environment was configured in Pacific Time (PDT).

**Solution**

Configured the schedule using the runtime time zone.

---

## Output

Sample Output

| order_id | customer_id | f_name | l_name |
|----------|-------------|---------|---------|
| 1 | 1 | Ram | K |
| 2 | 2 | Rahul | Sharma |

---

## Screenshots

### Mapping

![Mapping](images/mapping.png)

---

### Mapping Task

![Mapping Task](images/mapping_task.png)

---

### Taskflow Design

![Taskflow](images/taskflow_design.png)

---

### Successful Taskflow Execution

![Execution](images/taskflow_success.png)

---

### MySQL Orders Table

![Orders](images/mysql_orders_table.png)

---

### Output CSV

![Output](images/output_csv.png)

---

## Skills Demonstrated

- Informatica IDMC
- ETL Pipeline Development
- Data Integration
- Data Type Conversion
- Join Transformations
- Mapping Tasks
- Taskflows
- Workflow Scheduling
- Secure Agent
- MySQL
- CSV Integration
- Data Mapping
- Runtime Troubleshooting

---

## Future Improvements

- Replace CSV source with another relational database.
- Parameterize file paths.
- Add logging and error handling.
- Deploy using cloud storage instead of the local file system.
- Extend the pipeline with additional transformations and validations.

---
