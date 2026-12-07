# Lab Program 3: Residual CNNs, Augmentation, Batch Normalization, Transfer Learning and Grad-CAM

**Problem statement:** Implement residual connections and compare plain and residual CNNs. Apply data augmentation and batch normalization. Using a pretrained lightweight CNN, compare frozen feature extraction with partial fine-tuning on a CIFAR-10 subset. Visualize feature maps and Grad-CAM explanations.

**Notebook:** [`Program3_ResCNN_Transfer_GradCAM.ipynb`](Program3_ResCNN_Transfer_GradCAM.ipynb) (executed, with outputs and plots)

## Results

* **Plain vs residual:** with identical parameter counts, ResNet-14 beats Plain-14 (74.8 % vs 71.4 %). At 38 layers the plain network collapses to 45.9 % (and only 44.6 % on training data, so this is an optimisation problem, not overfitting) while ResNet-38 reaches 73.0 %.
* **Batch normalization** matters most in this ablation: removing it drops ResNet-14 from 74.8 % to 62.0 %.
* **Data augmentation:** without it, training accuracy jumps to 97.3 % but test accuracy falls to 73.0 %. Augmentation removes most of that overfitting.
* **Transfer learning:** frozen MobileNetV3-Small features reach 83.8 % in 26 s, better than every network trained from scratch. Partial fine-tuning of the last 4 blocks raises this to 87.4 %. It ran 6 further epochs after the frozen stage, so part of the gain may come from the extra training.

## Run

```bash
pip install -r ../requirements.txt
jupyter nbconvert --to notebook --execute --inplace Program3_ResCNN_Transfer_GradCAM.ipynb
```
