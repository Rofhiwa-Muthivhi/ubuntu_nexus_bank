# ⚙️ Development Environment Setup

## 1. Introduction

Before starting the development of Ubuntu Nexus Bank, I needed to establish a properly configured development environment.

The aim was to ensure that the project has a consistent and organised working environment where I can develop, test and manage the different components of the banking data platform.

This setup covers Git configuration, repository management, Python installation, virtual environment creation and dependency management.

Establishing these foundations is important because the project will involve multiple development tools, Python libraries, data processing activities and pipeline implementations.

---

## 2. Git Installation and Configuration

### What I did

I verified that Git was installed and accessible through the VS Code terminal.

I also checked and configured my Git username and email address, which Git uses to identify the author of each commit.

Commands used:

```bash
git --version

git config --global user.name

git config --global user.email
```

### Why I did it

Git is the version control system used to manage changes made throughout the development of Ubuntu Nexus Bank.

Since this project will be developed in stages, I need a reliable way to track changes, maintain previous versions and document the progress of the implementation.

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

I created the Ubuntu Nexus Bank repository on GitHub, cloned it to my local machine and configured it as my working project directory.

The repository serves as the central location for managing the project's source code, documentation, configuration files and supporting resources.

### Why I did it

I wanted to establish a centralised location where all project development activities could be managed.

Working with a local copy allows me to develop and test changes before committing them to the remote GitHub repository.

### How this helps Ubuntu Nexus Bank

- Establishes a central location for project files.
- Maintains a history of project development.
- Supports regular commits and progress tracking.
- Makes the project accessible to other developers.
- Provides a foundation for making the project a public learning platform.

---

## 4. Git Ignore Configuration

### What I did

I created and configured a .gitignore file in the root directory of the repository.

The file contains rules that tell Git which files and folders should be excluded from version control.

These include:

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

The .gitignore file was then committed and pushed to GitHub.

### Why I did it

Not every file created during development needs to be stored in GitHub.

For example, temporary processing files, local development environments and sensitive configuration information should not automatically become part of the public repository.

I therefore needed to establish rules that separate files required for project development from files that should remain local.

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

I therefore selected Python 3.11.9, which was available and working correctly.

Commands used:

```bash
python --version

py -0p

py -3.11 --version
```

### Why I did it

Before installing project libraries or developing Python scripts, I needed to establish which Python installation was working correctly.

Using a consistent Python version helps reduce potential compatibility issues when introducing libraries and tools required by the project.

### How this helps Ubuntu Nexus Bank

- Establishes a known Python development environment.
- Provides consistency when managing project dependencies.
- Helps reduce compatibility issues.
- Makes it easier to document the environment for other developers.
- Provides a clear starting point for developing Python-based data engineering components.

---

## 6. Python Virtual Environment Setup

### What I did

I created a dedicated Python virtual environment inside the Ubuntu Nexus Bank repository.

I used the following command:

```bash
py -3.11 -m venv .venv
```

This created a .venv directory containing the isolated Python environment for the project.

I also verified that the directory had been created successfully using:

```powershell
Test-Path .venv
```

The command returned True, confirming that the directory existed.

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

After creating the virtual environment, I attempted to activate it using PowerShell.

The activation was blocked because the system's PowerShell execution policy prevented the activation script from running.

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

### How this helps Ubuntu Nexus Bank

- Ensures Python commands use the correct interpreter.
- Ensures packages are installed within the project environment.
- Prevents unnecessary changes to the global Python installation.
- Supports consistent development and testing.

---

## 8. pip Installation and Verification

### What I did

I verified that pip was available inside the activated virtual environment.

I used:

```cmd
pip --version
```

The terminal returned:

```text
pip 24.0
```

The displayed installation path pointed to:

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

---

## 9. Summary of Configuration

The following table summarises the development environment established so far.

| Component | Configuration | Status |
|---|---|---|
| Version control | Git 2.52.0 | Verified |
| Repository | GitHub – Ubuntu Nexus Bank | Configured |
| Git identity | Username and email configured | Verified |
| Repository protection | .gitignore | Committed |
| Python | 3.11.9 | Selected |
| Virtual environment | .venv | Created |
| Environment activation | Windows CMD | Verified |
| Python interpreter | Python 3.11.9 inside .venv | Verified |
| Package installer | pip 24.0 | Verified |

---

## 10. Reproducing the Development Environment

Another developer working on Ubuntu Nexus Bank should be able to establish a similar environment by following these steps:

**1. Clone the repository**

```bash
git clone <repository-url>
```

**2. Navigate into the project directory**

```bash
cd ubuntu_nexus_bank
```

**3. Create the virtual environment**

```bash
py -3.11 -m venv .venv
```

**4. Activate the environment using Windows Command Prompt**

```cmd
.venv\Scripts\activate.bat
```

**5. Verify Python**

```cmd
python --version
```

Once the environment is established, the developer can install the project dependencies using the requirements file, which will be introduced as part of the next configuration stage.

---

## 11. Conclusion

The initial development environment for Ubuntu Nexus Bank has been established.

I have configured Git, introduced repository protection through .gitignore and created an isolated Python environment using Python 3.11.9.

These activities establish the foundation required to develop the banking data platform in an organised and controlled manner.

As development progresses, the environment and its dependencies will be documented and maintained to make the project easier to understand, reproduce and extend.