````md
# 🎥 YouTube RAG Chatbot with Streamlit

An AI-powered chatbot that allows users to interact with YouTube videos using Retrieval-Augmented Generation (RAG), OpenAI, LangChain, and FAISS.

---

## 🚀 Features

- Extract transcripts from YouTube videos
- Create embeddings using OpenAI Embeddings
- Store data in a FAISS vector database
- Retrieve relevant context for user questions
- Stream AI-generated responses
- Interactive Streamlit interface
- Support for multiple OpenAI models

---

## 🛠️ Technologies

- Python
- Streamlit
- OpenAI API
- LangChain
- FAISS
- YouTubeLoader

---

## 📂 Project Workflow

1. Enter a YouTube video URL
2. Extract transcript text
3. Split text into chunks
4. Generate embeddings
5. Store embeddings in FAISS
6. Ask questions about the video
7. Retrieve relevant context
8. Generate AI answers

---

## 📦 Installation

Install the required dependencies:

```bash
pip install streamlit openai langchain faiss-cpu
````

---

## 🔑 Setup API Key

Create a `.streamlit/secrets.toml` file and add:

```toml
OPENAI_API_KEY="your_api_key"
```

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 💬 Example Questions

* "What is the main topic of the video?"
* "Summarize the video."
* "What did the speaker say about AI?"
* "Explain the key concepts discussed."

---

## 📸 Interface

The application provides:

* Sidebar controls
* Video URL input
* Vector database creation
* Chat interface
* Relevant context display

---

## 📄 License

This project is open-source and available for educational purposes.

```
```
