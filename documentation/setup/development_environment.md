# ⚙️ Development Environment Setup

## 1. Introduction

Before starting the development of Ubuntu Nexus Bank, I needed to establish a properly configured development environment.

The aim was to create a consistent and organised working environment where I could develop, test and manage the different components of the banking data platform.

This initial setup covers Git configuration, repository management, Python installation, virtual environment creation, dependency management preparation and synthetic dataset organisation.

Establishing these foundations is important because Ubuntu Nexus Bank will involve multiple datasets, Python-based processing, data ingestion, transformation, validation and pipeline orchestration.

Rather than starting with the actual data engineering implementation immediately, I wanted to make sure that the underlying environment was properly prepared.

---

## 2. Git Installation and Configuration

### What I did

I first verified that Git was installed and accessible through the VS Code terminal.

I also checked and configured my Git username and email address. These details are used by Git to identify the author of each commit.

Commands used:

```bash
git --version

git config --global user.name

git config --global user.email
```

### Why I did it

Git is the version control system I will use to manage changes throughout the development of Ubuntu Nexus Bank.

Since this project will be developed in different stages, I need a reliable way to track changes, maintain previous versions and monitor the progress of the implementation.

Configuring my Git identity also ensures that my contributions are correctly associated with my GitHub account.

### How this helps Ubuntu Nexus Bank

- Tracks changes made to project files.
- Maintains a history of development activities.
- Allows changes to be committed and pushed to GitHub.
- Makes collaboration and project maintenance easier.
- Provides visibility into how the project develops over time.

---

## 3. Repository Version Control

### What I did

I created the Ubuntu Nexus Bank repository on GitHub and cloned it to my local machine.

The local repository is located within my GitHub projects directory and serves as my main working environment.

The repository will be used to manage the project's source code, documentation, configuration files and other supporting resources.

### Why I did it

I wanted to establish a centralised location where all project development activities could be managed.

Working with a local copy allows me to develop and test changes before committing them to the remote GitHub repository.

This also provides a way to maintain a history of the project as it develops.

### How this helps Ubuntu Nexus Bank

- Establishes a central location for project files.
- Maintains a history of project development.
- Supports regular commits and progress tracking.
- Makes the project accessible to other developers.
- Provides a foundation for collaboration and future maintenance.

---

## 4. Git Ignore Configuration

### What I did

I created and configured a .gitignore file in the root directory of the repository.

The purpose of this file is to tell Git which files and folders should be excluded from version control.

The configuration includes rules for excluding:

- Local raw datasets and temporary data files.
- Python virtual environments.
- Environment variables and local configuration files.
- Temporary execution files and logs.
- Operating system-generated files.
- IDE-specific settings.

I also tested the configuration using:

```bash
git check-ignore -v data/raw/test.csv
```

Git returned the matching rule from the .gitignore file, confirming that the test file would be ignored.

After verifying the configuration, I staged the .gitignore file, committed it and pushed it to GitHub.

### Why I did it

Not every file created during development needs to be stored in GitHub.

For example, temporary processing files, local development environments and sensitive configuration information should not automatically become part of the repository.

I therefore needed to establish rules that separate files required for project development from files that should remain local.

It is also important to understand that .gitignore prevents matching untracked files from being added automatically. It does not remove files that have already been committed.

### How this helps Ubuntu Nexus Bank

- Keeps the repository organised.
- Prevents unnecessary files from being committed.
- Reduces the risk of accidentally exposing credentials.
- Prevents local virtual environments from being pushed.
- Helps manage raw and intermediate data separately from project source files.

This is particularly important because Ubuntu Nexus Bank will involve multiple datasets and several stages of data processing.

---

## 5. Python Installation and Version Selection

### What I did

I checked the Python installations available on my machine before selecting a version for the project.

During the verification process, I identified three Python version entries:

- Python 3.14.6
- Python 3.12
- Python 3.11.9

The Python 3.12 entry was associated with a previous Anaconda installation that I had uninstalled.

When I attempted to run Python 3.12, the Python launcher returned an error because it could no longer locate the previous Anaconda executable.

I therefore selected Python 3.11.9, which was available and working correctly.

Commands used:

```bash
python --version

py -0p

py -3.11 --version
```

The Python launcher confirmed that Python 3.11.9 was accessible.

### Why I did it

Before installing project libraries or developing Python scripts, I needed to establish which Python installation was working correctly.

Having a known and consistent Python version helps reduce potential compatibility issues when introducing libraries and tools required by the project.

I also wanted to avoid depending on an installation that was no longer available on my machine.

### How this helps Ubuntu Nexus Bank

- Establishes a known Python development environment.
- Provides consistency when managing project dependencies.
- Helps reduce compatibility issues.
- Makes it easier to document the environment for other developers.
- Provides a clear starting point for developing Python-based data engineering components.

---

## 6. Python Virtual Environment Setup

### What I did

After selecting Python 3.11.9, I created a dedicated Python virtual environment inside the Ubuntu Nexus Bank repository.

I used the following command:

```bash
py -3.11 -m venv .venv
```

This created a `.venv` directory containing an isolated Python environment for the project.

I also verified that the directory had been created successfully using:

```powershell
Test-Path .venv
```

The command returned:

```text
True
```

This confirmed that the virtual environment directory existed.

### Why I did it

I did not want Ubuntu Nexus Bank to depend on Python packages installed globally on my computer.

As the project develops, we will introduce different Python libraries for data ingestion, transformation, validation and other engineering activities.

A virtual environment allows these dependencies to be managed separately from other Python projects.

### How this helps Ubuntu Nexus Bank

- Keeps project dependencies isolated.
- Reduces the risk of package conflicts.
- Makes dependency management easier.
- Supports a more organised development environment.
- Makes it easier for another developer to recreate the environment.

---

## 7. Virtual Environment Activation and Verification

### What I did

After creating the virtual environment, I initially attempted to activate it using PowerShell.

However, the activation was blocked because the system's PowerShell execution policy prevented the activation script from running.

Rather than changing the system-wide execution policy, I opened a Command Prompt terminal in VS Code and activated the environment using:

```cmd
.venv\Scripts\activate.bat
```

The terminal displayed the (.venv) prefix, confirming that the virtual environment was active.

I then verified the Python version:

```cmd
python --version
```

The output confirmed:

```text
Python 3.11.9
```

### Why I did it

Creating a virtual environment does not automatically mean that the terminal is using it.

The environment must be activated so that Python commands and subsequently installed packages use the project's isolated environment.

I also wanted to avoid changing the computer's general PowerShell execution policy just to activate this project environment.

### How this helps Ubuntu Nexus Bank

- Ensures Python commands use the correct interpreter.
- Ensures packages are installed within the project environment.
- Prevents unnecessary changes to the global Python installation.
- Supports consistent development and testing.
- Helps isolate Ubuntu Nexus Bank from other Python projects.

---

## 8. pip Installation and Verification

### What I did

With the virtual environment activated, I verified that pip was available.

I used:

```cmd
pip --version
```

The terminal returned:

```text
pip 24.0
```

The displayed installation path pointed to the project's virtual environment:

```text
ubuntu_nexus_bank\.venv\Lib\site-packages\pip
```

This confirmed that pip was running from the project's virtual environment using Python 3.11.

### Why I did it

pip is the package installer used to install and manage Python libraries.

Before introducing dependencies, I needed to confirm that the package installer was available inside the isolated environment rather than relying on a system-wide installation.

### How this helps Ubuntu Nexus Bank

- Allows us to install project-specific Python libraries.
- Keeps dependencies within the virtual environment.
- Supports controlled package management.
- Provides the foundation for creating a requirements.txt file.
- Helps another developer reproduce the project's Python environment.

**Note:** At this stage, pip has only been verified. Project-specific dependencies and the requirements.txt file will be introduced as the implementation progresses.

---

## 9. Synthetic Dataset Organisation and Management

### What I did

After preparing the initial development environment, I obtained the synthetic banking datasets created for Ubuntu Nexus Bank and placed them inside the project's local data/raw/ directory.

The dataset pack contains eight CSV files representing different banking activities:

| Dataset | File |
|---|---|
| Accounts | accounts.csv |
| Branches | branches.csv |
| Channel interactions | channel_interactions.csv |
| Customers | customers.csv |
| Fraud alerts | fraud_alerts.csv |
| Payments | payments.csv |
| Service cases | service_cases.csv |
| Transactions | transactions.csv |

I also included the DATA_DICTIONARY.json file, which provides information about the datasets, their structures and the fields they contain.

To keep the project organised, I created three directories:

```text
data/
│
├── raw/
├── processed/
└── quarantine/
```

Each directory has a specific purpose.

**Raw**

Stores the original source datasets before any transformations are applied.

**Processed**

Will store data produced during processing and transformation activities.

**Quarantine**

Will hold records that fail validation or data quality checks and require further investigation.

### Why I did it

I wanted to establish a clear separation between original source data, processed data and records that may contain data quality issues.

This is important because the project will involve multiple stages of data ingestion, transformation and validation.

Keeping these stages organised makes it easier to understand where data originates, how it changes and what happens when records fail validation.

I also configured the .gitignore file to exclude files inside data/raw/ from Git tracking.

I verified this using:

```bash
git check-ignore -v data/raw/customers.csv
```

Git successfully identified the exclusion rule defined in .gitignore.

I then ran:

```bash
git status
```

The result confirmed that the repository had a clean working tree and that the raw datasets were not being included in Git.

### How this helps Ubuntu Nexus Bank

This organisation provides the foundation for implementing the Medallion Architecture.

- **Bronze Layer:** The original datasets will be ingested while preserving their source information.
- **Silver Layer:** Data will be cleaned, standardised and validated. Records that fail specific quality checks can be directed to quarantine.
- **Gold Layer:** Validated data will be modelled into business-ready datasets for reporting and analytics.

Keeping raw datasets outside GitHub also helps prevent unnecessary data files from being committed alongside source code and documentation.

It keeps the repository focused on the engineering solution while allowing the datasets to remain available locally for development.

### Dataset availability and reproducibility

Because the raw datasets are excluded from Git tracking, another developer cloning the repository will not automatically receive the source CSV files.

The dataset pack and its data dictionary must therefore be made available separately, together with instructions explaining where the files should be placed.

This is an important consideration when designing a project that another engineer should be able to reproduce.

---

## 10. Summary of Configuration

The following table summarises the development environment established so far.

| Component | Configuration | Status |
|---|---|---|
| Version control | Git 2.52.0 | Verified |
| Repository | GitHub – Ubuntu Nexus Bank | Configured |
| Git identity | Username and email configured | Verified |
| Repository protection | .gitignore | Committed and pushed |
| Python | 3.11.9 | Selected |
| Virtual environment | .venv | Created |
| Environment activation | Windows CMD | Verified |
| Python interpreter | Python 3.11.9 inside .venv | Verified |
| Package installer | pip 24.0 | Verified |
| Raw datasets | Eight synthetic CSV datasets | Organised locally |
| Data dictionary | DATA_DICTIONARY.json | Added locally |
| Data directories | raw, processed and quarantine | Created |

---

## 11. Reproducing the Development Environment

One of the objectives of Ubuntu Nexus Bank is to make the project understandable and reproducible by another developer.

Someone working on this project should be able to clone the repository, configure their own environment and continue development without depending on my local machine.

The initial setup can be reproduced using the following steps.

### 1. Clone the repository

```bash
git clone <repository-url>
```

### 2. Navigate into the project directory

```bash
cd ubuntu_nexus_bank
```

### 3. Create the virtual environment

```bash
py -3.11 -m venv .venv
```

### 4. Activate the environment using Windows Command Prompt

```cmd
.venv\Scripts\activate.bat
```

### 5. Verify Python

```cmd
python --version
```

### 6. Obtain the synthetic datasets

Obtain the Ubuntu Nexus Bank synthetic dataset pack separately and place the CSV files and data dictionary inside the project's data/raw/ directory.

### 7. Install project dependencies

Once the project's requirements.txt file has been created:

```bash
pip install -r requirements.txt
```

This final step will become applicable once the project dependencies have been defined.

---

## 12. Conclusion

The initial development environment for Ubuntu Nexus Bank has been established.

I have configured Git, created and connected the GitHub repository, introduced repository protection through .gitignore and created an isolated Python environment using Python 3.11.9.

I have also organised the synthetic banking datasets into separate directories for raw, processed and quarantined data.

These activities might appear to be basic preparation, but they establish important foundations for the engineering work that follows.

As the project develops, we will need to manage multiple datasets, introduce Python libraries, build ingestion and transformation processes, implement data quality checks and orchestrate different pipeline activities.

Having an organised and reproducible environment from the beginning will make these activities easier to manage, test, document and maintain.

The next stage is to inspect and profile the eight source datasets so that we understand their structures, relationships, record counts and potential data quality issues before designing the ingestion process.