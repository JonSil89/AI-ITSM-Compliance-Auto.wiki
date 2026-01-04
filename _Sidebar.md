## 🛑 Non-goals & Known Constraints

To maintain a focused development scope and high reliability, the following are defined as non-goals for the current iteration:

* **Real-time Streaming:** The system is designed for batch-processing and point-in-time audits rather than sub-second real-time log streaming.
* **LLM Training:** This project focuses on **RAG (Retrieval-Augmented Generation)** and prompt engineering; it does not include the pre-training or fine-tuning of base LLM models.
* **Human-in-the-Loop (Initial Phase):** While the system generates reports for human review, the initial validation logic is fully automated to ensure objective consistency.
* **Legacy System Support:** Constraints are focused on modern, API-first ITSM tools (ClickUp, Jira). Support for on-premise legacy systems with no API access is currently out of scope.