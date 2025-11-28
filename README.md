📈 Research Assistant RAG 

A Streamlit-powered Research Assistant using RAG, FAISS, HuggingFace Embeddings & Groq LLM

RockyBot is an intelligent News Research Assistant that extracts information from online articles using RAG (Retrieval-Augmented Generation).
It allows users to input news/article URLs, processes the content, creates embeddings, stores them in FAISS, and answers user questions with source-grounded responses.

🚀 Features

✔ Load online articles using UnstructuredURLLoader
✔ Chunk text intelligently with RecursiveCharacterTextSplitter
✔ Generate embeddings using HuggingFace sentence transformers
✔ Store vectors locally using FAISS (pickle-based)
✔ Answer questions using Groq LLM (Llama 3.1)
✔ Provides sources for transparency
✔ Streamlit UI for interactive usage

🧠 Tech Stack
Component	Library / Tool
LLM	Groq Llama-3.1 (langchain_groq)
Embeddings	HuggingFace Embeddings
Vectorstore	FAISS
Document Loader	UnstructuredURLLoader
RAG Chain	RetrievalQAWithSourcesChain (langchain-classic)
Frontend	Streamlit
Environment	Python 3, dotenv
📂 Project Structure
Equity Research Tool/
│
├── main.py                 # Streamlit App Logic
├── faiss_store_openai.pkl  # Local FAISS index (ignored in .gitignore)
├── .env                    # API Key file (ignored)
├── .gitignore              # Ignore sensitive/large files
└── README.md               # Documentation

⚙️ Installation & Setup
1. Clone the repository
git clone https://github.com/sahilk830/equity-research-rag.git
cd equity-research-rag

2. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # Mac/Linux
venv\Scripts\activate      # Windows

3. Install required packages
pip install streamlit langchain-community langchain-classic langchain-text-splitters langchain-huggingface langchain-groq unstructured[html] faiss-cpu python-dotenv


If installation fails on Windows:

pip install python-magic-bin pillow

🔑 Environment Variables

Create a .env file:

GROQ_API_KEY=your_groq_api_key_here


(Do NOT commit this file — it is ignored using .gitignore)

▶️ Running the App

Run Streamlit:

streamlit run main.py


Then open your browser at:

http://localhost:8501

🛠 How It Works (RAG Pipeline)

User enters URLs

App loads webpages → converts to clean text

Text is split into 1000-token chunks

HuggingFace embeddings are generated

FAISS index is saved locally (faiss_store_openai.pkl)

User asks a question

Relevant chunks are retrieved

Groq LLM generates an answer with verified sources

🧪 Example Query
What is the price of Tata Tiago iCNG?

🧱 Code Reference

Core logic inside main.py:

URL loading

Chunking

Embedding generation

FAISS vectorstore building

Groq LLM integration

RetrievalQAWithSourcesChain execution

Streamlit UI

Source: main.py 

main

🛡 Important Notes

faiss_store_openai.pkl is too large for GitHub and should be kept local.

.env should always remain private (API keys).

📌 Future Enhancements

Add multi-URL batching

Add PDF/Doc loaders

Add charts or summaries

Deploy on Streamlit Cloud

Add investment-grade reporting template

🤝 Contributing

Pull requests are welcome!
If you'd like to suggest improvements, feel free to open an issue.

⭐ Support

If you like the project, give it a ⭐ star on GitHub — it helps a lot!
