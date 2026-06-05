📘 College Admission Agent (RAG-Based AI System)
📌 Project Title

AI-Powered College Admission Assistant using RAG and IBM Granite Models

📚 Domain of the Project

Education Technology (EdTech) + Agentic AI + Retrieval-Augmented Generation (RAG)

🎯 Problem Statement

Problem Statement No. 4 – College Admission Agent (RAG Based)

A College Admission Agent powered by Retrieval-Augmented Generation (RAG) that streamlines the student admission process.

It retrieves and summarizes admission policies, eligibility criteria, course details, fee structure, and FAQs from institutional databases and official sources.

Prospective students can interact using natural language queries and receive accurate, real-time responses instantly.

The system reduces manual admission inquiries, improves transparency, and enhances user experience by providing structured, intelligent guidance for admissions.

💡 Proposed Solution

The proposed solution is an AI-powered College Admission Agent built using LangFlow, IBM watsonx.ai, and IBM Granite models with a RAG-based architecture.

The system enables students to ask natural language questions such as:

“What are the eligibility criteria for Computer Science?”
“What is the fee structure for engineering courses?”
“What are the admission deadlines?”

The agent retrieves relevant information from institutional documents, PDFs, and FAQs, then uses IBM Granite models to generate accurate, context-aware responses.

🔹 Key Components:
RAG Pipeline for retrieving admission-related documents
Vector Database (FAISS/Chroma) for semantic search
IBM Granite LLM for response generation
LangFlow orchestration for multi-step agent workflow
Document ingestion system for college PDFs and policies
🧠 Role of Agentic AI in the Solution

Agentic AI enables the system to act as an autonomous admission assistant rather than a simple chatbot.

Key Roles:
Breaks down user queries into subtasks (eligibility, fees, deadlines)
Retrieves relevant admission documents using RAG
Generates structured and contextual responses
Maintains conversation memory for follow-up queries
Coordinates multiple sub-agents (FAQ agent, fee agent, course agent)

This makes the system interactive, intelligent, and decision-oriented, similar to a virtual admission counselor.

⚙️ Technology Used
🔧 Platforms
IBM Cloud Lite Services
IBM watsonx.ai
LangFlow (Workflow orchestration)
🤖 AI Models
IBM Granite-4.0-8B-Instruct (primary LLM)
🔍 RAG Stack
Retrieval-Augmented Generation (RAG)
FAISS / Chroma Vector Database
PDF / Document embedding system
🧰 Tech Stack (Mandatory Requirement Met)

This project uses:

✅ LangFlow + IBM watsonx.ai + Granite Models
🔗 LangFlow Components Used
Chat Input Interface
Accepts student queries (text input)
IBM watsonx AI Agent Node
Processes queries using IBM Granite models
IBM Granite Model
granite-4.0-8b-instruct for reasoning and response generation
Chat Output Node
Displays admission-related answers
File Loader Component
Loads admission PDFs, brochures, and FAQs
Vector Store (FAISS/Chroma)
Stores embeddings for semantic search
Retrieval Node (RAG Retriever)
Fetches relevant admission documents before generation
⭐ Novelty and Uniqueness
🧠 Agentic AI Architecture – multiple intelligent components working together
📄 RAG-based factual accuracy – responses grounded in real admission data
🎯 Student-focused personalization – course-wise guidance
⚡ Real-time query handling – instant admission answers
🔍 Semantic search over documents instead of keyword matching
🏫 University-ready system – scalable for real admission portals
🤖 IBM Granite-powered reasoning – high-quality responses
🚀 Key Features
Admission eligibility checker
Fee structure explanation
Course recommendation support
Deadline and schedule guidance
FAQ-based instant answering
PDF-based institutional knowledge assistant
📁 Project Structure
college-admission-agent-rag/
│
├── app.json
├── README.md
├── admission_data.pdf
├── project_presentation.pptx
├── requirements.txt
│
├── langflow_flow.json
├── src/
│   ├── ingestion.py
│   ├── retriever.py
│   ├── agent.py
│
└── vector_db/
    └── faiss_index/
🔗 GitHub Repository
https://github.com/your-username/college-admission-agent-rag
🧪 Future Improvements
Voice-based admission assistant
Multilingual support (Tamil, Hindi, etc.)
WhatsApp chatbot integration
Live college API integration
👨‍💻 Developer

Ashwin T – Computer Science Engineering Student
