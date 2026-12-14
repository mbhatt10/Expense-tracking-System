# 💰 Expense Management System

A full-stack **Expense Management System** built with Python, featuring a **Streamlit frontend** and a **FastAPI backend**. The application is designed to simplify expense tracking through a structured architecture that separates the user interface from backend API services.

---

## 🚀 Project Overview

The Expense Management System demonstrates how Python can be used to build a modular, API-driven application by combining Streamlit for the frontend and FastAPI for backend operations.

The project follows a frontend-backend architecture, making the application easier to maintain, test, and extend.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive frontend |
| FastAPI | Backend REST API |
| Uvicorn | ASGI server |
| Pytest | Testing framework |

## ✨ Key Components

- **Interactive Frontend:** Streamlit-based user interface.
- **REST API Backend:** FastAPI-powered backend services.
- **Modular Architecture:** Separate frontend and backend components.
- **Testing:** Dedicated test directory for frontend and backend validation.
- **API Documentation:** FastAPI automatically generates interactive API documentation.

## 📂 Project Structure

```text
expense-management-system/
│
├── frontend/
│   └── app.py              # Streamlit application
│
├── backend/
│   └── server.py           # FastAPI backend
│
├── tests/                  # Application test cases
│
├── requirements.txt        # Python dependencies
│
└── README.md               # Project documentation
```

## ⚙️ Installation & Setup

Follow these steps to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/expense-management-system.git

cd expense-management-system
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the FastAPI Backend

```bash
uvicorn server.server:app --reload
```

The backend API will be available at:

`http://127.0.0.1:8000`

**Interactive API documentation:**

`http://127.0.0.1:8000/docs`

### 4. Launch the Streamlit Frontend

Open a separate terminal and run:

```bash
streamlit run frontend/app.py
```

The frontend will be accessible at:

`http://localhost:8501`

## 🧪 Running Tests

Run the test suite using:

```bash
pytest
```

## 🏗️ Application Architecture

```text
          USER
            |
            v
    STREAMLIT FRONTEND
            |
            v
       FASTAPI BACKEND
            |
            v
       BACKEND SERVICES
```

The frontend communicates with the backend through API requests, keeping presentation and backend processing logically separated.

## 🔮 Future Improvements

Potential areas for further development:

- Expense analytics and interactive dashboards.
- Monthly and yearly spending reports.
- Expense categorization and filtering.
- User authentication and authorization.
- Database integration and persistent storage.
- Data visualization for spending patterns.

## 👨‍💻 Author

**Mukesh Bhatt**

Python | Data Engineering | Data Analytics

---

⭐ If you find this project interesting, consider giving the repository a star!
