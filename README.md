# Conda Environment Setup

first:

```bash
conda create --name stylediffusion python=3.13 pip -y
conda activate stylediffusion

python -m pip install diffusers transformers accelerate datasets pillow numpy tqdm ipykernel

python -m ipykernel install --user --name stylediffusion
```

and then:

install torch

## notes
Algorithm 1 is done by test 5.