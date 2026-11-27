# How I Learn and Build in KhofiBackend

This repository is where I work on backend development, mainly with Python and Django. I use it to practise, test ideas, solve problems, and keep track of what I am learning.

These are the standards I try to follow. They are not rules pretending that I already know everything. They are reminders of how I want to approach the work.

## 1. How I learn

- I want to understand what my code is doing, not just get something working by copying it.
- When I meet a new concept, I try to understand the problem it solves and why I would use it.
- I break bigger problems into smaller ones so I can see what is happening at each step.
- I experiment, make mistakes, debug, and write down what I learn.
- If I use documentation, tutorials, or AI tools, I still take responsibility for understanding and verifying the result.
- I separate what I have tested from what I think should work or plan to implement.
- I do not commit passwords, API keys, tokens, private keys, real user data, or other sensitive information.

I would rather have a small project I can explain properly than a large project I cannot defend in a technical discussion.

## 2. How I organize a lab

When a lab needs structure, I can use something like this:

```text
lab-name/
├── README.md          # What I am learning and what I found
├── src/               # The implementation
├── tests/             # Tests for the behaviour
├── requirements.txt   # Python dependencies, when needed
└── notes.md           # Extra explanations and observations
```

I do not have to create every file for every experiment. I keep the structure as simple as the work allows.

## 3. What I document

When I document a project or lab, I try to explain:

- **The problem:** What am I trying to build or understand?
- **The concepts:** What ideas do I need to understand first?
- **The setup:** What do I need to run it?
- **The implementation:** What did I build, and why did I choose that approach?
- **The verification:** How did I test that it works?
- **What I learned:** What made sense, what did not, and what surprised me?
- **The trade-offs:** What are the limitations, and what other approaches could I use?
- **The security:** What could go wrong, and how can I reduce that risk?
- **What's next:** What do I still need to practise or investigate?

I want my READMEs to help another developer follow my thinking, not just tell them which command to run.

## 4. How I approach backend code

- I use clear names and keep functions and methods focused.
- I follow Python conventions, including PEP 8, and use formatting or linting tools where they help.
- I keep secrets and environment-specific configuration out of the application code.
- I try to understand the request/response flow instead of treating Django or Django REST Framework as magic.
- I choose a view or API pattern because it fits the job, not simply because it is the quickest one to copy.
- I handle errors deliberately and aim for predictable API responses.
- I avoid unnecessary dependencies and try to explain why a dependency is there.
- I write tests for important behaviour instead of assuming that a successful manual run proves everything works.

## 5. How I test

I want tests to be repeatable and meaningful.

Where it makes sense, I check:

- The normal, expected flow.
- Invalid or missing input.
- Boundary cases.
- Unauthenticated requests.
- Authenticated users who do not have permission.
- Access to records that belong to another user.
- Errors from external services or other system boundaries.

I use controlled test data and fixtures where useful. I do not use real users' private data or depend on production services for ordinary tests.

When I mock something, I make sure I am testing the behaviour I intended to test rather than mocking away the important part.

## 6. Security is part of backend development

I do not want to treat security as something to think about only after an application is finished. As I build and learn, I try to pay attention to:

- Authentication and authorization as separate concerns.
- Object-level permissions: a logged-in user should not automatically be able to access every record.
- Server-side validation and safe handling of user input.
- Secure handling of secrets and environment variables.
- Safe database access through Django's ORM and parameterized operations.
- Dependency updates and known vulnerabilities.
- Error messages that do not expose sensitive implementation details.
- Testing only systems I own or have clear permission to assess.

My interest in application security connects directly to the backend systems I build. I want to understand how applications fail, how those weaknesses can be tested responsibly, and how to fix them.

## 7. How I use Git

I try to keep commits small enough to understand and give them messages that explain the change.

Some prefixes I use:

- `docs:` documentation and learning notes
- `test:` tests and test infrastructure
- `feat:` a new feature or lab
- `fix:` a bug fix
- `refactor:` code improvements without changing intended behaviour
- `ci:` continuous integration changes
- `chore:` maintenance

The goal is to make the history useful, not to follow a convention for its own sake.

## 8. When I consider a lab ready to share

Writing code is only part of finishing a lab.

Before I showcase one, I want to be able to explain what problem it addresses, walk through the important decisions, run it again, show how I tested it, and discuss what I learned and what still needs improvement.

I am documenting the journey as I grow as a Python/Django backend developer. I do not expect every experiment to be perfect. I do expect to understand the work I publish and to be honest about its current state.
