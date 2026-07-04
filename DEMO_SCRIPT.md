# Vertex AI Operating System Demo Script

## 2-3 Minute Portfolio Script

Hello, my project is called Vertex AI Operating System.

It is a Flask-based AI dashboard that combines a local knowledge base, optional Groq AI, live data modules, voice controls, quizzes, and diagnostics into one operating-system style interface.

The first section is the AI command console. I can ask Vertex a question such as "Tell me about Mars" or "What is the AI status?" The app checks a local JSON knowledge base first, so it still works even without an external AI key.

If a Groq API key is configured, Vertex can use hosted AI for questions that are not covered locally. If the key is missing or the API is unavailable, the app returns a friendly fallback instead of breaking.

The dashboard also includes NASA Picture of the Day, ISS tracking, launch intelligence, planets, agencies, and a Stellarium-powered sky module. Each external feature has safe fallback behavior so the demo remains stable.

Vertex also includes voice input, text-to-speech, theme controls, presentation mode, and a quiz engine with categories, timers, review mode, achievements, leaderboard, and certificate output.

From an engineering point of view, this project demonstrates Flask routes, JSON APIs, environment variables, frontend fetch calls, localStorage, browser speech APIs, error handling, and deployment readiness.

In summary, Vertex AI Operating System is a compact but polished full-stack AI portfolio project.
