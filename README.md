Intrusion Detection Cross-Dataset Benchmark
NSL-KDD, Bot-IoT, TON-IoT | CTM Feature Selection | LSTM Classification
Overview

This repository contains the complete implementation and experimental workflow for a cross-dataset intrusion detection benchmark using three widely referenced cybersecurity datasets: NSL-KDD, Bot-IoT, and TON-IoT. The project evaluates the performance and transferability of deep learning models trained under a unified preprocessing, feature engineering, and sequence modelling pipeline.

The codebase supports:

Clean dataset acquisition and storage structure

Automated preprocessing, encoding, and scaling

CTM-based feature selection for explainability and dimensionality reduction

LSTM model training for sequence-based intrusion detection

In-dataset evaluation and cross-dataset evaluation

Generation of summary tables and plots for publication-ready analysis

This repository is designed for researchers exploring dataset generalization, intrusion detection benchmarking, or domain-shift analysis in cybersecurity.

Project Structure
project_root/
│
├── data/
│   ├── nsl_kdd/
│   ├── bot_iot/
│   └── ton_iot/
│
├── notebooks/
│   └── 01_nsl_kdd_ctm_lstm.ipynb
│
├── src/
│   ├── preprocessing/
│   ├── feature_selection/
│   ├── models/
│   ├── evaluation/
│   └── utils/
│
├── results/
│   ├── metrics/
│   ├── plots/
│   └── cross_dataset_summary.csv
│
└── README.md

Datasets

This project uses three datasets representing different intrusion detection environments and modalities.

NSL-KDD

A reformulated version of the original KDD’99 dataset. It contains TCP/IP connection-based features suitable for traditional network intrusion analysis.

Bot-IoT

A large-scale IoT-focused dataset with significant differences in traffic structure, designed for evaluating IoT botnet detection algorithms.

TON-IoT

A multi-modal dataset containing telemetry, network flows, and system logs from real IoT deployments. It introduces realistic domain complexity and sparsity.

The repository expects raw CSVs in the corresponding data/<dataset_name>/ directories.

Methodology
1. Data Loading and Audit

The workflow conducts schema validation, class distribution inspection, missing data analysis, and feature type classification upon loading each dataset.

2. Preprocessing

All datasets undergo:

One-hot encoding for categorical variables

Standard scaling of numerical features

Data alignment for sequence modelling

Stratified train/validation/test splits

3. CTM Feature Selection

A CTM (Correlation Tree Model) is used to identify the most informative features.
Selected feature lists are saved to disk for reproducibility and downstream interpretability.

4. Sequence Construction

Time windows of 20–50 timesteps are used to transform structured records into sequences for LSTM processing.
Both full-feature and CTM-selected feature subsets are supported.

5. LSTM Model Training

Each dataset uses the same baseline architecture:

One to two LSTM layers

Dropout regularization

Dense output layer for binary or multi-class classification
Model checkpoints and logs are stored in models/ and results/metrics/.

6. Evaluation

The pipeline computes:

Accuracy

Precision

Recall

F1-score

ROC-AUC (when applicable)

Confusion matrices

Cross-dataset generalization metrics

A consolidated summary table is generated and stored in results/cross_dataset_summary.csv.

Key Findings

The experiments demonstrate the following:

Each model performs strongly on its native dataset, with particularly high accuracy on Bot-IoT.

Models trained on NSL-KDD and Bot-IoT fail to generalize to the other datasets, indicating strong domain divergence.

The TON-IoT model exhibits unexpected cross-dataset transferability, achieving high performance on both NSL-KDD and Bot-IoT.

The results highlight the need for domain adaptation, unified feature engineering, or multi-source training to build robust intrusion detection systems capable of handling heterogeneous environments.

For complete numerical results, refer to the summary CSV file.

Reproducibility

All preprocessing steps, feature selection outputs, and model checkpoints are stored in structured directories to ensure full reproducibility.
The project can be run end-to-end using the primary notebook or standalone scripts in the src/ directory.

Requirements

Python 3.8+

pandas

numpy

scikit-learn

TensorFlow or PyTorch

matplotlib

Exact package versions are listed in the environment file if provided.

Usage

Place datasets in the corresponding data/ folders.

Run the preprocessing and feature selection scripts.

Train the LSTM models using the notebook or CLI scripts.

Generate evaluation metrics and plots.

Review the consolidated cross-dataset summary.

Contact

For questions or collaboration inquiries, reach out to the repository maintainer or open an issue in the repository.
