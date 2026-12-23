# AI Study Assistant — Material Summarization & Code Generation

**AI Study Assistant** is a web-based application built with Streamlit that helps users understand learning materials and generate programming code using Large Language Models (LLMs).

The application integrates two AI providers, **Google Gemini** and **Groq (Llama 3.3 70B)**, allowing users to choose their preferred AI model for summarizing documents and generating code.

## Features

### 1. AI-Powered Material Summarization
- Upload learning materials in PDF or TXT format.
- Automatically extract text from uploaded documents.
- Generate concise summaries containing key points.
- Choose between Google Gemini and Groq AI models.
- Display generated summaries directly in the application.

### 2. AI Code Generation
- Generate programming code based on natural language instructions.
- Select from multiple programming languages:
  - Python
  - JavaScript
  - Java
  - C++
  - HTML/CSS
  - SQL
- Receive generated code with syntax highlighting.
- Copy generated code directly from the application.

### 3. Multiple AI Model Integration
- **Google Gemini Flash Lite** — Provides AI-powered summarization and code generation.
- **Groq Llama 3.3 70B Versatile** — Provides fast AI inference for summarization and programming tasks.
- Switch between available AI providers through the application sidebar.

## Application Preview

<!-- Add application screenshots here -->

```text
assets/
└── screenshots/
    ├── dashboard.png
    ├── summarization.png
    └── code-generation.png
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12 | Main programming language |
| Streamlit | Web application framework |
| Google Gemini API | AI summarization and code generation |
| Groq API | LLM inference using Llama 3.3 70B |
| PyPDF | PDF text extraction |
| Python-dotenv | Environment variable management |
| Docker | Application containerization |

## Project Structure

```text
chatbot/
├── modules/
│   ├── __init__.py
│   ├── ai_gemini.py
│   ├── ai_groq.py
│   └── utils.py
├── app.py
├── requirements.txt
├── runtime.txt
├── dockerfile
├── .env.example
├── .dockerignore
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/USERNAME/chatbot.git
cd chatbot
```

Replace `USERNAME` with your GitHub username.

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows (PowerShell):**

```powershell
.\venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure API Keys

Create a `.env` file in the project root directory:

```env
GEMINI_API_KEY=your_gemini_api_key
GROQ_API_KEY=your_groq_api_key
```

Obtain your API keys from:

- Google AI Studio: https://aistudio.google.com/
- Groq Console: https://console.groq.com/

At least one valid API key is required to run the application.

### 5. Run the Application

```bash
streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## How to Use

### Material Summarization

1. Launch the application.
2. Select an available AI model from the sidebar.
3. Upload a PDF or TXT learning document.
4. Open the **Material Summarization** tab.
5. Click **Summarize Now**.
6. View the generated summary.

### Code Generation

1. Open the **Code Generation** tab.
2. Select your desired programming language.
3. Enter a description of the code you want to generate.
4. Click **Generate Code**.
5. View and copy the generated code.

## AI Integration

The application separates AI provider implementations into independent modules to maintain modularity and simplify integration.

| Module | Responsibility |
|---|---|
| `ai_gemini.py` | Gemini API initialization, summarization, and code generation |
| `ai_groq.py` | Groq API initialization, summarization, and code generation |
| `utils.py` | PDF and TXT text extraction |
| `app.py` | Streamlit interface, user interactions, and AI provider selection |

## Limitations

- Document uploads currently support PDF and TXT formats.
- DOCX files are not currently supported.
- Text input for summarization is limited to the first 5,000 characters.
- AI-generated results depend on API availability and provider usage limits.
- Generated code should be reviewed and tested before being used in actual projects.

## Deployment

The project includes a Dockerfile for containerized deployment.

Build the Docker image:

```bash
docker build -t ai-study-assistant .
```

Run the container:

```bash
docker run -p 8501:8501 \
  -e GEMINI_API_KEY=your_gemini_api_key \
  -e GROQ_API_KEY=your_groq_api_key \
  ai-study-assistant
```

## License

This project was developed for educational purposes as part of an Agile-based learning assistant application project.
