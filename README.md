# AI Study Assistant 🤖

## About the Project

AI Study Assistant is an AI-powered application developed using Python and Streamlit. It integrates the Gemma 3:1B Large Language Model (LLM) through Ollama to generate responses to user questions.

The application provides an interactive interface where users can ask questions and receive AI-generated answers to support their learning.

## Technologies Used

- **Programming Language:** Python
- **Frontend:** Streamlit
- **LLM Runtime:** Ollama
- **AI Model:** Gemma 3:1B

## Features

- Interactive web-based user interface.
- AI-generated responses to user questions.
- Integration with the Gemma 3:1B language model.
- Local execution using Ollama.
- Real-time response display through Streamlit.

## Screenshots

### Application Interface

![AI Study Assistant Home Page](<img width="1917" height="1015" alt="image" src="https://github.com/user-attachments/assets/7f011ea2-0ce3-4a94-8302-2aa8c33145c7" />
)

### AI-Generated Response

![AI Generated Response]()<img width="1910" height="1012" alt="image" src="https://github.com/user-attachments/assets/c5de08aa-e1a5-40a6-a597-b972291096d8" />


## Project Structure

```text
AI-Study-Assistant/
│
├── app.py
├── requirements.txt
├── .gitignore
├── README.md
│
└── screenshots/
    ├── home.png
    └── response.png
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd AI-Study-Assistant
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install and Set Up Ollama

Install Ollama and download the Gemma 3:1B model.

```bash
ollama pull gemma3:1b
```

### 5. Run the Application

```bash
python -m streamlit run app.py
```

The application will open in your browser at:

`http://localhost:8501`

## How to Use

1. Start the Ollama service.
2. Run the Streamlit application.
3. Enter your question in the input field.
4. Submit the question.
5. View the AI-generated response.

## Deployment

The application runs locally using Streamlit and Ollama. Public cloud deployment is not implemented.

## Author

**Liya Reji**
