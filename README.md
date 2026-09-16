# MNIST: ResNet18 vs. ResNet18 Feature Extractor + PQC

This project evaluates and benchmarks two models under identical conditions for MNIST handwritten digit classification:

1. **ResNet18 Baseline**
2. **ResNet18 Feature Extractor (Frozen) + PennyLane PQC Classifier**

The quantum circuit is simulated using a noise-free quantum state simulator (`default.qubit`).

---

## 📁 Directory Structure

- `main.py`: Entry point for running experiments
- `src/config.py`: Experiment configuration and hyperparameters
- `src/data/mnist_loader.py`: MNIST data loader pipeline
- `src/models/resnet_baseline.py`: Baseline ResNet18 architecture
- `src/models/hybrid_pqc.py`: Frozen feature extractor + PQC classification head
- `src/training/engine.py`: Training/evaluation loops and comparative performance logging
- `src/training/feature_cache.py`: Extracted feature caching mechanism
- `src/utils/seed.py`: Random seed and compute device configuration utilities

---

## 🚀 Installation

```bash
pip install -r requirements.txt
```

---

## 💻 Usage

### Run Default Experiment
```bash
python main.py
```

### CLI Argument Examples
Customize training epochs, qubit count, and quantum variational layers:

```bash
python main.py --epochs-baseline 3 --epochs-hybrid 3 --n-qubits 4 --q-layers 2
```
