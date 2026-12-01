# Contributing

Thanks for your interest in contributing to Agentic Personal Assistant.

## Getting Started

1. Fork the repository and clone your fork.
2. Install dependencies:
   ```bash
   npm run install:all
   ```
3. Create `server/.env` from `server/.env.example` and fill in required values.
4. Start the app:
   ```bash
   npm run dev
   ```

## Development Workflow

1. Create a branch for your change.
2. Keep changes focused and small.
3. Run lint/format checks before opening a PR:
   ```bash
   npm run lint
   ```
4. Update documentation when behavior, setup, or APIs change.

## Pull Request Guidelines

- Describe the problem and the solution clearly.
- Include screenshots or short recordings for UI changes.
- Note any env var, migration, or setup changes.
- Mention how you tested the change.

## Reporting Issues

When reporting a bug, include:

- What you expected vs. what happened
- Steps to reproduce
- Logs/error messages (redact secrets)
- OS, Node.js version, and relevant package versions

## Code Style

- Follow existing project patterns and naming.
- Prefer clear, maintainable code over clever abstractions.
- Do not commit secrets or `.env` files.