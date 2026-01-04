# Applied Quantum Computing with Qiskit

This repository contains a comprehensive implementation of quantum algorithms using the **Qiskit SDK**. The project focuses on bridging the gap between theoretical quantum circuits and their execution on noisy intermediate-scale quantum (NISQ) hardware.

## 📌 Project Overview

This project was developed as part of an advanced "Introduction to Quantum Computing" course. It demonstrates the full workflow of quantum programming: mapping problems to circuits, transpiling for specific backends, and analyzing physical noise characteristics.

### Key Features
* **Hardware vs. Simulation Analysis:** A comparative study of **100-qubit GHZ states**, analyzing signal decay and decoherence on real IBM Quantum processors versus ideal local simulators.
* **Grover's Algorithm Implementation:** End-to-end implementation of Grover's Search from scratch using elementary gates.
* **Noise Mitigation:** Utilizing error mitigation techniques and dynamical decoupling on IBM's superconducting qubits.

## 🛠️ Technologies Used
* **Language:** Python 3.12
* **SDK:** Qiskit (IBM Quantum)
* **Primitives:** `EstimatorV2`, `StatevectorSampler`
* **Visualization:** Matplotlib
* **Backend:** `ibm_brisbane` (Real Hardware) & `AerSimulator` (Local Simulation)

## 📊 Key Findings

### 1. Entanglement Scaling (GHZ State)
I compared the execution of a 100-qubit GHZ state on a simulator vs. real hardware.
* **Simulator:** Maintained a perfect expectation value of 1.0 across all qubits.
* **Real Hardware:** Showed exponential signal decay due to physical noise (decoherence and gate errors) as the circuit depth increased.
> *Detailed graphs and analysis can be found in the notebook.*

### 2. Grover's Search Algorithm
Implemented the search algorithm to locate marked states ('011' and '0011') with high probability, demonstrating the quadratic speedup of quantum search over classical unstructured search.

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)