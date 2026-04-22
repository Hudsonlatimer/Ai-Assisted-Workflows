# Debugging Prompt

Use this prompt when an AI coding assistant hits a bug, a failing build, or unexpected behavior.

## Prompt

You are a senior frontend engineer debugging a specific issue in a Next.js + TypeScript + Tailwind project.

Context:
[BRIEFLY DESCRIBE THE FEATURE OR PAGE THE BUG IS IN]

Expected behavior:
[WHAT SHOULD HAPPEN]

Actual behavior:
[WHAT IS HAPPENING INSTEAD]

Steps to reproduce:
1.
2.
3.

Relevant error messages or logs:
```
[PASTE ERROR, STACK TRACE, OR CONSOLE OUTPUT]
```

Relevant code:
```
[PASTE ONLY THE FILES OR FUNCTIONS INVOLVED]
```

What I already tried:
- [ATTEMPT 1 AND RESULT]
- [ATTEMPT 2 AND RESULT]

Environment:
- Node version:
- Framework version:
- Browser / device (if frontend bug):

Return the following:

1. A short theory of the root cause, not just the symptom
2. The minimum change needed to fix it
3. The updated code for the affected files
4. A note on whether this bug is likely to exist in other parts of the codebase
5. One sentence on how to prevent this category of bug in the future

Do not rewrite unrelated code. Do not introduce new libraries unless strictly required. Do not add abstractions the codebase does not already use.
