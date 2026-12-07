# Lab Program 6: SimpleRNN vs LSTM vs GRU, Gradient Clipping, Recurrent Sentiment Classifier

**Problem statement:** Compare SimpleRNN, LSTM, and GRU on a synthetic memory task. Investigate vanishing/exploding gradients and gradient clipping. Extend a sentiment classifier to stacked or bidirectional recurrent layers, with masking for padded sequences. Compare performance, parameter count, and training time.

**Notebook:** [`Program6_RNN_LSTM_GRU.ipynb`](Program6_RNN_LSTM_GRU.ipynb) (code only; outputs not saved yet, run it to produce them)

## Results from an earlier run

IMDB sentiment (6,000 training reviews):

| Model | Test acc | Recurrent params | Train time |
|---|---|---|---|
| SimpleRNN | 64.33 % | 10,624 | 19 s |
| LSTM | 79.50 % | 42,496 | 58 s |
| GRU | 82.43 % | 31,872 | 40 s |
| Stacked LSTM | 81.17 % | 75,776 | 125 s |
| Bidirectional LSTM | 82.10 % | 84,992 | 124 s |
| Stacked BiLSTM | 81.43 % | 184,320 | 244 s |
| Bidirectional GRU | 82.80 % | 63,744 | 77 s |
| LSTM without masking | 52.53 % | 42,496 | 23 s |

Gradient clipping: without it the exploding ReLU RNN ended at 25.4 % (chance); with clip norm 1.0 it reached 100 %.

The memory-task comparison still needs a multi-seed run before drawing conclusions (the notebook is set up for 3 seeds).
