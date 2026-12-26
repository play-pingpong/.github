# Contributing to PingPong

Thank you for your interest in PingPong. Bug reports, ideas, documentation and code are all welcome. This guide applies to every repository of the organization, unless a repository has its own.

## Reporting a bug

Open an issue in the repository of the tool that is affected:

| Tool | Repository |
|---|---|
| Web app, `@pingpong-js/core` | [pingpong-pwa](https://github.com/play-pingpong/pingpong-pwa/issues) |
| Browser extension | [pingpong-extension](https://github.com/play-pingpong/pingpong-extension/issues) |
| Command line in Rust | [pingpong-cli](https://github.com/play-pingpong/pingpong-cli/issues) |
| `@pingpong-js/fetch`, its plugins and `@pingpong-js/cli` | [pingpong-js](https://github.com/play-pingpong/pingpong-js/issues) |
| Project format | [pingpong-format](https://github.com/play-pingpong/pingpong-format/issues) |

Please include:

- what you did, what you expected and what happened instead
- the version of the tool, and of your browser, Node or operating system
- a request that shows the problem, if possible against a public API such as [LeMock](https://www.lemock.dev)

Remove passwords, tokens and other secrets first. They can also be part of a URL.

Security problems don't belong in a public issue. See the [security policy](SECURITY.md).

## Suggesting a feature

Describe the problem you want to solve before the solution you have in mind. Features that change how projects are written or run start in [pingpong-format](https://github.com/play-pingpong/pingpong-format), because every tool has to follow them.

## Contributing code

1. For anything larger than a small fix, open an issue first, so that nobody works on something that doesn't fit.
2. Fork the repository and create a branch from `trunk`, our main branch.
3. Make the change. The file `DEVELOPMENT.md` in each repository explains how to set it up, how it is structured and how to run the tests.
4. Add a test that fails without your change. For user-facing changes, add a line to the changelog if the repository has one.
5. Open a pull request against `trunk`. Say what changes for users and how you tested it. All checks have to pass before it is merged.

Keep pull requests small and about one thing. Match the style of the code around your change, and use a dependency only when it saves more than it costs.

## Working together

Be respectful and assume good intentions. Harassment, insults and publishing other people's private information are not accepted, and people who do it are excluded from the project. You can report such behavior to [support@playpingpong.app](mailto:support@playpingpong.app).

## License

By contributing, you agree that your contribution is licensed under the MIT license.
