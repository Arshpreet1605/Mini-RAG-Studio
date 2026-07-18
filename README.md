![Python](https://img.shields.io/badge/Python-3.13-blue)    ![Streamlit](https://img.shields.io/badge/Streamlit-App-red)   ![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
                            ![Gemini](https://img.shields.io/badge/Google-Gemini-orange) ![License](https://img.shields.io/badge/License-MIT-yellow)
# 📄 Mini RAG Studio

An interactive Retrieval-Augmented Generation (RAG) application that enables users to upload PDF documents and ask natural language questions using Google Gemini and LangChain.

## 🚀 Features

- 📄 Upload PDF documents
- 🔍 Semantic search using FAISS or ChromaDB
- 🤖 Google Gemini powered responses
- 🧠 HuggingFace Embeddings
- 📚 Retrieved chunk visualization
- 📍 Source page tracking
- 💬 Conversation history
- ⚙ Adjustable chunk size and overlap
- 🌙 Dark mode Streamlit interface

## 🛠 Tech Stack

- Python
- Streamlit
- LangChain
- Google Gemini API
- HuggingFace Embeddings
- FAISS
- ChromaDB
## 🏗️ Architecture

```mermaid
flowchart TD

A[📄 Upload PDF] --> B[PyPDFLoader]
B --> C[Recursive Character Text Splitter]

C --> D[HuggingFace Embeddings]

D --> E1[FAISS]
D --> E2[ChromaDB]

E1 --> F[Similarity Search]
E2 --> F

F --> G[Relevant Chunks]

G --> H[Prompt Template]

H --> I[Google Gemini]

I --> J[💬 Generated Answer]

J --> K[Conversation History]
```
### Workflow

1. Upload a PDF document.
2. Extract text using **PyPDFLoader**.
3. Split the text into smaller chunks.
4. Convert each chunk into vector embeddings using **HuggingFace Embeddings**.
5. Store embeddings in **FAISS** or **ChromaDB**.
6. Perform similarity search to retrieve the most relevant chunks.
7. Pass the retrieved context to **Google Gemini** through LangChain.
8. Display the generated answer along with the retrieved context.
## Run Locally

```bash
git clone https://github.com/Arshpreet1605/Mini-RAG-Studio.git

cd Mini-RAG-Studio

pip install -r requirements.txt

streamlit run app.py
```
<img width="1906" height="1017" alt="Screenshot 2026-07-18 162117" src="https://github.com/user-attachments/assets/9d8c5f84-1d90-468d-8fad-88d95846e0e2" />
<img width="1905" height="847" alt="Screenshot 2026-07-18 162259" src="https://github.com/user-attachments/assets/e4f930e2-11ac-4605-b855-7e281099930a" />
<img width="1906" height="877" alt="Screenshot 2026-07-18 162324" src="https://github.com/user-attachments/assets/dba8e340-8253-40fb-bae2-49909468d238" />

## Future Improvements

- OCR support
- Multi-document chat
- Image understanding
- Streaming responses
- Citation highlighting

---

Made with ❤️ by Arshpreet Kaur
