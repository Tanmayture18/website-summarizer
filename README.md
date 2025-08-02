# 🧠 Website Summarizer using Perplexity AI

This project lets you extract article content from any URL and summarize it using the [Perplexity AI API](https://docs.perplexity.ai/). It uses `requests`, `BeautifulSoup`, and Perplexity's `sonar` model to generate clear summaries inside a Jupyter Notebook.

---

## 🚀 Features

- ✅ Extracts article content from any webpage
- 🤖 Summarizes it using Perplexity AI's Sonar models
- 🔐 API key is loaded securely from a `.env` file
- 🧾 Formatted summary output in clean Markdown

---

## 📁 Project Structure

```
website-summarizer/
├── summarize_webpage_perplexity.ipynb   # Main Jupyter notebook
├── requirements.txt                     # Python dependencies
├── .env.example                         # (Not committed) API key file
├── README.md                            # This file
```

---

## ⚙️ Installation

1. Clone the repo or download the files:
   ```bash
   git clone https://github.com/your-username/website-summarizer.git
   cd website-summarizer
   ```

2. (Optional) Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

---

## 🔐 Set Up Your `.env` File

Create a `.env` file in the root folder with your Perplexity API key:

```
PERPLEXITY_API_KEY=your_actual_key_here
```

You can get your key from [Perplexity Dev Portal](https://www.perplexity.ai/dev).

---

## 🧪 How to Use

1. Open the notebook `summarize_webpage_perplexity.ipynb`.
2. Run cells step by step.
3. In the final cell, call:
   ```python
   summarize_url("https://en.wikipedia.org/wiki/Artificial_intelligence")
   ```
4. View the generated summary in a clean format.

---

