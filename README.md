# 🚗 Smart Toll AI Agent

An AI-powered Smart Toll Management System that automatically detects vehicle violations, calculates fines, retrieves relevant traffic laws using Retrieval-Augmented Generation (RAG), and generates professional AI reports using Google's Gemini AI.

---

## 📌 Project Overview

The Smart Toll AI Agent automates the toll violation process by:

- Reading vehicle violation records from a CSV file.
- Calculating penalties based on traffic violations.
- Retrieving relevant traffic laws using RAG.
- Generating a professional violation report using Gemini AI.
- Displaying the results through an interactive Streamlit dashboard.

---

## 🚀 Features

- 📄 Upload vehicle violation CSV
- 🚗 Search by Vehicle Number
- 💰 Automatic Fine Calculation
- 💳 Wallet Balance Deduction
- 🤖 AI-generated Traffic Violation Report
- 📚 Retrieval-Augmented Generation (RAG)
- 📖 Traffic Law Retrieval
- ⚡ FastAPI Backend
- 🎨 Streamlit Frontend

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| FastAPI | Backend API |
| Streamlit | Frontend Dashboard |
| Pandas | CSV Processing |
| Gemini AI | AI Report Generation |
| LlamaIndex | RAG Framework |
| HuggingFace Embeddings | Text Embeddings |
| ChromaDB | Vector Database |
| Git | Version Control |
| GitHub | Repository Hosting |

---

## 📂 Project Structure

```
smart_toll_agent/
│
├── backend/
│   ├── app.py
│   ├── tools.py
│   ├── rag.py
│   └── gemini_helper.py
│
├── frontend/
│   └── dashboard.py
│
├── data/
│   ├── traffic_laws.txt
│   └── vehicle_logs.csv
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ⚙️ Project Workflow

```
User
   │
   ▼
Streamlit Dashboard
   │
   ▼
FastAPI Backend
   │
   ├───────────────┐
   ▼               ▼
CSV Reader      RAG System
   │               │
Fine Calc.   Traffic Laws
   │               │
   └──────► Gemini AI
                 │
                 ▼
         AI Generated Report
```

---

## 📚 RAG Pipeline

```
traffic_laws.txt
        │
        ▼
LlamaIndex
        │
        ▼
Embeddings
        │
        ▼
ChromaDB
        │
        ▼
Relevant Traffic Law
        │
        ▼
Gemini AI
```

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/smart-toll-ai-agent.git
```

### Go to Project Folder

```bash
cd smart-toll-ai-agent
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Virtual Environment

Linux / WSL

```bash
source venv/bin/activate
```

Windows

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Create .env

```env
GEMINI_API_KEY=YOUR_API_KEY
```

### Start Backend

```bash
uvicorn backend.app:app --reload
```

### Start Frontend

```bash
streamlit run frontend/dashboard.py
```

---

## 📸 Screenshots

### Dashboard

(Add Screenshot Here)

### AI Generated Report

(Add Screenshot Here)

### RAG Output

(Add Screenshot Here)

---

## 🎯 Future Improvements

- PDF Report Download
- Dashboard Analytics
- Toll Payment Gateway
- User Authentication
- Database Integration
- Vehicle History Tracking

---

## 👩‍💻 Author

**Shruti Deshmane**

GitHub: https://github.com/shrutideshmane-IT

---

## ⭐ If you like this project

Please consider giving this repository a ⭐ on GitHub.
