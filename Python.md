- - -
# 1. Python

## 1.1 pip basics

- How do you install a pip package?
```bash
pip install package
# Install using a specific Python version
python3.11 -m pip install requests
```

- What is a `.whl` file?
  - **Wheel** file → pre-built binary package for Python.

```bash
pip install file.whl
```
## 1.2 Python Virtual Environment

Create an **isolated Python environment** where you can:
- Install packages without affecting the system Python
- Run scripts using specific versions of tools
- Avoid conflicts or detection by sysadmins or EDRs

When should you use one?
- Run tools without installing them system-wide (less detectable)
- Safely try libraries or PoCs without polluting system packages
- Pin exact package versions to avoid breaking changes
- Multiple projects, each with their own dependencies

```bash
python3 --version
sudo apt install python3-venv

# python3 -m venv: Python’s built-in virtualenv creator
# venv-name: name of the new directory/environment
python3 -m venv venv-name

# Activate
source venv-name/bin/activate

# Prompt will change when "inside" virtual environment
(venv-name) user@host:~$

# Install packages without polluting system Python
# Installs into `venv-name/lib/...`, NOT `/usr/lib/`
# Only active when the virtual environment is active
pip install requests

# Deactivate the environment
deactivate
```

- - -