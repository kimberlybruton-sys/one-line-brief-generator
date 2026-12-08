# One-Line Brief Generator

- **Project ID:** p-145
- **Status:** Needs Migration (Claude-only API calls)
- **Live Demo:** Private / Local utility

## What it does
Walks through structured project questions to generate punchy, sellable one-line briefs and save favorite angles.

## How it works / Run locally
- **Stack:** Single-file HTML, CSS, and JavaScript
- **Run:** Currently requires migration off Claude Artifact APIs (`claude.use("sample")`, `claude.use("db")`, `claude.use("user")`) before generating briefs outside claude.ai

## Notes & Next Steps
- Open in Google Antigravity to replace `claude.use("sample")` with Gemini API and `claude.use("db")` with browser `localStorage`
