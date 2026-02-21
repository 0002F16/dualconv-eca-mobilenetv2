# Hybrid MobileNetV2 for Complex Image Classification

Data preprocessing, model components, and training pipeline for hybridizing MobileNetV2 with efficient convolution and lightweight attention.

## Structure

```
├── configs/           # Experiment configs (cifar10, cifar100, tiny_imagenet)
├── data/              # Preprocessing and dataset loaders
├── models/            # Backbone, efficient conv, attention, hybrid model
├── training/          # Train, evaluate, checkpoint utilities
├── experiments/       # Run scripts
├── outputs/           # Checkpoints, logs, figures
├── notebooks/         # Exploratory analysis
└── docs/              # Methodology notes
```

## Quick Start

```bash
pip install -r requirements.txt
python example_usage.py
```

## Training

```bash
# CIFAR-10 (default config)
python experiments/train_cifar10.py

# CIFAR-100
python experiments/train_cifar10.py --config configs/cifar100.yaml

# Run all configs
python experiments/run_all.py
```

## Datasets

- **CIFAR-10 / CIFAR-100**: Auto-downloaded to `./data`
- **Tiny-ImageNet**: Set `dataset_root` in `configs/tiny_imagenet.yaml`
