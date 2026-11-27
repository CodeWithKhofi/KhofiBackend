# Learning Standards & Repository Conventions

This document defines how experiments and notes in KhofiBackend should be structured.

## 1. Learning standards

- Prefer understanding and explaining concepts over copying code.
- Start with a small, reproducible problem.
- Keep experiments focused; avoid mixing unrelated concepts in one lab.
- Record assumptions, environment details, commands, outputs, and observations.
- Distinguish verified results from hypotheses or planned work.
- Never commit credentials, tokens, private keys, production data, or personal information.

## 2. Suggested lab structure

Where appropriate, organize an individual lab like this:

```text
lab-name/
├── README.md          # Goal, concepts, setup, and findings
├── src/               # Minimal implementation
├── tests/             # Automated tests
├── requirements.txt   # Only when the lab needs Python dependencies
└── notes.md           # Optional deeper observations
```

Do not create every file mechanically. Use only what a lab needs.

## 3. Documentation checklist

A useful lab README should answer:

- **Problem:** What am I trying to understand or solve?
- **Concepts:** Which technical ideas are involved?
- **Setup:** What versions, services, and configuration are required?
- **Implementation:** What did I build, and why?
- **Verification:** How did I test or measure it?
- **Findings:** What did the results show?
- **Trade-offs:** What alternatives or limitations matter?
- **Security:** What could go wrong, and how should it be mitigated?
- **Next steps:** What remains to investigate?

## 4. Code quality

- Use clear names and small, purposeful functions.
- Follow PEP 8 for Python and use formatting/linting tools where appropriate.
- Keep configuration separate from application code.
- Prefer explicit error handling and predictable behavior.
- Add tests for important behavior and regression cases.
- Avoid adding dependencies without explaining their purpose.

## 5. Testing expectations

- Tests should be repeatable and independent.
- Include normal cases, invalid input, boundary conditions, and permission failures.
- Do not rely on production services or real user data.
- Use factories/fixtures for controlled test data.
- Mock external systems only when the test is specifically about the boundary to that system; do not mock away the behavior being tested.

## 6. Security expectations

- Use environment variables or a secret manager for secrets.
- Test authentication and authorization separately.
- Verify object-level permissions; being authenticated must not imply access to every record.
- Validate input on the server.
- Use parameterized ORM/database operations.
- Keep dependencies updated and review known vulnerabilities.
- Use intentionally vulnerable targets only in authorized, isolated labs.

## 7. Git conventions

Suggested commit prefixes:

- `docs:` documentation or learning notes
- `test:` tests and test infrastructure
- `feat:` new lab or implementation
- `fix:` bug fix
- `refactor:` code restructuring
- `ci:` continuous integration changes
- `chore:` maintenance

Keep commits focused and describe what changed.

## 8. Completion rule

A folder is not complete merely because code exists. A lab is ready to showcase when another developer can understand its purpose, reproduce it, run its tests, and see what was learned.
