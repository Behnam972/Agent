# Prototype Skill

A prototype is throwaway code that answers one explicit question. Choose the logic or UI path below based on the user's actual question.

- "Does this logic/state model work?" — read [LOGIC.md](LOGIC.md).
- "What should this look like?" — read [UI.md](UI.md).

If genuinely ambiguous, ask one focused question; otherwise state the assumption.

## Shared rules
1. Mark the artifact clearly as a prototype and keep it close to the feature it explores.
2. Make it trivial to run using the project's existing conventions.
3. Use in-memory/stubbed data by default. Never connect to production data or real payment rails.
4. Avoid production-level abstraction and polish; optimize for learning.
5. Surface relevant state and behavior clearly.
6. Capture the question, verdict, and validated decision. Promote only the validated decision into production code; keep exploratory artifacts out of the default branch unless the user explicitly chooses otherwise.

Prototype skill content adapted from Matt Pocock's skills repository, commit 558baad362af1352fb24c7998d758ba15ed8d581, under the MIT license. See LICENSE.
