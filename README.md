# Thought Mirror: AI Journaling Companion for Cognitive Distortion Reflection

Thought Mirror is an AI-powered journaling companion that helps users recognize cognitive distortions in their writing and reflect on them with calmer, more constructive prompts. It is designed to support self-awareness by turning free-form journal entries into structured reflection without feeling clinical or judgmental.

## Why I built it

A lot of journaling tools stop at note-taking. Thought Mirror goes further by helping users understand *how* they are thinking, not just *what* they are writing. The goal is to make reflection more actionable by identifying harmful thought patterns early and guiding users toward healthier reframing.

This project was originally developed during a hackathon and later adapted into my own portfolio project with a stronger focus on applied AI, retrieval, and full-stack product design.

## What it does

- Detects cognitive distortions in journal entries
- Classifies distorted thinking patterns in real time
- Generates therapist-inspired reflective prompts
- Helps users reframe negative thoughts more constructively
- Tracks journaling activity over time through a calendar-based interface
- Stores user data securely with authentication and cloud persistence

## How it works

Thought Mirror uses a two-stage AI workflow:

### 1. Distortion Identification
A fine-tuned Gemini 2.0 Flash model is used to classify cognitive distortions from journal text. The model was trained on clinician-annotated examples to improve detection quality for patterns such as catastrophizing, black-and-white thinking, overgeneralization, and similar distortions.

### 2. Reflective Prompt Generation
Once a distortion is identified, a retrieval-augmented generation pipeline retrieves relevant therapist-style examples from a curated knowledge base and uses Gemini to generate reflective prompts. This keeps the response more grounded and less generic than a plain LLM completion.

## Technical highlights

- Full-stack application with a modern frontend and backend split
- Real-time journal analysis workflow
- Fine-tuned distortion classification model
- RAG pipeline for context-grounded reflection prompts
- Firebase authentication and persistence
- Interactive calendar for emotional and journaling pattern tracking

## Tech stack

### Frontend
- Next.js
- React
- TypeScript
- CSS

### Backend
- Python
- FastAPI

### AI / ML
- Google Gemini
- LangChain
- Retrieval-Augmented Generation
- Fine-tuned distortion classification workflow

### Database / Auth
- Firebase
- Firestore

## Repository structure

```bash
thoughtmirror/
├── frontend/              # Next.js frontend
├── backend/               # FastAPI backend
├── requirements.txt       # Python dependencies
├── package.json           # Frontend dependencies
└── README.md
