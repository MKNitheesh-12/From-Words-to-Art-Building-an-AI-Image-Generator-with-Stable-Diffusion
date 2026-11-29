# 🎨 Text-to-Image Generator with Stable Diffusion

Generate images from plain-text prompts using **Stable Diffusion v1.5**, Hugging Face **Diffusers** and **PyTorch**, running on a free GPU in **Google Colab**.

> *"A beautiful sunset over a mountain lake, digital art, highly detailed, 4k"*

![Generated Image](output/generated_image.png)

---

## 📌 Overview

This project shows how a pre-trained diffusion model can turn a text description into an image. The notebook loads Stable Diffusion v1.5, generates an image from a prompt, saves and displays it, and packages the code and output into a ZIP file.

## ✨ Features

- Text-to-image generation with Stable Diffusion v1.5
- GPU acceleration with FP16 (half precision) for faster inference
- Adjustable generation settings (inference steps, guidance scale)
- Saves the generated image as a PNG
- Exports a standalone Python script and a ZIP for submission

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Programming language |
| PyTorch | Deep learning framework |
| Hugging Face Diffusers | Stable Diffusion pipeline |
| Transformers / Accelerate | Model support and optimization |
| Pillow, Matplotlib | Image handling and display |
| Google Colab | Free GPU environment |

## 📂 Project Structure

```
.
├── Gen_AI_Image_Generation.ipynb   # Main Colab notebook
├── image_generation_code.py        # Standalone generation script
├── output/
│   └── generated_image.png         # Sample generated image
└── README.md
```

## 🚀 Getting Started

### Option 1: Run in Google Colab (recommended)

1. Open `Gen_AI_Image_Generation.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Go to **Runtime → Change runtime type → GPU**.
3. Click **Runtime → Run all**.
4. The first run takes 2–3 minutes while the model downloads.

### Option 2: Run locally

**Requirements:** Python 3.8+ and an NVIDIA GPU with CUDA.

```bash
# Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# Install dependencies
pip install torch diffusers transformers accelerate pillow matplotlib

# Run the script
python image_generation_code.py
```

## 💻 Usage

```python
import torch
from diffusers import StableDiffusionPipeline

# Load the model
pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16
)
pipe = pipe.to("cuda")

# Generate an image
prompt = "A beautiful sunset over a mountain lake, digital art, highly detailed, 4k"
image = pipe(prompt, num_inference_steps=50, guidance_scale=7.5).images[0]

# Save it
image.save("generated_image.png")
```

## ⚙️ Key Parameters

| Parameter | Value | What it does |
|-----------|-------|--------------|
| `num_inference_steps` | 50 | More steps usually give more detail but take longer |
| `guidance_scale` | 7.5 | Higher values follow the prompt more closely; lower values give more creative freedom |
| `torch_dtype` | `float16` | Uses less GPU memory and runs faster |

## 🧠 How It Works

Stable Diffusion is a **latent diffusion model**. It starts from random noise and removes the noise step by step. A text encoder guides each step so the final image matches your prompt.

## 🖼️ Prompt Tips

- Be specific: describe the subject, setting, lighting and mood
- Add style keywords such as `digital art`, `oil painting`, `cinematic`
- Add quality words such as `highly detailed`, `4k`, `sharp focus`
- Experiment, because small wording changes can give very different results

## 🔮 Future Improvements

- [ ] Try different art styles and prompts
- [ ] Add image-to-image generation
- [ ] Build a simple web interface (Gradio or Streamlit)
- [ ] Generate multiple images per prompt
- [ ] Add negative prompts and seed control

## ⚠️ Responsible Use

This project disables the built-in safety checker for faster loading. If you share or deploy this publicly, re-enable the safety checker and follow the model's license and usage guidelines.

## 📄 License

Stable Diffusion v1.5 is released under the [CreativeML Open RAIL-M License](https://huggingface.co/spaces/CompVis/stable-diffusion-license). Please review it before using the model or its outputs.

## 🙏 Acknowledgements

- [Stability AI](https://stability.ai/), [Runway](https://runwayml.com/) and [CompVis](https://github.com/CompVis) for Stable Diffusion
- [Hugging Face](https://huggingface.co/) for the Diffusers library
- [Google Colab](https://colab.research.google.com/) for free GPU access

## 📬 Connect

If you liked this project, feel free to ⭐ the repo and connect with me on [LinkedIn](https://www.linkedin.com/in/your-profile).
