# User Stories: Tiny Hello API

## User Story 1: Print the expected output

**As a** user running the CLI,  
**I want** the Node.js program to print exactly `ok`,  
**So that** I can reliably confirm the tiny CLI completed its intended task.

### Acceptance Criteria

- Running `node index.js` prints exactly `ok`.
- The output contains no additional text, prompts, formatting, or trailing output.
- The process exits with status code `0`.

## User Story 2: Keep execution minimal and dependency-free

**As a** maintainer,  
**I want** the CLI to consist of a single `index.js` file with no framework and preferably zero dependencies,  
**So that** it remains simple to inspect, install, and run.

### Acceptance Criteria

- The implementation is contained in a single Node.js file named `index.js`.
- The CLI does not use a framework or start a long-running server.
- No `package.json` or dependency installation is required unless a dependency is deliberately added.

## User Story 3: Run as a one-shot CLI

**As a** developer integrating the CLI into a script or check,  
**I want** it to run once and terminate without `npm start`,  
**So that** it can be invoked directly and will not hang waiting for further work.

### Acceptance Criteria

- The CLI can be invoked directly with `node index.js`.
- The process terminates after printing `ok`.
- The project does not require an `npm start` script to execute the CLI.
