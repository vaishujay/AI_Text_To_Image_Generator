# 🎨 Text-to-Image Generator using Stable Diffusion 2.1

This is a simple and interactive web application built with **Gradio** that lets you generate stunning images from natural language prompts using **Stable Diffusion 2.1**.

## 🔧 Features

- Generate photorealistic or stylized images from any text prompt.
- Choose from several example prompts.
- View and download generated images instantly.
- Interactive Gradio UI with soft theme and smooth layout.
- Easily deployable on Hugging Face Spaces.

## 🚀 Demo

Try the app here 👉 [Hugging Face Space Link](https://huggingface.co/spaces/your-username/your-app-name)

![Demo Screenshot](demo_screenshot.png)

## 🧠 Model Used

- **Stable Diffusion 2.1** from Hugging Face Diffusers
- Supports `fp16` precision for faster inference on GPUs
- Model stored locally in `./my_text_to_image_saved_sd_model`

## 📦 Requirements

```bash
pip install gradio diffusers transformers accelerate torch
```

## 🏃‍♂️ Run Locally

```bash
python app.py
```

## 💾 Save Model Locally (if needed)

```python
from diffusers import StableDiffusionPipeline
pipe = StableDiffusionPipeline.from_pretrained(
    "stabilityai/stable-diffusion-2-1",
    torch_dtype=torch.float16,
    use_safetensors=True,
    revision="fp16"
)
pipe.save_pretrained("./my_text_to_image_saved_sd_model")
```

## 🔐 Security Notice

Do **not** include or expose your Hugging Face token or API secret key in `app.py` when uploading to public repositories or Hugging Face Spaces. This app runs locally without needing a private token, since the model is saved.

## 📁 Project Structure

```
├── app.py               # Main Gradio app
├── README.md            # Project overview
├── my_text_to_image_saved_sd_model/  # Saved local model (not uploaded)
└── demo_screenshot.png  # (Optional) Screenshot for Hugging Face Space
```

## 📤 Deploy to Hugging Face Spaces

1. Go to [Hugging Face Spaces](https://huggingface.co/spaces)
2. Create a new Space → Select `Gradio` as the SDK.
3. Upload your `app.py`, `README.md`, and other necessary files.
4. Make sure your repo looks like:
```
- app.py
- README.md
- requirements.txt (optional if dependencies are in code)
```
5. Click on **"Build"** – your app will be live in a few seconds!

## 👩‍💻 Author

**Vaishnavi Raut**  
[GitHub Portfolio](https://github.com/vaishujay/My_Portfolio_web.io)  
[LinkedIn](https://www.linkedin.com/in/vaishnavi-raut-556601278/)

---

🖼️ *Generate anything your imagination can describe!*
