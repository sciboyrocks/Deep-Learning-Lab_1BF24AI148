# Deep Learning Lab — Continuous Evaluation Programs

**Name:** Samrudh Raikote · **USN:** 1BF24AI148

This repository holds all the self-learning / continuous evaluation lab programs for the Deep Learning Lab.

| # | Program | Folder |
|---|---|---|
| 1 | Batch / stochastic / mini-batch gradient descent · Momentum & adaptive optimizers with LR schedules · Overfitting, dropout, L2, data augmentation, early stopping · Plain vs. residual MLPs (Fashion-MNIST) | [`Program_01_GD_Optimizers_Regularization_ResMLP`](Program_01_GD_Optimizers_Regularization_ResMLP) |
| 2 | Hugging Face Hub, dataset loading & model cards · Convolution and max-pooling in NumPy · Kernel size / stride / padding · Basic CNN for CIFAR-10 | [`Program_02_HF_Hub_Conv_Pool_CNN`](Program_02_HF_Hub_Conv_Pool_CNN) |
| 3 | Residual vs plain CNNs, augmentation, batch norm, transfer learning, feature maps, Grad-CAM | [`Program_03_ResidualCNN_TransferLearning_GradCAM`](Program_03_ResidualCNN_TransferLearning_GradCAM) |
| 4 | Multi-kernel 1D CNN on AG News, character-word fusion extension, ablation | [`Program_04_TextCNN_AGNews`](Program_04_TextCNN_AGNews) |
| 5 | RNN and BPTT in NumPy, gradient check, spoken digits from MFCCs | [`Program_05_RNN_BPTT_NumPy`](Program_05_RNN_BPTT_NumPy) |
| 6 | SimpleRNN / LSTM / GRU, gradient clipping, stacked and bidirectional sentiment classifier | [`Program_06_Recurrent_Memory_Sentiment`](Program_06_Recurrent_Memory_Sentiment) |

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install jupyter        # optional, to open the notebooks interactively
```

Run a program notebook end to end:

```bash
jupyter nbconvert --to notebook --execute --inplace Program_02_HF_Hub_Conv_Pool_CNN/Program2_HF_Conv_Pool_CNN.ipynb
```

Datasets are downloaded from the Hugging Face Hub on first run and cached in `~/.cache/huggingface`.
