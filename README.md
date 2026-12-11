# 🌐 REST API Projects: FastAPI, MySQL, Requests & Streamlit

A hands-on collection of Python projects for learning **REST APIs from both sides**: **building** an API with **FastAPI** and **MySQL**, **consuming** public APIs with **Requests**, and building a **Streamlit** web UI that talks to your own API.

> 🎯 Build an API → 📡 Call APIs → 🖥️ Put a UI on top: the full journey in one repo.

---

## 📚 Projects

| # | Project | What You'll Learn | Tech |
|---|---------|-------------------|------|
| 2 | [**Student-CRUD-API**](#-project-2-student-crud-api) | Building a REST API with database storage | FastAPI · Pydantic · MySQL · Uvicorn |
| 3 | [**Consumer-App**](#-project-3-consumer-app) | Calling public REST APIs from Python | Requests |
| 4 | [**Streamlit-App**](#-project-4-streamlit-app) | Building web UIs and connecting them to an API | Streamlit · Requests · pandas |

---

## 🏗️ How It All Fits Together

```
┌──────────────────────────┐     HTTP (JSON)     ┌──────────────────────────┐      ┌──────────┐
│  4. Streamlit-App        │  ───────────────►   │  2. Student-CRUD-API     │ ───► │  MySQL   │
│  student-consumer.py     │   127.0.0.1:8000    │  FastAPI                 │      │  pydb    │
│  (Student Management UI) │  ◄───────────────   │                          │ ◄─── │ STUDENTS │
└──────────────────────────┘                     └──────────────────────────┘      └──────────┘

┌──────────────────────────┐     HTTP (JSON)     ┌──────────────────────────┐
│  3. Consumer-App         │  ───────────────►   │  Public APIs             │
│  get_users.py            │                     │  JSONPlaceholder         │
│  get_city_info.py        │  ◄───────────────   │  Open-Meteo              │
└──────────────────────────┘                     └──────────────────────────┘
```

---

## 🎓 Project 2: Student-CRUD-API

A **FastAPI** REST API that stores student records in a **MySQL** database, with automatic data validation through **Pydantic**.

### ✨ Features

- 🚀 **FastAPI** with automatic interactive docs (Swagger UI)
- ✅ **Pydantic validation**: name and course must be 3–15 characters, and the fee must be greater than 0
- 🗄️ **MySQL storage**: the `STUDENTS` table is created automatically when the app starts
- 🛡️ **Parameterized SQL queries** to prevent SQL injection
- 📦 Consistent JSON responses: `success`, `message`, `data`

### 🔗 API Endpoints

Base path: `/api`

| Method | Endpoint | Description | Status |
|--------|----------|-------------|--------|
| `POST` | `/api/student` | Create a new student | `201 Created` |
| `GET` | `/api/students` | Get all students | `200 OK` |
| `GET` | `/api/students/{student_id}` | Get one student by ID | `200 OK` |

### 🗄️ Database Table

```sql
CREATE TABLE IF NOT EXISTS STUDENTS (
    ID     INT AUTO_INCREMENT PRIMARY KEY,
    NAME   VARCHAR(100) NOT NULL,
    COURSE VARCHAR(100) NOT NULL,
    FEE    DECIMAL(10,2) NOT NULL
);
```

### 📨 Example Request

```http
POST /api/student
Content-Type: application/json

{
  "name": "Ravi Kumar",
  "course": "PYTHON",
  "fee": 15000
}
```

**Response (`201`):**

```json
{
  "success": true,
  "Message": "Student Created",
  "data": { "name": "Ravi Kumar", "course": "PYTHON", "fee": 15000.0 }
}
```

---

## 📡 Project 3: Consumer-App

Simple scripts that show how to **call public REST APIs** using the `requests` library.

| Script | API | What it does |
|--------|-----|--------------|
| `get_users.py` | [JSONPlaceholder](https://jsonplaceholder.typicode.com/) | Fetches a list of sample users and prints the status code and the JSON response |
| `get_city_info.py` | [Open-Meteo](https://open-meteo.com/) | 1️⃣ Looks up a city's coordinates (Hyderabad) with the **Geocoding API**, then 2️⃣ gets the **current temperature, humidity, and wind speed** from the **Forecast API** |

**Concepts:** `requests.get()` · query parameters with `params={}` · `response.status_code` · `response.text`

> 🔓 Both APIs are **free and need no API key**.

---

## 🖥️ Project 4: Streamlit-App

Three Streamlit apps, from a first UI to a complete API-powered app:

| Script | Description |
|--------|-------------|
| `app.py` | 👋 **First Streamlit app**: titles, headers, markdown, text inputs, a select box, a file uploader, and a button |
| `ui-demo.py` | 🎨 **Styled widgets demo**: custom CSS, two-column layout, text area, image upload, a spinner, and a mock chatbot with `st.chat_input` |
| `student-consumer.py` | 🎓 **Student Management System**: a full UI for the Student-CRUD-API |

### 🎓 Student Management System (`student-consumer.py`)

| Menu Option | Action | API Call |
|-------------|--------|----------|
| ➕ **Create Student** | Enter a name, course, and fee, then save | `POST /api/student` |
| 📋 **View Students** | List all students with **Total Students**, **Total Fee**, and **Average Fee** metrics | `GET /api/students` |
| 🔍 **Search Student** | Find a student by ID | `GET /api/students/{id}` |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [FastAPI](https://fastapi.tiangolo.com/) | Building the REST API |
| [Pydantic](https://docs.pydantic.dev/) | Request validation |
| [Uvicorn](https://www.uvicorn.org/) | ASGI server that runs FastAPI |
| [MySQL](https://www.mysql.com/) + [mysql-connector-python](https://pypi.org/project/mysql-connector-python/) | Database |
| [Requests](https://requests.readthedocs.io/) | Calling REST APIs |
| [Streamlit](https://streamlit.io/) | Web UIs |
| [pandas](https://pandas.pydata.org/) | Displaying API data as tables |

---

## 📁 Project Structure

```
rest-api-projects/
├── 2. Student-CRUD-API/
│   ├── main.py              # FastAPI app: model, routes, startup event
│   ├── db.py                # MySQL connection and database functions
│   └── requirements.txt
│
├── 3.Consumer-App/
│   ├── get_users.py         # JSONPlaceholder users API
│   ├── get_city_info.py     # Open-Meteo geocoding and weather APIs
│   └── requirements.txt
│
└── 4. Streamlit-App/
    ├── app.py               # First Streamlit app
    ├── ui-demo.py           # Styled widgets demo
    ├── student-consumer.py  # Student Management UI for the API
    └── requirements.txt
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- MySQL Server (for Project 2)

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/rest-api-projects.git
cd rest-api-projects
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install all dependencies

```bash
pip install fastapi uvicorn mysql-connector-python requests streamlit pandas
```

---

### ▶️ Run Project 2: Student-CRUD-API

**a) Create the database** (the table is created automatically, but the database must exist first):

```sql
CREATE DATABASE pydb;
```

**b) Set your MySQL credentials** in `db.py`:

```python
def get_connection():
    return mysql.connector.connect(
        host="localhost",
        user="root",
        password="your_mysql_password",
        database="pydb"
    )
```

**c) Start the API:**

```bash
cd "2. Student-CRUD-API"
uvicorn main:app --reload
```

The API runs at **http://127.0.0.1:8000**.

📖 **Interactive API docs:** open **http://127.0.0.1:8000/docs** to test every endpoint in your browser.

---

### ▶️ Run Project 3: Consumer-App

```bash
cd "3.Consumer-App"
python get_users.py
python get_city_info.py
```

---

### ▶️ Run Project 4: Streamlit-App

```bash
cd "4. Streamlit-App"

streamlit run app.py                   # First Streamlit app
streamlit run ui-demo.py               # Widgets demo
streamlit run student-consumer.py      # Student Management System
```

> ⚠️ `student-consumer.py` needs the **Student-CRUD-API running** at `http://127.0.0.1:8000`. Start Project 2 in a separate terminal first.

---

## 🔒 Security

- **Don't commit real database passwords.** Store credentials in a `.env` file and load them with [python-dotenv](https://pypi.org/project/python-dotenv/).
- Add a `.gitignore`:
  ```gitignore
  .env
  venv/
  __pycache__/
  .idea/
  ```

---

## 🔮 Ideas for Improvement

- ✏️ Add **Update** (`PUT /api/students/{id}`) and 🗑️ **Delete** (`DELETE /api/students/{id}`) to complete the CRUD operations
- Return a proper **404** status when a student isn't found
- Load database credentials from environment variables
- Add search by name or course, and pagination
- Show the weather data from `get_city_info.py` in a Streamlit dashboard
- Use FastAPI's `lifespan` handler instead of the older `@app.on_event("startup")`

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If this repo helped you learn REST APIs, give it a star!
