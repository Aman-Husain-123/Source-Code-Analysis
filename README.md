# 🚀 Source Code Analysis using Generative AI

A Flask web app that ingests a GitHub repository, builds a local vector index (ChromaDB), and lets you chat with the codebase using a LangChain conversational retrieval pipeline powered by OpenAI.

---

## 📌 Features

- 🔍 Analyze entire code repositories
- 🤖 Powered by OpenAI (GPT-based models)
- 📄 Automatic code chunking and summarization
- 🧠 Context-aware insights using LangChain
- 💾 Vector storage using ChromaDB
- 🌐 Simple Flask-based web interface
- 💬 Conversational memory for multi-turn queries

---

## 🛠️ Tech Stack

- **Python 3.10**
- **Flask** – Web framework
- **LangChain** – Orchestration & chains
- **OpenAI API** – LLM & embeddings
- **ChromaDB** – Vector database
- **tiktoken** – Token counting
- **GitPython** – Git operations
- **python-dotenv** – Environment management

---

## 📂 Project Structure

```text
.
├── app.py                  # Flask app + routes
├── store_index.py          # Builds/updates vector DB from ingested repo
├── src/
│   ├── __init__.py
│   └── helper.py           # repo_ingestion(), load_embedding(), etc.
├── templates/
│   └── index.html          # UI
├── static/
│   ├── style.css
│   └── jquery.min.js
├── research/
│   └── trials.ipynb
├── requirements.txt
├── .env                    # local secrets (not committed)
└── .gitignore
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Aman-Husain-123/Source-Code-Analysis.git
cd Source-Code-Analysis
```

### 2️⃣ Create Conda Environment

```bash
conda create -n llmapp python=3.10 -y
conda activate llmapp
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

**⚠️ Windows Users:** If you get a `Microsoft Visual C++ 14.0 or greater is required` error:
- Install **Microsoft C++ Build Tools** from [Visual Studio](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
- Select **Desktop development with C++**
- Restart terminal and retry `pip install -r requirements.txt`

### 4️⃣ Setup Environment Variables

Create a `.env` file in the root directory:

```ini
OPENAI_API_KEY=your_openai_api_key_here
```

### 5️⃣ Run the Application

```bash
python app.py
```

### 6️⃣ Open in Browser

Navigate to:

```
http://127.0.0.1:8080/
```

---

## 💡 How It Works

1. **Repo Ingestion** – Loads repository files via `repo_ingestion()`
2. **Chunking** – Splits code into manageable chunks
3. **Embeddings** – Converts chunks into vector embeddings using OpenAI
4. **Storage** – Persists embeddings in ChromaDB (`db/` folder)
5. **Retrieval** – Uses MMR (Maximal Marginal Relevance) to fetch relevant code
6. **Generation** – ChatOpenAI answers questions using retrieved context + memory
7. **UI** – Displays results via Flask web interface

---

## 🌐 API Endpoints

### `GET /`
Renders the home page (`index.html`).

### `POST /chatbot`
Ingests a repository and builds the vector index.

**Request:**
```json
{
  "question": "https://github.com/user/repo"
}
```

**Response:**
```json
{
  "response": "https://github.com/user/repo"
}
```

### `POST /get`
Chat with the indexed repository.

**Request (Form Data):**
```
msg=What does this function do?
```

**Response:**
```
Plain text answer from the model
```

**Special Command:**
```
msg=clear
```
Clears the local `repo/` folder.

---

## ⚠️ Notes & Known Issues

- **Windows Compatibility:** The `clear` command uses `os.system("rm -rf repo")`, which is Linux/macOS specific. On Windows, it will not work as-is.
- **Synchronous Indexing:** Repository indexing runs inside the request handler, which may be slow for large codebases. Consider moving to a background job (Celery/RQ) for production.
- **API Key Security:** Never commit your `.env` file. Keep your OpenAI API key private.
- **Internet Required:** Requires internet connection for OpenAI API calls.
- **Large Repos:** Processing large repositories may take considerable time.

---

## 🚀 Future Improvements

- [ ] Support for multiple LLM providers (Anthropic, Hugging Face, etc.)
- [ ] Improve UI/UX with better chat interface
- [ ] Direct GitHub repo URL input in UI
- [ ] Optimize embedding performance (caching, batching)
- [ ] Add background job queue for indexing
- [ ] Cross-platform `clear` command
- [ ] Authentication & rate limiting
- [ ] Unit tests & CI/CD pipeline
- [ ] Docker containerization

---

## 📝 License

See [LICENSE](LICENSE).

---

## 👨‍💻 Author

**Aman Husain**

---

## 📧 Support

For issues or questions, please open a GitHub issue or contact the author.