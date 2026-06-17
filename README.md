# Data Orchestration with Apache Airflow

Learning Apache Airflow fundamentals using the Astro CLI. This project covers building DAGs, passing data between tasks with XComs, and writing pipelines with the modern TaskFlow API. The DAGs here are educational examples built while learning Airflow.

All DAGs running successfully in the Airflow UI:

![Airflow DAGs overview](images/Dags_overview.png)

## DAGs in this project

### `mlpipelines.py`
A basic DAG with linear task dependencies, modeling an ML pipeline skeleton: `preprocess → train → evaluate`. Built with the classic `PythonOperator`.

![ml_pipeline graph view](images/mlpipeline.png)

### `math_operations.py`
Demonstrates passing data between tasks using **XComs**. A number flows through a chain of tasks (start → add → multiply → subtract → square), each reading the previous task's result via XCom.

![math_sequence_dag graph view](images/math_sequence.png)

### `task_flowAPI.py`
The same math pipeline rewritten with the **TaskFlow API** (`@task` decorator), where dependencies are inferred from function calls instead of manual XComs and `>>` operators.

![math_sequence_dag_with_taskflow graph view](images/taskflow2.png)

## Tech Stack

Apache Airflow 3.x · Astro CLI · Docker · Python

---

## Project Structure

This is an [Astro](https://www.astronomer.io/) project generated with the Astronomer CLI (`astro dev init`). It contains the following files and folders:

- **dags**: Contains the Python files for the Airflow DAGs described above.
- **Dockerfile**: This file contains a versioned Astro Runtime Docker image that provides a differentiated Airflow experience. If you want to execute other commands or overrides at runtime, specify them here.
- include: This folder contains any additional files that you want to include as part of your project. It is empty by default.
- packages.txt: Install OS-level packages needed for your project by adding them to this file. It is empty by default.
- requirements.txt: Install Python packages needed for your project by adding them to this file. It is empty by default.
- plugins: Add custom or community plugins for your project to this file. It is empty by default.
- airflow_settings.yaml: Use this local-only file to specify Airflow Connections, Variables, and Pools instead of entering them in the Airflow UI as you develop DAGs in this project.

Deploy Your Project Locally
===========================

Start Airflow on your local machine by running 'astro dev start'.

This command will spin up five Docker containers on your machine, each for a different Airflow component:

- Postgres: Airflow's Metadata Database
- Scheduler: The Airflow component responsible for monitoring and triggering tasks
- DAG Processor: The Airflow component responsible for parsing DAGs
- API Server: The Airflow component responsible for serving the Airflow UI and API
- Triggerer: The Airflow component responsible for triggering deferred tasks

When all five containers are ready the command will open the browser to the Airflow UI at http://localhost:8080/. You should also be able to access your Postgres Database at 'localhost:5432/postgres' with username 'postgres' and password 'postgres'.

Note: If you already have either of the above ports allocated, you can either [stop your existing Docker containers or change the port](https://www.astronomer.io/docs/astro/cli/troubleshoot-locally#ports-are-not-available-for-my-local-airflow-webserver).

Deploy Your Project to Astronomer
=================================

If you have an Astronomer account, pushing code to a Deployment on Astronomer is simple. For deploying instructions, refer to Astronomer documentation: https://www.astronomer.io/docs/astro/deploy-code/

Contact
=======

The Astronomer CLI is maintained with love by the Astronomer team. To report a bug or suggest a change, reach out to our support.
