<!-- BEGIN:nextjs-agent-rules -->
# Agent Coding Standards & Instructions

This file contains instructions for LLMs and coding agents contributing to this project. Follow these rules strictly to ensure code quality, maintainability, and project consistency.

## General Principles
- **Read all project-specific guides in `/docs` and `node_modules/next/dist/docs/` before making changes.**
- **Do not assume Next.js defaults.** This project may diverge from standard Next.js conventions.
- **Heed all deprecation and migration notices.**

## Coding Standards
- Use clear, descriptive variable and function names. Avoid abbreviations unless widely accepted.
- Write modular, reusable code. Avoid duplication.
- All new code must include type annotations (TypeScript preferred).
- Use ES Modules (`import`/`export`) syntax.
- Prefer async/await over callbacks or `.then()` chaining.
- All API routes must validate input and handle errors gracefully.
- Use environment variables for secrets and configuration. Never hardcode secrets.
- Write pure functions where possible. Avoid side effects in utility code.

## File & Directory Structure
- Follow the custom file structure as defined in `/docs/structure.md`.
- Place new documentation in `/docs` as separate `.md` or `.markdown` files.
- Co-locate tests with implementation files using `.test.ts` or `.spec.ts` suffixes.

## Pull Request & Commit Guidelines
- Each commit must reference the related issue or feature.
- Write descriptive commit messages (present tense, imperative mood).
- Run all tests and linters before submitting code.

## Documentation
- Update or create relevant documentation for all new features or breaking changes.
- Use Markdown for all documentation files.

## Linting & Formatting
- Adhere to the project's ESLint and Prettier configurations.
- No unused variables, unreachable code, or console logs in committed code.

## Testing
- All new features and bug fixes must include tests.
- Use Jest and React Testing Library for frontend tests.
- Use supertest for API route tests.

## Security
- Sanitize all user input.
- Avoid introducing dependencies with known vulnerabilities.
- Review and minimize permissions for all third-party integrations.

## Agent Behavior
- Never overwrite or remove existing documentation unless explicitly instructed.
- If unsure, ask for clarification before proceeding.
- Always prefer explicitness and clarity over brevity.

<!-- END:nextjs-agent-rules -->
