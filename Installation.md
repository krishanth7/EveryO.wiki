> **EveryO documentation · v0.5.0**
> Current source: [v0.5.0 release](https://github.com/krishanth7/EveryO/releases/tag/v0.5.0) · [Installation](Installation) · [Quick Start](Quick-Start) · [API](API-Reference) · [Release Process](Release-Process)
> **Scope:** CPU-first research framework. Independent production certification, external penetration testing, and sustained deployed-load qualification are **not** established.


<div align="center">

# Installation

### EveryO — Official Installation & Environment Configuration Guide

**Prepare · Install · Configure · Verify**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![EveryO](https://img.shields.io/badge/EveryO-v0.5.0-2563EB?style=for-the-badge)](https://github.com/krishanth7/EveryO)
[![License](https://img.shields.io/badge/License-MIT-16A34A?style=for-the-badge)](https://github.com/krishanth7/EveryO/blob/main/LICENSE)

**Install EveryO and prepare a reliable Python machine learning development environment.**

[**Home**](Home) · [**Getting Started**](Getting-Started) · [**Quick Start**](Quick-Start) · [**Repository**](https://github.com/krishanth7/EveryO)

---

**Maintained By & Owner:** **EveryO Contributors & [@krishanth7](https://github.com/krishanth7)**

</div>

> [!IMPORTANT]
> **Installation Overview**
>
> EveryO requires Python 3.9 or newer. The standard installation uses NumPy-based computation and does not require a GPU.
>
> Optional integrations may require additional dependencies, compatible hardware, and environment-specific configuration.

---

## Table of Contents

1. [System Requirements](#1-system-requirements)
2. [Installation Methods](#2-installation-methods)
3. [Windows Installation](#3-windows-installation)
4. [Linux Installation](#4-linux-installation)
5. [macOS Installation](#5-macos-installation)
6. [Optional Dependencies](#6-optional-dependencies)
7. [CUDA Configuration](#7-cuda-configuration)
8. [Installation Verification](#8-installation-verification)
9. [Development Installation](#9-development-installation)
10. [Troubleshooting](#10-troubleshooting)
11. [Next Steps](#11-next-steps)

---

# 1. System Requirements

| Component | Requirement |
|:---|:---|
| **Python** | 3.9 or newer |
| **Package Manager** | pip |
| **Git** | Required for cloning |
| **Primary Backend** | NumPy |
| **Visualization** | Matplotlib |
| **GPU** | Optional |
| **Operating System** | Compatible Windows, Linux, or macOS environment |

### Verify Python

```bash
python --version
```

On systems using `python3`:

```bash
python3 --version
```

### Verify pip

```bash
python -m pip --version
```

### Verify Git

```bash
git --version
```

> [!NOTE]
> Operating-system compatibility depends on the installed Python version, dependency availability, and optional backend requirements.

---

# 2. Installation Methods

EveryO supports installation from its GitHub source repository.

## 2.1 Clone the Repository

```bash
git clone https://github.com/krishanth7/EveryO.git
cd EveryO
```

## 2.2 Standard Installation

```bash
python -m pip install -e .
```

This installs EveryO in editable mode, making it suitable for local development and experimentation.

## 2.3 Development Installation

```bash
python -m pip install -e ".[dev]"
```

This includes the project's declared development dependencies.

---

# 3. Windows Installation

## Step 1 — Install Python

Download Python from:

https://www.python.org/downloads/

Ensure Python is accessible from your terminal.

## Step 2 — Clone EveryO

Open PowerShell:

```powershell
git clone https://github.com/krishanth7/EveryO.git
cd EveryO
```

## Step 3 — Create a Virtual Environment

```powershell
python -m venv .venv
```

## Step 4 — Activate the Environment

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell prevents script execution, use Command Prompt activation instead:

```cmd
.venv\Scripts\activate.bat
```

## Step 5 — Install EveryO

```powershell
python -m pip install --upgrade pip
python -m pip install -e .
```

## Step 6 — Verify

```powershell
everyo info
everyo doctor
```

---

# 4. Linux Installation

## Step 1 — Verify Python

```bash
python3 --version
```

Ensure the Python virtual environment module and pip are available for your distribution.

## Step 2 — Clone EveryO

```bash
git clone https://github.com/krishanth7/EveryO.git
cd EveryO
```

## Step 3 — Create and Activate Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Step 4 — Install

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

## Step 5 — Verify

```bash
everyo info
everyo doctor
```

---

# 5. macOS Installation

## Step 1 — Verify Python

```bash
python3 --version
```

## Step 2 — Clone the Repository

```bash
git clone https://github.com/krishanth7/EveryO.git
cd EveryO
```

## Step 3 — Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Step 4 — Install EveryO

```bash
python -m pip install --upgrade pip
python -m pip install -e .
```

## Step 5 — Verify

```bash
everyo info
everyo doctor
```

> [!NOTE]
> CUDA acceleration generally requires a supported NVIDIA GPU environment and is not available on current Apple Silicon Macs through NVIDIA CUDA.

---

# 6. Optional Dependencies

EveryO declares optional dependency groups for additional functionality.

| Extra | Purpose | Installation |
|:---|:---|:---|
| `dev` | Testing and development | `pip install -e ".[dev]"` |
| `tensorflow` | TensorFlow integration | `pip install -e ".[tensorflow]"` |
| `onnx` | ONNX functionality | `pip install -e ".[onnx]"` |
| `yaml` | YAML support | `pip install -e ".[yaml]"` |
| `cuda` | CUDA build dependencies | `pip install -e ".[cuda]"` |

### Install Multiple Extras

```bash
python -m pip install -e ".[dev,onnx,yaml]"
```

Optional dependency installation does not guarantee compatibility with every operating system or Python version.

---

# 7. CUDA Configuration

CUDA is an optional acceleration path.

### Prerequisites

Depending on the EveryO CUDA implementation and build configuration, requirements may include:

- Compatible NVIDIA GPU.
- Supported GPU driver.
- CUDA toolkit.
- Native compilation toolchain.
- Required Python build dependencies.

### Install Declared CUDA Dependencies

```bash
python -m pip install -e ".[cuda]"
```

### Check NVIDIA GPU Availability

On supported NVIDIA systems:

```bash
nvidia-smi
```

> [!WARNING]
> The `cuda` extra alone does not compile, configure, or validate every CUDA component. Follow the repository's CUDA build instructions and test the resulting backend on the intended hardware.

---

# 8. Installation Verification

## 8.1 Check Package Metadata

```bash
python -m pip show everyo
```

## 8.2 Verify Python Import

```bash
python -c "import everyo; print('EveryO import successful')"
```

## 8.3 Inspect CLI Information

```bash
everyo info
```

## 8.4 Run Environment Diagnostics

```bash
everyo doctor
```

## 8.5 Inspect Available Commands

```bash
everyo --help
```

### Verification Checklist

- [ ] Python 3.9 or newer is installed.
- [ ] Virtual environment is configured.
- [ ] EveryO installation completes successfully.
- [ ] Python import succeeds.
- [ ] CLI commands execute.
- [ ] Required optional dependencies are installed.
- [ ] Hardware-specific functionality is validated separately.

---

# 9. Development Installation

For contributors, install the development dependencies:

```bash
python -m pip install -e ".[dev]"
```

### Run Tests

```bash
python -m pytest
```

### Run Linting

```bash
ruff check .
```

### Verify Formatting

```bash
ruff format --check .
```

Some tests require optional dependencies or specific hardware and may be skipped in unsupported environments.

For contribution standards, read:

[CONTRIBUTING.md](https://github.com/krishanth7/EveryO/blob/main/CONTRIBUTING.md)

---

# 10. Troubleshooting

<details>
<summary><strong>Python is not recognized</strong></summary>

Verify Python installation and the configured executable path.

On Linux or macOS, try `python3`.

</details>

<details>
<summary><strong>No module named everyo</strong></summary>

Activate the intended virtual environment and reinstall:

```bash
python -m pip install -e .
```

</details>

<details>
<summary><strong>everyo command not found</strong></summary>

Confirm the package is installed and the environment's executable directory is active.

```bash
python -m pip show everyo
```

</details>

<details>
<summary><strong>Optional dependency missing</strong></summary>

Install the appropriate optional dependency group.

Example:

```bash
python -m pip install -e ".[onnx]"
```

</details>

<details>
<summary><strong>CUDA backend unavailable</strong></summary>

Check GPU availability, driver compatibility, CUDA toolkit installation, and native extension build requirements.

CUDA functionality must be verified independently of CPU functionality.

</details>

<details>
<summary><strong>Tests fail or are skipped</strong></summary>

Inspect the failure output, dependency configuration, and relevant pytest markers.

Skipped tests do not establish that the skipped functionality passed validation.

</details>

---

# 11. Next Steps

Once installation is complete, continue your EveryO learning journey.

| Page | Description |
|:---|:---|
| [Home](Home) | Return to the Wiki homepage |
| [Getting Started](Getting-Started) | Review developer onboarding |
| [Quick Start](Quick-Start) | Begin working with EveryO |
| [Tensor Engine](Tensor-Engine) | Explore tensor operations |
| [Automatic Differentiation](Automatic-Differentiation) | Understand gradients |
| [Framework Architecture](Framework-Architecture) | Explore internal design |
| [API Reference](API-Reference) | Review public interfaces |

*Some linked Wiki pages may not yet exist.*

---

<div align="center">

### Installation Guide — Complete

**Your next step: [Quick Start →](Quick-Start)**

---

**EveryO — Open Machine Learning. Built for Developers.**

**Maintained By & Owner:**  
**EveryO Contributors & [@krishanth7](https://github.com/krishanth7)**

*MIT Licensed · Open Source · Community Driven*

**© 2026 EveryO Contributors**

</div>
