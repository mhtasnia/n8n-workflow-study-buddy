# n8n Study Buddy

A multi-agent study assistant built with n8n. Drop study material into a Google Drive folder, then ask questions in a chat window. An orchestrator agent decides whether to look the answer up in your notes or explain it like a tutor.

Built in five days (28 Jul – 1 Aug 2025) during the World Friends Korea IT volunteer programme. It was my first n8n project.

## How it works

| Workflow | What it does |
|---|---|
| `study_buddy.json` (orchestrator) | Gemini agent with Postgres chat memory. Receives chat messages through a webhook and calls the two specialist agents below as tools. |
| `retrieval-agent.json` | Answers from your own material: RAG over a Pinecone vector store (Gemini 2.5 Pro, Gemini embeddings). |
| `analyst-test-agent.json` | Analyst and tutor agent: explanations and practice-style answers, with its own memory. |
| `library-agent.json` | Ingestion: a Google Drive trigger picks up new files, splits them into chunks, embeds them and stores them in Pinecone. |

A small Django backend forwards chat messages to the n8n webhook, and a React (Vite) page provides the chat interface.

## Screenshots

<p align="center">
  <img src="assets/1.png" width="45%" alt="Orchestrator workflow"/>
  <img src="assets/2.png" width="45%" alt="Retrieval agent workflow"/>
  <img src="assets/3.png" width="45%" alt="Analyst-tutor agent workflow"/>
  <img src="assets/4.png" width="45%" alt="Library ingestion workflow"/>
  <img src="assets/5.png" width="45%" alt="Chat interface"/>
</p>

## Run it

1. Import the four files in `workflows/` into n8n and add your own Gemini, Pinecone, Postgres and Google Drive credentials.
2. Activate the orchestrator workflow and copy its webhook URL.
3. Backend: `cd backend && pip install -r requirements.txt`, put `WEB_HOOK_URL=<your webhook>` in `.env`, then `python manage.py runserver`.
4. Frontend: `cd frontend && npm install && npm run dev`.

## What I'd do next

Add an evaluation set of questions with known answers, show the source documents with each answer, and add a quiz-generation agent.
