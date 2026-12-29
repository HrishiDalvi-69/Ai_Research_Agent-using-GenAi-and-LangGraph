# AI Research Agent | GenAI + LangGraph

An intelligent research assistant built with Python, LangGraph, and Generative AI that automates the process of researching topics and generating well-organized reports.

The application takes a topic from the user, searches for relevant information across the web, processes the collected sources using a Groq-powered LLM, and generates a structured research summary through an interactive Streamlit interface.

## Key Capabilities

- **AI-Powered Research:** Automatically explores user-provided topics using an LLM.
- **LangGraph Workflow:** Organizes the research process into connected and structured execution steps.
- **Automated Web Search:** Retrieves relevant information using the `ddgs` search library.
- **Multiple Search Queries:** Creates different search queries to gather information from various perspectives.
- **Source Processing:** Collects and organizes information obtained from web searches.
- **Report Generation:** Converts research findings into a readable, structured report.
- **Interactive Interface:** Provides a simple Streamlit-based interface for entering topics and viewing results.
- **Error Management:** Includes fallback handling for search failures and API-related issues.
- **Environment Configuration:** Uses a `.env` file to manage API credentials and model settings.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| LangGraph | Workflow orchestration |
| Groq API | LLM integration |
| DDGS | Web search |
| Streamlit | User interface |
| python-dotenv | Environment configuration |

## Getting Started

### Prerequisites

- Windows 10 or Windows 11
- Python 3.11 or 3.12
- Groq API key
- Internet connection

### 1. Clone the Repository

```bash
git clone <your-github-repository-url>
cd AI_Research_Agent
```

### 2. Set Up a Virtual Environment

```powershell
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```powershell
pip install -r requirements.txt
pip install -U ddgs
```

### 4. Configure Environment Variables

Create a `.env` file in the main project directory and add your Groq credentials:

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=llama-3.1-8b-instant
```

You can configure another model if it is available through your Groq account.

**Important:** Never upload your actual API key or `.env` file to GitHub.

### 5. Launch the Application

Start the Streamlit application using:

```powershell
python -m streamlit run app.py
```

Once the application starts, open the local URL displayed in your terminal.

### 6. Run the Workflow Test

To verify the research workflow independently of the interface:

```powershell
python test_graph.py
```

## How It Works
The application follows a multi-stage research pipeline:

1. **Topic Input:** The user enters a subject they want to research.
2. **Query Generation:** The LLM generates multiple search queries based on the topic.
3. **Web Research:** The search component retrieves relevant online information.
4. **Information Collection:** Retrieved results are gathered and processed.
5. **AI Analysis:** The Groq LLM analyzes the available research material.
6. **Report Creation:** The collected information is transformed into a structured research report.
7. **Output Display:** The final report is presented through the Streamlit interface.

## Workflow Architecture


       User Input
            |
            v
      LangGraph START
            |
            v
   Generate Search Queries
            |
            v
       Web Searching
            |
            v
    Collect Search Results
            |
            v
     Process Information
            |
            v
    Groq LLM Analysis
            |
            v
   Generate Research Report
            |
            v
      Validate Output
            |
            v
      LangGraph END
            |
            v
    Streamlit Interface


## Example Research Topics
Try entering topics such as:

- Artificial Intelligence in the Education Sector
- Cybersecurity Challenges in India
- Future of Electric Vehicles
- Generative AI Applications in Healthcare
- Emerging Trends in Cloud Computing

## Handling API and Search Limitations
The application depends on external search services and the Groq API. Consequently, results may be affected by internet connectivity, API availability, and provider usage limits.
Error handling and fallback mechanisms help the workflow handle individual search failures without unnecessarily interrupting the entire research process.

## Project Objective
This project demonstrates how Generative AI and workflow orchestration can be combined to build an automated research system. It explores the practical use of LLMs, web search integration, information processing, and multi-step AI workflows in a real-world application.
