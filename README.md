# Qiskit QAOA Max-Cut Tutorial

A Jupyter notebook walkthrough of the Quantum Approximate Optimization Algorithm (QAOA) applied to the Max-Cut problem. It covers graph modeling, conversion to an Ising Hamiltonian, circuit construction, hybrid optimization, and result visualization, with examples ranging from a small graph to a 100-node problem.

## Requirements

- Python 3.10 or newer
- pip
- An IBM Quantum account and API token only if you want to run on IBM Quantum hardware

## Setup

Create and activate a virtual environment from the repository root:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On macOS or Linux, activate the environment with:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the tutorial

Start Jupyter and open `Qiskit_tutorial.ipynb`:

```bash
python -m jupyter lab
```

Run the notebook cells from top to bottom. The notebook includes a local Aer simulator fallback when it cannot connect to IBM Quantum Runtime.

## Optional: IBM Quantum hardware

Set your IBM Quantum API token in the environment before starting Jupyter. For example, in PowerShell:

```powershell
$env:IBM_QUANTUM_TOKEN = "<your IBM Quantum API token>"
python -m jupyter lab
```

The notebook reads the token from `IBM_QUANTUM_TOKEN`; it is not stored in the notebook or repository. Do not commit tokens or `.env` files. Hardware access depends on your IBM Quantum account and available backends.

## Repository contents

- `Qiskit_tutorial.ipynb` — the end-to-end QAOA Max-Cut tutorial
- `requirements.txt` — Python dependencies used by the notebook
