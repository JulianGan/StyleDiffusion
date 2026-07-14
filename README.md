# Conda Environment Setup

first:

```bash
conda create --name stylediffusion python=3.13 pip -y
conda activate stylediffusion

python -m pip install torch torchvision diffusers transformers accelerate datasets pillow numpy tqdm ipykernel

python -m ipykernel install --user --name stylediffusion
```

## notes
Algorithm 1 is done by test 5.

Algorithm 2 is done by test 9, test 10 is useless

