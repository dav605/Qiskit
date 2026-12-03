# Quantum Computing with Qiskit

A beginner-friendly collection of Qiskit notebooks for learning the fundamentals of quantum computing.
This repository introduces quantum circuits, single-qubit gates, multi-qubit gates, circuit drawing, Qiskit's little-endian qubit ordering, running a first simulation, statevectors and operators, `SparsePauliOp`, visualization, parameterized quantum circuits, circuit building blocks, Qiskit primitives, mid-circuit measurement with classical controls, and the Qiskit circuit library through short, hands-on Jupyter notebooks, along with practice sets to test your understanding.
No prior quantum computing experience is required, only a basic familiarity with Python.

## 📚 Contents

| Notebook | Description |
|----------|-------------|
| Quantum_circuit.ipynb | Introduction to quantum circuits and their basic components |
| Single_qubit_gates.ipynb | Introduction to single-qubit gates and their effect on quantum states |
| Multiple_qubit_gate.ipynb | Introduction to multi-qubit gates and how they act on more than one qubit |
| Drawing_circuits.ipynb | Introduction to drawing and visualizing quantum circuits in Qiskit |
| Little_Endian.ipynb | Introduction to little-endian qubit ordering in Qiskit |
| Practice_set1.ipynb | Practice problems to review the concepts covered in the earlier notebooks |
| First_simulation.ipynb | Introduction to running a quantum circuit simulation in Qiskit |
| Statevector_and_operators.ipynb | Introduction to statevectors and operators in Qiskit |
| Sparse_pauli_op.ipynb | Introduction to `SparsePauliOp` in Qiskit |
| Visualization.ipynb | Introduction to visualizing quantum states and results in Qiskit |
| Practice_set_2.ipynb | Practice problems covering statevectors and operators, `SparsePauliOp`, and visualization |
| Parameterized_Quantum_Circuits.ipynb | Introduction to parameterized quantum circuits in Qiskit |
| building_blocks.ipynb | Introduction to building blocks for quantum circuits in Qiskit |
| primitives.ipynb | Introduction to Qiskit primitives |
| Practice_set_3.ipynb | Practice problems covering parameterized quantum circuits, building blocks, and primitives |
| Mid_circuit_measurement.ipynb | Introduction to mid-circuit measurement and classical controls in Qiskit |
| Circuit_library.ipynb | Introduction to the Qiskit circuit library, including `QFT`, `EfficientSU2`, `RealAmplitudes`, `TwoLocal`, and `PauliEvolutionGate` |

### What you'll learn

**Quantum_circuit.ipynb**
- Creating a `QuantumCircuit`
- Working with qubits and classical bits
- Adding basic operations to a circuit
- Visualizing circuits

**Single_qubit_gates.ipynb**
- What single-qubit gates are
- How gates change a qubit's state
- Inspecting quantum states using statevectors in Qiskit

**Multiple_qubit_gate.ipynb**
- What multi-qubit gates are
- How gates act on more than one qubit in a circuit

**Drawing_circuits.ipynb**
- Drawing quantum circuits in Qiskit
- Reading and understanding circuit diagrams

**Little_Endian.ipynb**
- What little-endian ordering means in Qiskit
- How it affects the order of qubits and measurement results

**Practice_set1.ipynb**
- Practice problems to reinforce the concepts from the notebooks above

**First_simulation.ipynb**
- Running a quantum circuit on a simulator in Qiskit

**Statevector_and_operators.ipynb**
- Working with statevectors in Qiskit
- Using operators in Qiskit

**Sparse_pauli_op.ipynb**
- Working with `SparsePauliOp` in Qiskit

**Visualization.ipynb**
- Visualizing quantum states and results in Qiskit

**Practice_set_2.ipynb**
- Practice problems on `Statevector_and_operators.ipynb`, `Sparse_pauli_op.ipynb`, and `Visualization.ipynb`

**Parameterized_Quantum_Circuits.ipynb**
- Building quantum circuits with parameters in Qiskit

**building_blocks.ipynb**
- Using building blocks to construct quantum circuits in Qiskit

**primitives.ipynb**
- Working with Qiskit primitives

**Practice_set_3.ipynb**
- Practice problems on `Parameterized_Quantum_Circuits.ipynb`, `building_blocks.ipynb`, and `primitives.ipynb`

**Mid_circuit_measurement.ipynb**
- Measuring qubits in the middle of a circuit
- Using classical controls in Qiskit

**Circuit_library.ipynb**
- Exploring the Qiskit circuit library
- Working with `QFT`, `EfficientSU2`, `RealAmplitudes`, `TwoLocal`, and `PauliEvolutionGate`

## 🚀 Getting Started

The notebooks use **Python**, **Qiskit**, and **Jupyter Notebook**.

### Installation

```bash
pip install qiskit
pip install jupyter
```

> **Tip:** Circuit drawings and state plots may also need extra visualization packages. If you see an error when drawing a circuit, install them with:
>
> ```bash
> pip install matplotlib pylatexenc
> ```

### Running the notebooks

1. Clone this repository:

   ```bash
   git clone https://github.com/dav605/Qiskit.git
   cd Qiskit
   ```

2. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

3. Open a notebook from the file browser and run the cells in order.

We recommend following the notebooks in this order: `Quantum_circuit.ipynb`, then `Single_qubit_gates.ipynb`, `Multiple_qubit_gate.ipynb`, `Drawing_circuits.ipynb`, `Little_Endian.ipynb`, `Practice_set1.ipynb`, `First_simulation.ipynb`, `Statevector_and_operators.ipynb`, `Sparse_pauli_op.ipynb`, `Visualization.ipynb`, `Practice_set_2.ipynb`, `Parameterized_Quantum_Circuits.ipynb`, `building_blocks.ipynb`, `primitives.ipynb`, `Practice_set_3.ipynb`, `Mid_circuit_measurement.ipynb`, and `Circuit_library.ipynb`.
