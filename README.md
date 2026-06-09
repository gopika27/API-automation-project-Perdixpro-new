# API-automation-project-Perdixpro-new
# API Automation Testing Framework

## 📌 Overview

This project is a Python-based API automation framework designed to test multiple APIs efficiently using Swagger/OpenAPI definitions. It supports automated test case generation, execution, and reporting.

---

## 🚀 Features

* 🔹 Automated API testing using Swagger/OpenAPI
* 🔹 Supports GET, POST, PUT, DELETE methods
* 🔹 Dynamic test case generation using AI
* 🔹 Token-based authentication handling
* 🔹 Error validation and response checking
* 🔹 Excel report generation for test results

---

## 🛠️ Tech Stack

* Python
* Requests
* Pandas
* OpenAPI / Swagger
* AI-based test case generation

---

## 📂 Project Structure

* `main.py` → Entry point to run automation
* `executor.py` → Executes API requests
* `auth.py` → Handles authentication
* `ai_generator.py` → Generates test cases
* `config.py` → Configuration settings
* `check_errors.py` → Validates API responses

---

## ⚙️ Setup Instructions

1. Clone the repository:

```
git clone <your-repo-url>
```

2. Create virtual environment:

```
python -m venv venv
```

3. Activate environment:

```
venv\Scripts\activate
```

4. Install dependencies:

```
pip install -r requirements.txt
```

5. Add your environment variables in `.env` file:

```
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ How to Run

```
python main.py
```

---

## 📊 Output

* Generates API test execution report in Excel
* Displays API status, response, and errors

---

## ⚠️ Notes

* `.env` file is ignored for security reasons
* Virtual environment is excluded from repository
* Ensure API endpoints and credentials are correctly configured

---

## 📌 Future Improvements

* Improve AI-based test case generation
* Add support for more complex validations
* Integrate with CI/CD pipelines

---

## 👩‍💻 Author

Gopika G
