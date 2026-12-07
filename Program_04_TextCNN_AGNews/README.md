# Lab Program 4: Multi-kernel 1D CNN for AG News

**Problem statement:** Build a multi-kernel 1D CNN for AG News text classification and compare it with a mean-pooled embedding baseline. Implement one student-designed extension (here: gated character-word fusion for robustness to spelling errors) and evaluate its contribution through an ablation.

**Notebook:** [`Program4_TextCNN_AGNews.ipynb`](Program4_TextCNN_AGNews.ipynb) (executed, with outputs and plots)

## Results

| Variant (mean of 3 seeds) | Clean test | 30 % typos | 40 % typos |
|---|---|---|---|
| Mean-pooled embedding baseline | **88.45** | 83.44 | 77.88 |
| Multi-kernel CNN (3,4,5) | 87.08 | 82.54 | 79.25 |
| Word+Char fusion (concat) | 87.45 | 84.11 | 81.22 |
| Word+Char fusion (gated) | 86.98 | 81.36 | 77.38 |
| Word CNN + typo training | 87.73 | 84.52 | 82.74 |
| Gated fusion + typo training | 87.62 | **85.21** | **83.73** |

* **The multi-kernel CNN did not beat the baseline on clean text** (87.08 vs 88.45). AG News is mostly decided by which topic words appear, which averaging embeddings already captures; with 20,000 training articles the CNN has no advantage. It is somewhat more robust at 40 % typos.
* **Ablation of the extension:** typo training is the largest single gain (+2.0 points at 30 % typos on the word CNN). Plain concatenation of character features also helps (+1.6). The **gate on its own hurts** (81.36), but gate plus fusion plus typo training is the most robust variant (85.21).
* The character CNN alone has only 51 k parameters and degrades the least from clean to noisy text.

## Run

```bash
pip install -r ../requirements.txt
jupyter nbconvert --to notebook --execute --inplace Program4_TextCNN_AGNews.ipynb
```
