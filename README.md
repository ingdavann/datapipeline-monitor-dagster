# How to Install Dagster

[Dagster](https://dagster.io/) is an open-source data orchestration
platform for building, scheduling, monitoring, and managing data
pipelines.

It can coordinate workflows that use Python, Airbyte, PostgreSQL, and
dbt.

## 1. Prerequisites

Install:

-   Python 3.10 or newer (check the requirements for the Dagster version
    you plan to use).
-   pip.
-   VS Code or another code editor.

Check your versions:

``` bash
python --version
pip --version
```

## 2. Create a project directory

``` bash
mkdir dagster-project
cd dagster-project
```

## 3. Create and activate a virtual environment

A virtual environment keeps project dependencies separate from other
Python projects.

### Windows

``` powershell
python -m venv .venv
.venv\Scripts\activate
```

### macOS / Linux

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

After activation, your terminal should show the environment name,
usually `(.venv)`.

## 4. Install Dagster

Install Dagster and its web UI:

``` bash
pip install dagster dagster-webserver
```

For PostgreSQL integration, install:

``` bash
pip install dagster-postgres psycopg2-binary
```

If you want the Dagster project scaffolding CLI, install:

``` bash
pip install dagster-dg-cli
```

> Keep Dagster-related packages on compatible versions. Installing them
> together with pip generally helps pip resolve compatible releases.

## 5. Create a Dagster project

One recommended way to create a new project is with the Dagster project
creator:

``` bash
pip install uv
uvx create-dagster@latest project my-dagster-project
```

Follow the prompts if the command asks for project options.

If you have already created a project, skip this step and navigate to
its directory.

## 6. Start Dagster

Navigate to the project directory:

``` bash
cd my-dagster-project
```

Start the local development server:

``` bash
dagster dev
```

Open the Dagster web interface:

<http://localhost:3000>

Keep the terminal running while you use the web interface. Press
`Ctrl+C` in the terminal to stop the development server.

## 7. Verify the installation

Check the installed CLI version:

``` bash
dagster --version
```

If the command is not found, confirm that your virtual environment is
activated and that the installation completed successfully.

## 8. Suggested data engineering architecture

Dagster can orchestrate a pipeline that uses Airbyte, PostgreSQL, and
dbt.

``` text
WordPress databases
        |
        v
     Airbyte
        |
        v
PostgreSQL (Raw)
        |
        v
       dbt
        |
        v
PostgreSQL (Data Warehouse)

Dagster coordinates and monitors the workflow.
```

Typical responsibilities:

1.  **Airbyte** --- Extract data from WordPress databases and load it
    into the raw PostgreSQL database.
2.  **PostgreSQL (Raw)** --- Store the source data.
3.  **dbt** --- Transform raw data into analytics-ready models.
4.  **PostgreSQL (Data Warehouse)** --- Store the transformed data.
5.  **Dagster** --- Orchestrate and monitor pipeline steps,
    dependencies, schedules, and runs.

## 9. What to learn next

After installation, learn these Dagster concepts in order:

1.  **Assets** --- Represent data objects and the computations that
    produce them.
2.  **Jobs** --- Define units of work to execute.
3.  **Schedules** --- Run jobs at specified times.
4.  **Sensors** --- Trigger work when an event or condition occurs.
5.  **Resources and configuration** --- Manage connections and
    configurable inputs.
6.  **Monitoring and run history** --- Inspect pipeline execution and
    troubleshoot failures.

## Official documentation

-   [Dagster documentation](https://docs.dagster.io/)
-   [Dagster
    installation](https://docs.dagster.io/getting-started/installation)
-   [Dagster project
    creation](https://docs.dagster.io/getting-started/quickstart)
