#cSpell:ignore Agentic,groq,ipynb,dictionary,dictonary,venv,uvicorn,narendra,rossum
Project Title:

AI Question-Answer Helper — Agentic AI Project

Project Description:

This project implements a simple Agentic AI system that can:

Answer user questions

Use a dictionary-based search tool for factual queries

Maintain short-term thread memory using LangGraph

Provide reasoning → tool use → final answer

It is a beginner-friendly demonstration of how Agentic AI works using:

LLM reasoning

Tool calls

Memory

FastAPI backend

LangChain + LangGraph + Groq LLM

📂 Project Folder Structure
project/
│── agents/
│   ├── llm.py
│   ├── prompt.py
│   └── tools.py
│
│── graph.py
│── main.py
│── chatbot/
│     └── chatbot.ipynb
│
│── requirements.txt
│── .gitignore
│── README.md

How the Agent Works (Simple Explanation)
1️⃣ User asks a question

Example:

capital of india

2️⃣ LLM decides if question is factual

If yes → tool is called:

search_in_dictonary

3️⃣ Tool searches local dictionary

Example output:

capital of india is new delhi.

4️⃣ LLM receives tool result → Generates final answer
The capital of India is New Delhi.

5️⃣ Memory keeps conversation context

Handled by LangGraph with thread_id.

Technologies Used:
Component	Library / Tool
LLM	Groq — gpt-oss-20b
Agent Framework	LangChain
Graph Orchestration	LangGraph
Web API	FastAPI
Tooling	LangChain Tools
Deployment	Render
Local Memory	LangGraph MemorySaver
Environment Variables	python-dotenv
Setup & Installation
1. Clone Repository
git clone https://github.com/yuvraj648/new_qa_bot.git
cd new_qa_bot

2. Create Virtual Environment
python -m venv venv
venv\Scripts\activate     # For Windows

3. Install Requirements
pip install -r requirements.txt

4. Add .env File
groq_api_key=YOUR_KEY

Run the API Locally:
uvicorn main:app --reload


Visit:
👉 http://localhost:8000/chat

🔍 Sample API Tests
Test 1 — "capital of india"

Response (tool FOUND the answer):

tool_called: search_in_dictonary
tool_result: capital of india is new delhi.
final_answer: The capital of India is New Delhi.

Test 2 — "prime minister of india"

Tool fails → AI gives answer:

tool_called: search_in_dictonary
tool_result: No answer found in dictionary.
final_answer: Narendra Modi.

Tools Used
search_in_dictonary Tool

A simple Python dictionary lookup tool:

Local_Knowledge_Base = {
  "capital of india": "capital of india is new delhi.",
  "python creator": "python was created by guido van rossum.",
  "ai definition": "artificial intelligence..."
}

Agent Flow Diagram:

(Insert your LangGraph Mermaid PNG screenshot here)

Deployment (Render):
Start Command:
uvicorn main:app --host 0.0.0.0 --port $PORT


Live API works using your GitHub connected repository.

What I Have Learned

✔ How agentic reasoning works
✔ How LLM-tool calling pipeline functions
✔ How to build a LangGraph state machine
✔ How to store minimal memory
✔ How to deploy an AI API to cloud
✔ How tool calls improve agent accuracy

Conclusion

This project successfully demonstrates a clean, minimal Agentic AI Question-Answer Assistant using real-world components like LLMs, tools, memory, and deployment.
Perfect for academic submission ✔