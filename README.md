# 🤖 AI-Powered University Helpdesk System

An intelligent university helpdesk chatbot that helps students get quick and relevant answers to academic and administrative queries using **Natural Language Processing (NLP), Sentence Transformers, semantic similarity, and Generative AI**.

---

## 📌 Project Overview

Students often face difficulties finding accurate information about university processes such as fees, ERP issues, attendance, examinations, placements, ID cards, and departmental queries.

The **AI-Powered University Helpdesk System** provides a centralized conversational interface where students can ask questions in natural language and receive relevant responses.

The system uses **Sentence Transformer embeddings** and **cosine similarity** to identify the most semantically relevant query from a structured knowledge base. A fallback mechanism can be used for queries that do not sufficiently match the stored knowledge base.

The project is implemented using **Python and Streamlit**. The research paper describes the use of the `all-MiniLM-L6-v2` Sentence Transformer model and a JSON-based knowledge base.

---

## ✨ Features

* 💬 Natural language query processing
* 🧠 Semantic understanding using sentence embeddings
* 🔎 Cosine similarity-based query matching
* 📚 JSON-based university knowledge base
* 🎯 Threshold-based response selection
* 🤖 Generative AI fallback for complex queries
* ⚡ Fast response generation
* 🖥️ Interactive Streamlit interface
* 💬 Chat history support
* 📈 Scalable knowledge base

---

## 🛠️ Technologies Used

| Technology            | Purpose                             |
| --------------------- | ----------------------------------- |
| Python                | Application development             |
| Streamlit             | Web interface                       |
| Sentence Transformers | Sentence embeddings                 |
| `all-MiniLM-L6-v2`    | Semantic representation             |
| Cosine Similarity     | Query matching                      |
| JSON                  | Knowledge base                      |
| Gemini API            | Generative AI fallback              |
| NumPy / Scikit-learn  | Numerical and similarity operations |

---

## 🧠 How It Works

```text
                 ┌─────────────────┐
                 │   User Query    │
                 └────────┬────────┘
                          ↓
                 ┌─────────────────┐
                 │ Text Processing │
                 └────────┬────────┘
                          ↓
                 ┌─────────────────┐
                 │ Sentence        │
                 │ Embedding       │
                 └────────┬────────┘
                          ↓
                 ┌─────────────────┐
                 │ Cosine          │
                 │ Similarity      │
                 └────────┬────────┘
                          ↓
                 ┌─────────────────┐
                 │ Best Match      │
                 └────────┬────────┘
                          ↓
                 ┌─────────────────┐
                 │ Threshold Check │
                 └───────┬─┬───────┘
                         │ │
                Match ───┘ └─── No Match
                  ↓                ↓
          ┌──────────────┐   ┌──────────────┐
          │ Knowledge    │   │ Generative   │
          │ Base Response│   │ AI Fallback  │
          └───────┬──────┘   └──────┬───────┘
                  │                 │
                  └────────┬────────┘
                           ↓
                  ┌─────────────────┐
                  │   User Response │
                  └─────────────────┘
```

## The research methodology describes dataset representation, preprocessing, semantic embedding generation, cosine similarity calculation, threshold-based response selection, fallback generation, and Streamlit-based interaction.

## 📂 Project Structure

```text
ai-powered-university-helpdesk/
│
├── app.py
│
├── data/
│   └── knowledge_base.json
│
├── utils/
│   ├── embeddings.py
│   ├── similarity.py
│   └── response_handler.py
│
├── assets/
│   ├── chatbot.png
│   └── architecture.png
│
├── research/
│   └── AI_Powered_University_Helpdesk_System.pdf
│
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```

> Adjust the structure above to match your actual files. Don't create placeholder files just to match the README.

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-powered-university-helpdesk.git
```

### 2. Navigate to the project

```bash
cd ai-powered-university-helpdesk
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔐 Environment Variables

If the project uses the Gemini API, store your API key as an environment variable.

Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key_here
```

**Never upload your `.env` file or API key to GitHub.**

Add this to `.gitignore`:

```text
.env
venv/
.venv/
__pycache__/
*.pyc
```

---

## ▶️ Run the Application

Start the Streamlit application using:

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 📊 Performance

The reported experimental results in the research paper are:

| Metric                |  Result |
| --------------------- | ------: |
| Accuracy              |     92% |
| Precision             |     89% |
| Recall                |     91% |
| F1-Score              |     90% |
| Average Response Time | 1.2 sec |

These values are reported in the project's research paper.

The paper also reports that the knowledge-base response time was approximately **0.2 seconds**, compared with approximately **1.2 seconds** for the AI fallback in the reported experiment.

---

## 🖥️ Screenshots

### Chatbot Interface

Add your application screenshot here:

```markdown
![Chatbot Interface](assets/chatbot.png)
```

### System Architecture

Add your architecture diagram here:

```markdown
![System Architecture](assets/architecture.png)
```

---

## 📚 Example Queries

The system can be used for queries related to areas such as:

* 💰 Fee-related information
* 🖥️ ERP issues
* 📅 Examination schedules
* 📊 Attendance
* 🪪 ID cards
* 🏢 Department information
* 🎓 Placements
* 🏥 Medical leave

These categories are described in the project's methodology and knowledge-base design.

---

## 🔬 Methodology

### 1. Dataset

University queries and responses are stored in a structured JSON knowledge base.

### 2. Text Processing

User input is normalized before generating embeddings.

### 3. Sentence Embeddings

The system uses the **Sentence Transformer `all-MiniLM-L6-v2`** to convert queries into numerical vector representations.

### 4. Similarity Calculation

Cosine similarity is calculated between the user's query embedding and the stored query embeddings.

### 5. Response Selection

The highest similarity score is selected and compared against a predefined threshold.

### 6. Fallback

If the similarity score does not meet the required threshold, the system can use a generative AI fallback.

This workflow follows the methodology described in the research paper.

---

## 🚀 Future Improvements

* 🔎 Retrieval-Augmented Generation (RAG)
* 🌐 Multilingual support
* 🎙️ Voice-based interaction
* 🔄 Real-time university database integration
* 🧠 Context-aware multi-turn conversations
* 📢 Real-time announcements and notifications
* 📈 Dynamic knowledge-base updates

These improvements are also identified as future directions in the research paper.

---

## 📄 Research Paper

The research paper for this project is included in the `research/` directory.

**Title:** AI Powered University Helpdesk System

**Authors:**

* Ch. Harsha
* Kothuru Navadeep
* Veluri Yashwanth Reddy

**Institution:** Manav Rachna University

The paper presents the system design, methodology, experimental results, discussion, and future improvements.

---

## 👨‍💻 Authors

**Kothuru Navadeep**
B.Tech CSE (AI & ML)
Manav Rachna University

**Ch. Harsha**
B.Tech CSE
Manav Rachna University

**Veluri Yashwanth Reddy**
B.Tech CSE
Manav Rachna University

---

## 📜 License

This project is developed for educational and research purposes.
