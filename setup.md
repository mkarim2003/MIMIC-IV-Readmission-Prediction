## MIMIC-IV Project Setup and Environment Configuration

This document outlines the end-to-end configuration required to run the MIMIC-IV 30-Day Readmission Prediction ML Project, demonstrating essential data engineering skills.

### 1. Environment Setup
* **WSL Installation:** Installed and configured the Ubuntu environment using Windows Subsystem for Linux (WSL).
* **Database:** Installed and initialized **PostgreSQL** within the WSL environment to host the MIMIC-IV data.
* **Development Tools:** Installed **Python** and configured necessary data science libraries.
* **Database Management:** Installed **pgAdmin** on Windows and successfully established a connection to the PostgreSQL instance running in WSL, demonstrating cross-environment database management.

### 2. Data Acquisition
* **PhysioNet Access:** Secured access credentials for the MIMIC-IV dataset on PhysioNet.org.
* **Raw Data Download:** Used the `wget` utility with authentication and recursive flags to download the large MIMIC-IV CSV files.
* **Schema Acquisition:** Used `git clone` to acquire the official MIMIC-code repository, containing all necessary SQL schema scripts.

### 3. Database Loading
* **Schema Creation:** Executed SQL commands in pgAdmin/psql to create the necessary schemas (`mimiciv_hosp`, `mimiciv_icu`).
* **Table Creation:** Used the official `create.sql` scripts to define all empty MIMIC-IV tables.
* **Data Loading:** Utilized the highly efficient PostgreSQL `\copy` command to load the multi-gigabyte CSV files into their respective tables, completing the database setup.

**Status:** The full MIMIC-IV dataset is loaded, indexed, and the environment is ready for SQL Feature Engineering.
