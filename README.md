# Neural Networks from Scratch

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)

## Overview

This project explores the mathematical foundations, implementation, and experimental evaluation of artificial neural networks from scratch using Python and NumPy.

The study investigates the progression from single-layer linear classifiers to nonlinear multilayer neural networks, focusing on learning algorithms, gradient computation, optimization, hyperparameter sensitivity, multiclass classification, and ensemble learning.

The core neural network architectures and training algorithms are implemented manually, without relying on deep learning frameworks such as TensorFlow or PyTorch.

## Objectives

- Implement fundamental neural network architectures from scratch.
- Understand the mathematical principles of forward and backward propagation.
- Investigate the limitations of linear classifiers on nonlinear datasets.
- Analyze the impact of weight initialization, learning rate, and network capacity.
- Evaluate neural networks on binary and multiclass classification tasks.
- Explore ensemble learning techniques and their effects on model performance.

## Implementation and Methodology

### 1. Single-Layer Neural Networks

- Perceptron learning algorithm
- Sigmoid-based neuron
- Linear decision boundaries
- Binary classification
- Analysis of linear separability

### 2. Multilayer Perceptron (MLP)

- Manual forward propagation
- Backpropagation using analytical gradients
- Stochastic Gradient Descent (SGD)
- Nonlinear classification
- Numerical gradient verification using central differences

### 3. Hyperparameter Sensitivity Analysis

Systematic experiments are conducted to investigate the influence of:

- Weight initialization strategies
- Learning rate
- Number of hidden neurons
- Random initialization seeds
- Training convergence and loss behavior

### 4. Multiclass Classification

- Multiclass neural network architecture
- Feature standardization
- Confusion matrix evaluation
- Softmax activation
- Cross-entropy loss

### 5. Ensemble Learning

- Training multiple independently initialized neural networks
- Prediction aggregation through output averaging
- Boosting using weighted sampling
- Comparative performance evaluation

## Datasets

Three synthetic datasets are used to investigate the learning capabilities and limitations of different neural network architectures.

| Dataset | Classification Task | Samples |
|---|---|---:|
| Dataset 1 | Approximately linearly separable binary classification | 300 |
| Dataset 2 | Nonlinear concentric circles classification | 300 |
| Dataset 3 | Three-class classification | 300 |

The datasets are partitioned into training and testing subsets using an 80:20 stratified split.

## Experimental Results

| Model | Dataset | Test Accuracy |
|---|---|---:|
| Perceptron | Dataset 1 | 93.33% |
| Sigmoid Neuron | Dataset 1 | 93.33% |
| Perceptron | Dataset 2 | 58.33% |
| Sigmoid Neuron | Dataset 2 | 50.00% |
| Multilayer Perceptron | Dataset 2 | 100.00% |
| Multiclass MLP | Dataset 3 | 100.00% |
| Averaging Ensemble | Dataset 2 | 100.00% |
| Boosting Ensemble | Dataset 2 | 98.33% |

### Gradient Verification

The analytical gradients obtained through backpropagation are validated against numerical gradients computed using central differences.

The maximum absolute gradient discrepancy is approximately **7.17 × 10⁻¹²**, demonstrating numerical consistency between the analytical and numerical implementations.

## Key Findings

- Single-layer classifiers are inherently limited to linear decision boundaries.
- Multilayer architectures enable the learning of complex nonlinear patterns.
- Weight initialization plays an important role in symmetry breaking and effective learning.
- Learning rate and hidden-layer capacity significantly influence training convergence.
- Ensemble averaging can improve predictive performance across independently initialized models.
- Numerical gradient checking provides an effective mechanism for validating backpropagation implementations.

The reported results are specific to the synthetic datasets and experimental configurations considered in this project and should not be interpreted as generalization guarantees.

## Visualizations

The accompanying Jupyter Notebook includes experimental visualizations such as:

- Dataset distributions
- Classification decision boundaries
- Training loss curves
- Learning rate comparisons
- Weight initialization comparisons
- Hidden-layer capacity analysis
- Confusion matrices
- Ensemble performance comparisons

## Technologies

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| NumPy | Numerical computation and neural network operations |
| Matplotlib | Data visualization and experimental plots |
| Scikit-learn | Dataset generation, preprocessing, and evaluation |
| Jupyter Notebook | Interactive experimentation and documentation |

Scikit-learn is used for supporting data preparation and evaluation tasks rather than the core neural network implementation.

## Repository Structure

    Neural-Networks-from-Scratch/
    ├── Proj1-CI.ipynb
    ├── Project_Report_English.pdf
    ├── README.md
    └── .gitignore

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/Masouma-kanso/Neural-Networks-from-Scratch.git
cd Neural-Networks-from-Scratch
```

### Install Dependencies

```bash
pip install numpy matplotlib scikit-learn notebook
```

### Run the Notebook

```bash
jupyter notebook
```

Open `Proj1-CI.ipynb` and execute the notebook cells sequentially to explore the implementations and experimental results.

## Project Resources

- [Source Code and Experiments](./Proj1-CI.ipynb)
- [English Project Report](./Project_Report_English.pdf)

The project report provides further details on the mathematical formulations, implementation methodology, experimental configurations, visualizations, and comparative results.

## Academic Context

This project was developed collaboratively as part of the Computational Intelligence course at the Department of Computer Engineering, Amirkabir University of Technology (Tehran Polytechnic).

It emphasizes mathematical understanding, algorithmic implementation, experimental analysis, and reproducibility in neural network research.

## Acknowledgments

Department of Computer Engineering  
Amirkabir University of Technology (Tehran Polytechnic)

---

**Research Areas:** Artificial Intelligence · Machine Learning · Computational Intelligence · Artificial Neural Networks · Optimization · Ensemble Learning
