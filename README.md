# 🖼️ Visual Question Answering (VQA) App
![Image](https://github.com/user-attachments/assets/c0b08701-bfa2-42f5-b738-2bb4709f5d0c)

This project is a **Visual Question Answering** application built with **Streamlit** and **Hugging Face Transformers**.  
You can **upload an image** and **ask a question** about it — the model will analyze the image and answer based on its visual content.

It uses the **[`dandelin/vilt-b32-finetuned-vqa`](https://huggingface.co/dandelin/vilt-b32-finetuned-vqa)** model, which is fine-tuned on the VQAv2 dataset.

---

## ✨ Features
- **📷 Image Upload** — Upload any `.jpg`, `.jpeg`, or `.png` file.
- **❓ Question Input** — Type any natural language question about the uploaded image.
- **🤖 AI-Powered Answering** — Uses **ViLT** (Vision-and-Language Transformer) to process both image & text.
- **🖥 Streamlit Interface** — Simple, interactive UI to test VQA.

---

## 🛠 Tech Stack
- **[Streamlit](https://streamlit.io/)** – Frontend UI
- **[Transformers](https://huggingface.co/transformers/)** – Model & processor loading
- **[Pillow (PIL)](https://pillow.readthedocs.io/)** – Image processing
- **Python** – Backend logic

---

## 📦 Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/bevivek12/chat_with_image.git
cd vqa-app
