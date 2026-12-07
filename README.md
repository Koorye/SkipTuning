<h1 align="center">Skip Tuning: Pre-trained Vision-Language Models are Effective and Efficient Adapters Themselves</h1>
<p align="center"><strong>CVPR 2025</strong> · Parameter-free adaptation for VLMs</p>

<p align="center">
  <a href="https://koorye.github.io/SkipTuning/">Project page</a> ·
  <a href="https://arxiv.org/abs/2412.11509">arXiv</a> ·
  <a href="https://arxiv.org/pdf/2412.11509">PDF</a> ·
  <a href="https://github.com/Koorye/SkipTuning">Code</a>
</p>

<p align="center"><strong>First author &amp; lead developer:</strong> <a href="https://koorye.github.io/home/">Shihan Wu</a> · <a href="mailto:shihan.wu.koorye@outlook.com">shihan.wu.koorye@outlook.com</a></p>

**TL;DR:** Skip Tuning reaches **85.04 / 77.53 / 81.11** (Base / New / H) at **239 s / 404 M**, without adding context vectors or adapter modules.

## News

- **Feb 27, 2025** — Skip Tuning is accepted to **CVPR 2025**.
- **Nov 15, 2024** — Training and evaluation code released.

## Overview

Prompt tuning saves parameters but not much compute: freezing the VLM still runs the full network and every class token through the image-text matching loss. **Skip Tuning** instead reduces both dimensions of the feature-gradient propagation flow (FGPF):

- **Layer-wise Skipping (LSkip)** removes shallow layers from training.
- **Classwise Skipping (CSkip)** removes most class tokens from each image's loss.

It keeps the full-fine-tuning objective and adds no context vectors or adapters.

<p align="center">
  <img src="examples/framework.png" alt="Overview of Skip Tuning" width="92%" />
</p>

### How it works

1. **LSkip.** Use Feature Sensitivity (FS) to identify shallow layers, cache the first `ω = 6`, and train only the remaining `N − ω` layers.
2. **CSkip.** Use Gradient Dependence (GD) to rank class tokens, keep the top `rM = 0.5M`, and sample the rest with an exponential decay `λ = 0.3`.
3. **Full FT.** Backprop only through the remaining layers and sampled classes. No new parameters; inference is standard CLIP.

## Results

Skip Tuning consistently improves both accuracy and cost over prompt tuning and adapter-based methods.

### Overall

<p align="center">
  <img src="examples/performances.png" alt="Skip Tuning time, memory and accuracy" width="62%" />
</p>

- **×15** time and **×6.4** memory efficiency over the state-of-the-art PT method, with **+1.04 ACC**.
- Against LoRA: **×3.8** time and **×3.9** memory efficiency with **+3.59 H**.

### Base-to-new

<p align="center">
  <img src="examples/base_to_new.png" alt="Base-to-new generalization results" width="92%" />
</p>

Skip Tuning reaches **81.11 H**, +1.14 over PromptSRC, while running **×7.2** faster and using **×5.1** less memory.

### Cross-dataset and domain generalization

<p align="center">
  <img src="examples/cross_dataset.png" alt="Cross-dataset generalization results" width="92%" />
</p>

On ImageNet → 10 datasets, it is **×44** faster and **×21.5** more memory efficient than PromptSRC, with **+1.5** source and **+1.19** target accuracy.

<p align="center">
  <img src="examples/domain_generalization.png" alt="Domain generalization results" width="92%" />
</p>

On the four ImageNet variants, it gains **+0.55** target accuracy while keeping the same **×44 / ×21.5** cost advantage.

### Few-shot

<p align="center">
  <img src="examples/few_shot.png" alt="Few-shot learning results" width="92%" />
</p>

The advantage holds at 1, 2, 4, 8 and 16 shots, with no separate hyperparameter tuning per shot.

## Quick start

```bash
git clone https://github.com/Koorye/SkipTuning.git
cd SkipTuning

conda create -y -n skip python=3.8
conda activate skip

pip install torch==1.9.0+cu111 torchvision==0.10.0+cu111 torchaudio==0.9.0 \
  -f https://download.pytorch.org/whl/torch_stable.html

git clone https://github.com/KaiyangZhou/Dassl.pytorch.git
cd Dassl.pytorch
pip install -r requirements.txt
python setup.py develop
cd ..

pip install -r requirements.txt
pip install setuptools==59.5.0
```

Prepare the datasets with [DATASETS.md](datasets/DATASETS.md), set the paths in `configs.py`, and add tasks to `config.py`. Then run:

```bash
python parallel_runner.py
```

The runner supports CoOp, CoCoOp, ProGrad, KgCoOp, MaPLe, PromptSRC, TCP, DePT, CoPrompt, CLIP-adapter and Skip Tuning.

## Citation

```bibtex
@inproceedings{wu2025skiptuning,
  title     = {Skip Tuning: Pre-trained Vision-Language Models are Effective and Efficient Adapters Themselves},
  author    = {Wu, Shihan and Zhang, Ji and Zeng, Pengpeng
               and Gao, Lianli and Song, Jingkuan and Shen, Heng Tao},
  booktitle = {IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  year      = {2025}
}
```

Project by [Shihan Wu](https://koorye.github.io/home/), the first author of this work. He led the motivation, method, experiments, and all figures.

## Acknowledgements

Our code is based on [Dassl.pytorch](https://github.com/KaiyangZhou/Dassl.pytorch) and [DePT](https://github.com/Koorye/DePT). We thank the authors for releasing their code.
