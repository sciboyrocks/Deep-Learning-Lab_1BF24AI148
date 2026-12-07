# Lab Program 5: RNN and BPTT in NumPy for Spoken Digits

**Problem statement:** Implement a basic RNN and backpropagation through time using NumPy. Verify gradients numerically, visualize hidden-state evolution, and classify spoken digits using prepared MFCC sequences.

**Notebook:** [`Program5_RNN_BPTT_MFCC.ipynb`](Program5_RNN_BPTT_MFCC.ipynb) (executed, with outputs and plots)

## Results

* **Gradient check:** every parameter of the NumPy BPTT matches the numerical gradient with relative error about 1e-10.
* **Spoken digits:** the vanilla RNN (96 hidden units, 12,778 parameters) reaches **87.33 % test accuracy** (best validation 91.33 %) in a few seconds. Training accuracy is 99.4 %, so it overfits somewhat.
* **Hidden states:** heat maps and PCA trajectories show the states of different digits separating as the utterance is read.
* The MFCCs are computed inside the notebook with NumPy/SciPy from the Free Spoken Digit Dataset (`mteb/free-spoken-digit-dataset`).

## Run

```bash
pip install -r ../requirements.txt
jupyter nbconvert --to notebook --execute --inplace Program5_RNN_BPTT_MFCC.ipynb
```
