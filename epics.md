# Epic: Tiny Hello API CLI

## Summary
Deliver a minimal, dependency-free Node.js command-line program that prints exactly `ok` and exits successfully after a single direct invocation.

## User Stories

This epic contains all user stories from `user_story.md`:

1. **User Story 1: Print the expected output** — Ensure `node index.js` prints exactly `ok`, with no additional output, and exits with status code `0`.
2. **User Story 2: Keep execution minimal and dependency-free** — Keep the implementation in a single `index.js` file without a framework and preferably without dependencies.
3. **User Story 3: Run as a one-shot CLI** — Support direct invocation with `node index.js`, terminate after printing `ok`, and require no `npm start` script.
