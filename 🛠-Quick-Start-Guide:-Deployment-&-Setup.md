
This guide covers the steps to get the RAG pipeline running from scratch.

1. Environment Preparation
The system requires Python 3.9+ and a dedicated virtual environment to manage dependencies.

Bash

# Clone the repository
git clone https://github.com/JonSil89/AI-Powered-ITSM-Documentation-Building
cd AI-Powered-ITSM-Documentation-Building

# Setup virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
2. Configuration
Do not hardcode credentials. Copy the example environment file and populate it with your API keys (ClickUp, OpenAI/Local LLM, etc.).

Bash

cp env.example .env
# Edit .env with your specific API tokens and Workspace IDs
nano .env 
3. Initialize & Ingest
Before querying, the Vector Database must be initialized and populated with data from the ITSM source.

Bash

# Step A: Initialize the FAISS index
python vector_db_init.py

# Step B: Fetch data from ClickUp and generate embeddings
python ingest_to_vector_db.py
4. Running Validation Queries
Once the ingestion is complete, use the query engine to check for compliance or retrieve documentation.

Bash

# Run the query engine
python query_engine.py --query "Does the change management process meet ISO-27001 requirements?"
⚙️ Automated CI/CD
The project includes GitHub Actions for automated environment validation. On every push, the python-publish.yml and associated workflows ensure:

Linting: Code quality and PEP8 compliance.

Environment Integrity: Validation that all dependencies resolve correctly.

Security: Basic check for exposed secrets or misconfigurations.