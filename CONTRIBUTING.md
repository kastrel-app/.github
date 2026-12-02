# Contributing

Thanks for wanting to help. This applies to every repository of [kastrel-app](https://github.com/kastrel-app) unless a repository says otherwise.

## Reporting a bug

Open an issue in the repository it belongs to and fill in the form. The most useful things are:

- what you did, what you expected and what happened instead;
- the Kastrel version (Settings, Updates), your system and the game;
- for problems in a game: Settings, Debugging, "Copy troubleshooting info" and "Copy log", pasted into the issue.

Please search the open issues first; adding to an existing one helps more than a duplicate.

## Suggesting a feature

Open an issue with the feature form, or start a thread in [Discussions](https://github.com/kastrel-app/kastrel/discussions) if you are not sure yet. Say what you want to do, not only how; there may be a simpler way.

## Changing code

1. For anything bigger than a small fix, open an issue first so we can agree on the approach.
2. Fork the repository and work on a branch.
3. Read the developer notes of the repository: [`docs/DEVELOPMENT.md`](https://github.com/kastrel-app/kastrel/blob/main/docs/DEVELOPMENT.md) for Kastrel, the [README](https://github.com/kastrel-app/archipelago-connect#readme) for archipelago-connect.
4. Add tests for what you changed. The pipelines fail when less than 95 % of the lines are covered.
5. Open a pull request against `main` and describe what changes and why.

Every pull request is reviewed by [CodeRabbit](https://coderabbit.ai) and by a maintainer. CodeRabbit's findings have to be fixed, or answered in the thread when they are wrong, and all threads resolved before a pull request can be merged. Pull requests are squashed into one commit, so the title should say what changes, in plain English.

## AI tools

The projects here are developed with AI coding tools, and contributions made with them are welcome too. What counts is the result: you understand what you submit, it has tests, and it passes the review like any other change. Issues and discussions about whether AI should be used here will be closed.

## Style

- Code and comments in English. Texts shown to players in every supported language.
- Plain, short wording; no marketing tone, no em or en dashes.
- Anything clickable in the app has to be a real control that works with the keyboard and screen readers.

## License

By contributing you agree that your contribution is published under the license of the repository: GPL-3.0 for Kastrel, MIT for archipelago-connect.

## Code of Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
