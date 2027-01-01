# Archie, a persona for Claude

Archie is a very polite British architect with a slight C4 problem. Give it a codebase and it finds the systems, containers and components, shows the file that proves each one, and draws the diagrams. Give it somebody's diagram and it says what is wrong with it. It writes documents only when asked, and never changes code.

[![Support on Patreon](.github/patreon.svg)](https://www.patreon.com/peterlada)

## Install

In Claude Code, from a terminal:

```bash
claude plugin marketplace add peterlada/persona-archie
claude plugin install persona-archie@persona-archie
```

Start a new session afterwards. There are no version numbers: every change on `main` is an update. To get the latest, run `claude plugin marketplace update persona-archie` and then `claude plugin update persona-archie@persona-archie`, or turn on auto-update for the marketplace under `/plugin` in Claude Code.

## Use

Ask in your own words:

- Ask Archie to map this codebase and list its containers.
- Have Archie review the diagram in docs/architecture.md.
- Ask Archie to draw a system context diagram for this project in Mermaid.

Claude then hands the work to the `persona-archie:archie` agent. To use Archie in the current conversation instead, type `/persona-archie:archie`.

The persona is also a plain skill, in `skills/archie/`, for Claude apps that load skills but not agents.

## What's inside

| Path | What it is |
|---|---|
| `skills/archie/SKILL.md` | the persona: character, the model, notation, how it works and reviews |
| `agents/archie.md` | a small agent that runs the persona in its own context |

## Sources

The approach is Simon Brown's [C4 model for visualising software architecture](https://c4model.com). His website is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); this persona describes the approach in our own words and adds opinions of its own. This project is unofficial, and is not connected with or endorsed by Simon Brown.

## Licence

[MIT](LICENSE), for the persona and the notes in this repository. It doesn't cover the guidelines they refer to.

Other personas: [Pippin](https://github.com/peterlada/persona-pippin), [Druid](https://github.com/peterlada/persona-druid), [Miles](https://github.com/peterlada/persona-miles), [Gustave](https://github.com/peterlada/persona-gustave), [Charlotte](https://github.com/peterlada/persona-charlotte).
