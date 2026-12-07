## Prototype Development for Image Generation Using the Stable Diffusion Model and Gradio Framework

### AIM:
To design and deploy a prototype application for image generation utilizing the Stable Diffusion model, integrated with the Gradio UI framework for interactive user engagement and evaluation.

### PROBLEM STATEMENT:
Text-to-image models normally need code, model setup and library knowledge, which puts them out of reach for most people. Users need a simple page where they describe a picture in words and get an image back.
### DESIGN STEPS:

Set up and load the model. Run the setup cell to install matching versions of diffusers, transformers and the other libraries, then restart the kernel. Run the app cell, which loads the Stable Diffusion v1.5 pipeline, switches it to the faster DPM scheduler, and builds the Gradio interface with a prompt box and an image output.

Launch the app. The app starts on port 7860 and is opened through the notebook's proxy URL. Gradio gives you a web page without any front-end code.

Generate an image. Type a prompt or click an example, then press Submit. The model starts from random noise and removes it step by step, guided by your text, until it forms an image that matches the prompt. The finished image appears in the output box.

### PROGRAM:
```python
import sys
import subprocess

packages = [
    "diffusers==0.32.2",
    "transformers==4.49.0",
    "accelerate==1.2.1",
    "huggingface-hub==0.27.1",
    "safetensors"
]

subprocess.check_call([
    sys.executable, "-m", "pip", "install",
    "--upgrade"
] + packages)

print("All compatible packages installed successfully!")

import torch
import transformers
import diffusers
import gradio as gr

from diffusers import (
    StableDiffusionPipeline,
    DPMSolverMultistepScheduler
)

print("All libraries imported successfully!")
print("Python-compatible Transformers:", transformers.__version__)
print("Diffusers:", diffusers.__version__)
print("PyTorch:", torch.__version__)
print("Gradio:", gr.__version__)
print("CUDA Available:", torch.cuda.is_available())


import torch
import transformers
import diffusers
import gradio as gr

from diffusers import (
    StableDiffusionPipeline,
    DPMSolverMultistepScheduler
)

print("All libraries imported successfully!")
print("Python-compatible Transformers:", transformers.__version__)
print("Diffusers:", diffusers.__version__)
print("PyTorch:", torch.__version__)
print("Gradio:", gr.__version__)
print("CUDA Available:", torch.cuda.is_available())


import torch
import transformers
import diffusers
import gradio as gr

from diffusers import (
    StableDiffusionPipeline,
    DPMSolverMultistepScheduler
)

print("All libraries imported successfully!")
print("Python-compatible Transformers:", transformers.__version__)
print("Diffusers:", diffusers.__version__)
print("PyTorch:", torch.__version__)
print("Gradio:", gr.__version__)
print("CUDA Available:", torch.cuda.is_available())


```
### OUTPUT:
<img width="1817" height="866" alt="image" src="https://github.com/user-attachments/assets/a09c7ff4-4a2d-4e3b-824a-4df91d10953d" />

### RESULT:
The app turns a text prompt like "A futuristic city at sunset" into a 512×512 image that matches the description, shown in the output box.
On a CPU-only notebook it takes a few minutes per image, so compare this with what you actually get before you submit.
