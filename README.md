# Nova — software-development tutor chat (chatflow)

An Angular chat app where **Nova** teaches programming concepts with runnable,
syntax-highlighted code examples — plus a guided IDesign tutorial, offline math
evaluation, and per-topic learning materials.

**Live demo:** https://dominic-atari.github.io/novaai/

> **About this demo:** Nova's free-form conversational answers are powered by a
> local **Ollama** LLM through a small server proxy (`/api/nova`). This static
> GitHub Pages build has **no backend**, so Nova falls back to its built-in
> **curated knowledge base**. It still responds offline — try:
> - a concept: *"what is a string in C#?"*, *"explain async in TypeScript"*
> - arithmetic: *"12 * (4 + 7)"*
> - a greeting, or the **IDesign tutorial** chip
>
> Full open-ended LLM chat needs the Ollama backend running (`ollama serve`).

A Nile Tech Solutions demo build.

## Tech
- Angular (standalone components, signals), prerendered for static hosting
- Curated programming knowledge base + math engine (offline fallback)
- Optional Ollama LLM backend via an Express `/api/nova` proxy
- Static hosting on GitHub Pages
