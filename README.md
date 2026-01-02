# VectorShift Frontend Technical Assessment

This repository contains my submission for the **VectorShift Frontend Technical Assessment**.  
The project demonstrates a visual pipeline editor with frontend–backend integration and graph validation.

---

## 📌 Overview

The application allows users to visually create pipelines using draggable nodes, connect them to form workflows, and submit the pipeline to a backend service for validation.  
The backend analyzes the pipeline to determine the number of nodes, number of edges, and whether the pipeline forms a valid **Directed Acyclic Graph (DAG)**.

This project reflects patterns commonly used in **no-code / low-code platforms** and **AI workflow builders**.

---

## 🚀 Features

- Drag-and-drop pipeline editor
- Multiple node types:
  - Input Node
  - Text Node
  - LLM Node
  - Output Node
- Text node supports dynamic variables using `{{variable}}` syntax
- Centralized state management for nodes and edges
- Backend validation of pipeline structure
- DAG detection using graph traversal logic
- User-friendly alert displaying pipeline analysis results

---

## 🛠 Tech Stack

### Frontend
- React
- React Flow
- Zustand (state management)
- JavaScript

### Backend
- Python
- FastAPI
- Graph traversal logic (DAG validation)

---

---

## ▶️ How to Run the Project

### 1️⃣ Frontend

```bash
cd frontend
npm install
npm start
The frontend runs at:

http://localhost:3000


---
Backend
cd backend
python -m uvicorn main:app


The backend runs at:

http://127.0.0.1:8000


