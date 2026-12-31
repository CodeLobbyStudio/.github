# CodeLobby

**Live programming sessions in Java, for university labs, school classes and coding contests.**

One person opens a lobby and shares a code or a link. Everyone solves the same tasks in the browser, and CodeLobby compiles the code, runs the tests, grades the solutions and ranks them by speed.

**[codelobby.dev](https://codelobby.dev)** (the interface is in Polish)

## What it does

- **Lobbies instead of class lists.** Any account can open a lobby and becomes its **host**. Others join as **participants**. These are roles in one lobby, so there are no separate teacher and student accounts.
- **A Java editor in the browser.** Completion and error highlighting while you type, with nothing to install.
- **Tasks with tests.** The host adds a description, starter code, visible and hidden tests, and a reference solution.
- **Automatic grading.** Every submission is compiled and checked against the same tests.
- **Fair speed rankings.** Solutions are measured against the reference, and those too close to tell apart share a place. See [how speed is measured](https://codelobby.dev/jak-mierzymy-szybkosc) and [why the ranking is fair](https://codelobby.dev/dowod-uczciwosci) (both in Polish).
- **Isolation.** Submitted code is untrusted. It runs in a separate sandbox, never inside the main backend.

## Repositories

| Repository | What is inside | Built with |
| --- | --- | --- |
| [codelobby-web](https://github.com/CodeLobbyStudio/codelobby-web) | Browser app and the Java editor | React, TypeScript, Vite, Monaco |
| [codelobby-backend](https://github.com/CodeLobbyStudio/codelobby-backend) | Accounts, lobbies, tasks, grading, live events | Java 21, Spring Boot, PostgreSQL |
| [codelobby-runner](https://github.com/CodeLobbyStudio/codelobby-runner) | Compiling, testing and measuring submitted code | Java 21, Spring Boot, Judge0 |
| [codelobby-infra](https://github.com/CodeLobbyStudio/codelobby-infra) | Local database and server deployment | Docker Compose, Caddy |
| [codelobby-datascraper](https://github.com/CodeLobbyStudio/codelobby-datascraper) | Prototype that prepares draft tasks for review | Java 21, Maven |

## Contributing

Work starts from an Issue in the **CodeLobby Development** project. Branch names, pull requests and review are described in the [contribution guide](https://github.com/CodeLobbyStudio/.github/blob/main/CONTRIBUTING.md).
