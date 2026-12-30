# Logic Prototype

Use this path to explore business logic, state transitions, or data shape.

## Process
1. State the question and initial assumptions visibly in the demo.
2. Isolate the core logic in a portable pure module: reducer, state machine, pure functions, or a small stateful module with a clear interface.
3. Build a single self-contained HTML/CSS/JS demo where practical. No framework, bundler, server, or real backend by default.
4. Use domain language in labels. Show the complete relevant state after every action.
5. Provide free-play actions and guided scenarios for the happy path, difficult edge cases, and invalid transitions.
6. Capture the verdict and validated logic. Do not ship the throwaway HTML shell as production code.

## Anti-patterns
- Connecting to real databases or payment rails.
- Mixing DOM event handling into the core logic.
- Generalizing beyond the question.
- Adding production abstractions or treating a prototype as a tested release artifact.
