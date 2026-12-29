<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.png">
    <img alt="Octomerge: a shared workspace for your team's coding agents." src=".github/assets/banner-light.png" width="100%">
  </picture>
</p>

Octomerge is a shared workspace for your team's coding agents. Read the chat behind a pull request, or let a teammate prompt in yours. Your agents run on the computers you connect, signed in as you, and you answer them from your phone.

This repository holds Octomerge's user manual and its public issue tracker.

- **Use Octomerge:** [octomerge.dev](https://octomerge.dev)
- **Download the desktop app:** [octomerge.dev/download](https://octomerge.dev/download)
- **Read the manual:** [docs.octomerge.dev](https://docs.octomerge.dev)
- **Join the community:** [Discord](https://octomerge.dev/discord): get help, see what others build with their agents, and share yours
- **Report a problem:** [open an issue](https://github.com/octomergehq/octomerge/issues/new/choose)

## Report a problem

Found a bug in Octomerge, or a mistake in the manual? Search the [open issues](https://github.com/octomergehq/octomerge/issues) first: if someone has reported it, add what you see there. Otherwise [open an issue](https://github.com/octomergehq/octomerge/issues/new/choose) and choose **Bug report**. A good report says:

- what you did, what you expected and what happened instead;
- where it happened: the app, an agent's conversation, one of the command-line tools (`otti`, `otti-worker`, `otti-browser`, `otti-macos-vm`) or the manual;
- the versions involved (`otti --version`; a worker's version is in **Settings → Workers**), your operating system and, for the app, your browser.

Issues are public. Leave out secrets, tokens, private repository contents and anything else you wouldn't post publicly.

- **A question about using Octomerge:** ask the [community on Discord](https://octomerge.dev/discord).
- **An idea or a missing feature:** open a [feature request](https://github.com/octomergehq/octomerge/issues/new?template=feature_request.yml).
- **A security vulnerability:** don't open an issue. Email [contact@octomerge.dev](mailto:contact@octomerge.dev) ([SECURITY.md](SECURITY.md)).
- **Plans, teams and Enterprise:** use the [contact form](https://octomerge.dev/contact).

## The manual

[`docs/`](docs) is the manual, in [Mintlify](https://mintlify.com)'s format: `docs/docs.json` sets its navigation, and each page is an MDX file. docs.octomerge.dev is built from this repository's `main` branch, which describes the Octomerge that runs at octomerge.dev.

The manual is written by Octomerge's maintainers, who take pull requests only from collaborators. To point out a mistake or a gap in it, open an issue.

## Licence

The manual is licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0): you may share and adapt it, also commercially, if you credit Octomerge and link the licence. The name Octomerge, Otti and the Octomerge logos are Octomerge's trademarks and aren't covered by the licence.

© 2026 Octomerge
