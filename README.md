# 🦙 Simple RAG with Local Llama — Setup Guide

This guide explains how to run the **Simple RAG application** locally using your own **Llama model**.  
The repository includes a notebook named **`local_ollama_rag.ipynb`**, which allows you to upload a PDF and query it using Retrieval-Augmented Generation.

---

## 📁 1. Clone the Repository

```bash
git clone https://github.com/SafaSaifudeen/RAG_llama.git
cd RAG_llama
```

---

## 🧱 2. Create a Virtual Environment

```bash
python -m venv rag-env
source rag-env/bin/activate    # Windows: rag-env\Scripts\activate
```

---

## 📦 3. Install Dependencies

Install requirements:

```bash
pip install -r requirements.txt
```

If using `llama-cpp-python` (recommended):

```bash
pip install llama-cpp-python
```

---

## 🦙 4. Install and Run Ollama Locally

### Step 1 — Install Ollama  
Download and install Ollama from:

```
https://ollama.com/download
```

### Step 2 — Pull a Llama Model

Example:

```bash
ollama pull llama3.2
```

You may choose any model listed at:

```
https://ollama.com/library
```

---

## ✏️ 5. Update the `local_model` Variable in the Notebook

Open the notebook:

```
local_ollama_rag.ipynb
```

Find this line:

```python
local_model = "llama3.2"
```

➡️ Replace `"llama3.2"` with **your installed Ollama model**, e.g.:

```python
local_model = "llama3.1"
local_model = "mistral"
local_model = "llama3.2:instruct"
```

Make sure the model name matches what you installed via `ollama pull`.

You can list installed models:

```bash
ollama list
```

---

## ▶️ 6. Run the Notebook

Start Jupyter:

```bash
jupyter notebook
```

Open:

```
local_ollama_rag.ipynb
```

Upload a PDF → run the cells → and ask questions based on the document context.

---

## 🧪 7. Example Prompts

- “Summarize the uploaded PDF.”
- “What are the key findings in section 2?”
- “Extract all definitions in the document.”
- “Explain the main topic in simpler terms.”

---

## 📝 8. Troubleshooting

| Issue | Fix |
|------|------|
| Model not found | Run `ollama pull <model>` again |
| Notebook cannot connect to Ollama | Ensure `ollama serve` is running |
| Slow inference | Use smaller models like `llama3.2:instruct` |

---

## 📘 9. Notes

- This project uses **Retrieval-Augmented Generation (RAG)**: your document is embedded, indexed, and queried.
- Llama runs fully **offline** using Ollama.
- You may modify embedding models and chunk sizes as needed.

---

## ✔️ All Set!

You can now run your local RAG system with a Llama model locally.  
For improvements or contributions, feel free to submit a PR!

