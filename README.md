# 🚀 AI-Powered SQL Query Generator

An AI-driven tool that converts **natural language queries into optimized SQL queries** and executes them in a MySQL database.  
Built with **FastAPI**, **Streamlit**, **LangChain**, and **Google Gemini**.

---

## 📌 Features
✅ Convert **natural language to SQL** using Gemini 
✅ **Execute SQL queries** in a MySQL database  
✅ **Query validation** & **indexing suggestions** for optimization  
✅ Interactive **web UI with Streamlit**  
✅ **FastAPI backend** with REST API support  

---

## 🛠️ Tech Stack
- **Backend:** FastAPI, SQLAlchemy, GoogleGemini
- **Frontend:** Streamlit
- **Database:** MySQL
- **AI Model:** Google Gemini
- **Deployment:** Uvicorn (for FastAPI), Streamlit Cloud (for UI)

---

## 🚀 Setup & Installation

### **1️⃣ Clone the Repository**
```bash
git clone https://github.com/<your-github-username>/AI-Powered-SQL-Query-Generator.git
cd AI-Powered-SQL-Query-Generator


##  Create a Virtual Environment & Install Dependencie

python -m venv venv
source venv/bin/activate   # On macOS/Linux
venv\Scripts\activate      # On Windows
pip install -r requirements.txt




🏗️ Running the Application
1️⃣ Start FastAPI Backend

uvicorn app:app --reload

2️⃣ Start Streamlit UI

streamlit run ui.py
