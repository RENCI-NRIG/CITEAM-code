# CITEAM-code

Code for CITEAM training examples. This is separate from RENCI-NRIG/CITEAM — that one is just used for the website.

## Running the Notebooks Locally

### Prerequisites

You need **Python 3.9+**, **pip**, and **Jupyter**. The instructions below start from scratch, assuming nothing is installed.

---

### macOS

#### 1. Install Homebrew (if not already installed)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### 2. Install Python

```bash
brew install python
```

Verify:

```bash
python3 --version
```

#### 3. Clone the repository

```bash
git clone https://github.com/RENCI-NRIG/CITEAM-code.git
cd CITEAM-code
```

#### 4. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

#### 5. Install dependencies

```bash
pip install --upgrade pip
pip install jupyter numpy scipy matplotlib hyperspy diffsims ase imagecodecs diffpy.structure orix pyxem ipympl
```

#### 6. Launch Jupyter

```bash
jupyter notebook
```

This opens a browser window. Navigate to the `notebooks/` folder and open any notebook.

---

### Windows

#### 1. Install Python

Download and install Python 3.9+ from [python.org](https://www.python.org/downloads/). During installation, **check the box "Add Python to PATH"**.

Verify by opening **Command Prompt** or **PowerShell**:

```cmd
python --version
```

#### 2. Install Git (if not already installed)

Download and install from [git-scm.com](https://git-scm.com/download/win).

#### 3. Clone the repository

```cmd
git clone https://github.com/RENCI-NRIG/CITEAM-code.git
cd CITEAM-code
```

#### 4. Create and activate a virtual environment

```cmd
python -m venv venv
venv\Scripts\activate
```

#### 5. Install dependencies

```cmd
pip install --upgrade pip
pip install jupyter numpy scipy matplotlib hyperspy diffsims ase imagecodecs diffpy.structure orix pyxem ipympl
```

#### 6. Launch Jupyter

```cmd
jupyter notebook
```

This opens a browser window. Navigate to the `notebooks/` folder and open any notebook.

---

### Troubleshooting

- **Virtual environment not activating on Windows PowerShell:** You may need to run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` first.
- **Missing data files:** Some notebooks load data from `BasicData/`, `IntermediateData/`, or `AdvancedData/` folders. Make sure these directories and their contents are present alongside the notebooks.
- **Deactivating the virtual environment:** Run `deactivate` in your terminal when done.
