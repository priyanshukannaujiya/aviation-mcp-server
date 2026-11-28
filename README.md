# Aviation MCP Server — Flight Delay Prediction and Explainable AI

An end-to-end aviation analytics and machine learning project that predicts potential flight delays and provides contextual explanations through an MCP-style tool orchestration layer. The application combines Python data preparation, a trained machine learning model, a FastAPI backend, a Streamlit interface, and AWS EC2 deployment.

## Project overview

Flight delays can be influenced by weather, airport congestion, schedules, and historical operating patterns. This project demonstrates a workflow that goes beyond a basic prediction by pairing a model output with supporting context from specialized analysis tools.

The system is organized into four stages:

1. **Data engineering:** Prepare historical flight data, handle missing values and duplicates, and engineer model features.
2. **Machine learning:** Load a trained model and generate a flight-delay prediction.
3. **MCP-style orchestration:** Route the prediction through tools for weather, airport congestion, and historical delay patterns.
4. **API and user interface:** Expose prediction and explanation functionality through FastAPI and a Streamlit application.

## Key features

- Historical flight data cleaning and preparation.
- Feature engineering for time, weather, and congestion-related inputs.
- Trained machine learning model for flight-delay prediction.
- Tool-based analysis for weather, airport congestion, and historical delay patterns.
- Human-readable explanations that provide context for model predictions.
- FastAPI backend that separates API endpoints from prediction and orchestration logic.
- Streamlit interface for interacting with the flight-delay analysis workflow.
- AWS EC2 deployment configuration for hosting the application.

## System architecture

```text
User
  |
  v
Streamlit application
  |
  v
FastAPI backend / MCP-style orchestration
  |
  +--> Flight delay prediction model
  +--> Weather analysis tool
  +--> Airport congestion analysis tool
  +--> Historical delay pattern tool
  |
  v
Prediction with contextual explanation
```

## Technology stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data engineering | pandas, NumPy |
| Machine learning | scikit-learn |
| Backend API | FastAPI, Uvicorn |
| Tool orchestration | Model Context Protocol (MCP)-style tools |
| Frontend | Streamlit |
| Cloud deployment | AWS EC2, Ubuntu, Elastic IP |

## Repository structure

```text
aviation-mcp-server/
├── app.py
├── mcp_server.py
├── model.pkl
├── requirements.txt
├── cleaned_flight_data.csv
├── notebooks/
│   └── 01_data_cleaning.ipynb
└── training/
    └── model.py
```

## Run locally

### Prerequisites

- Python 3.10+
- pip
- Git

### 1. Clone the repository

```bash
git clone https://github.com/priyanshukannaujiya/aviation-mcp-server.git
cd aviation-mcp-server
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the backend

```bash
uvicorn mcp_server:app --reload
```

### 5. Start the Streamlit application

In a second terminal:

```bash
streamlit run app.py
```

The backend API documentation is available at http://localhost:8000/docs when the local API is running. The Streamlit interface is available at the local URL printed by Streamlit.

## AWS EC2 deployment

The project includes deployment notes for running the FastAPI service on an Ubuntu EC2 instance. Configure security-group rules, the Python environment, and a process manager such as systemd according to your deployment requirements.

Never commit AWS access keys, private keys, or other credentials. Use IAM roles or secure environment configuration where possible.

## Example use cases

- Flight delay prediction demonstrations.
- Aviation data engineering and feature engineering practice.
- Explainable machine learning workflows.
- Tool orchestration with MCP concepts.
- FastAPI deployment and cloud-hosted Python applications.

## Relevant search topics

Flight delay prediction, aviation analytics, explainable AI, machine learning, MCP server, Model Context Protocol, FastAPI, Streamlit, Python data engineering, AWS EC2, flight delay analysis, airport congestion, weather impact analysis.

## Author

**Priyanshu Kannaujiya**  
GitHub: https://github.com/priyanshukannaujiya

## Repository

https://github.com/priyanshukannaujiya/aviation-mcp-server
