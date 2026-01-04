# Wiki: Automated ITSM Governance & Compliance Validation

## Overview
This repository provides a modular RAG (Retrieval-Augmented Generation) pipeline designed to automate the cross-referencing of ITSM documentation against regulatory standards (e.g., ISO-27001). The goal is to move from manual document reviews to automated, continuous compliance validation.

## The Problem: Manual Toil
In high-compliance environments, ensuring that every operational document matches the required standards is a massive time sink. Manual audits are:
* **Slow:** Consuming up to 40+ man-hours per month.
* **Inconsistent:** Prone to human oversight and interpretation errors.
* **Lagging:** Documentation is often outdated the moment it's finalized.

## The Solution: Automated Logic
This system treats documentation as data. By vectorizing the ITSM knowledge base, we can perform semantic validation in seconds rather than hours.

## Key Capabilities
* **Dynamic Ingestion:** Automated data fetching via ClickUp API (`ingest_to_vector_db.py`).
* **Semantic Search:** Leveraging FAISS (Vector DB) and custom embeddings for context-aware validation.
* **Modular Pipeline:** Decoupled architecture (Ingest -> Embed -> Query) allows for independent scaling and easy updates to the underlying LLM or database.
* **CI/CD Integrated:** Automated testing and environment validation via GitHub Actions.

## Quality Assurance & Validation Logic
I built an automated AI-powered ITSM compliance tool. At its core, there’s an orchestrator that validates operational processes against industry standards. 

To ensure high delivery quality, I implemented a **Full Stack CI pipeline** that automatically tests both the Django backend and the automation logic on every commit. You can see the live 'passing' status directly from my GitHub, which proves the entire pipeline is fully operational.

## Technical Stack & Architecture
The system is built with a "Platform Engineering" mindset, ensuring that the infrastructure is auditable and reproducible.
* **Backend:** Python-based modular scripts.
* **Vector Store:** FAISS for high-performance similarity search.
* **Automation:** GitHub Workflows for operational reliability and environment health checks.
* **Standards:** Designed for ISO-27001 cross-referencing.

## Engineering Notes
This is not a standalone chatbot; it is a **governance tool**.
* **Environment Management:** Uses a strict `.env` pattern for secrets and API management.
* **Decoupling:** Logic is separated so the ingestion layer can be swapped for Jira, Confluence, or SharePoint without rewriting the query engine.
* **Auditability:** Every step of the pipeline is log-ready and traceable, meeting the requirements of high-compliance organizations.

## Quick Start Guide: Deployment & Setup

### 1. Environment Preparation
The system requires Python 3.9+ and a dedicated virtual environment.

```bash
# Clone the repository
git clone [https://github.com/JonSil89/AI-Powered-ITSM-Documentation-Building](https://github.com/JonSil89/AI-Powered-ITSM-Documentation-Building)
cd AI-Powered-ITSM-Documentation-Building

# Setup virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt