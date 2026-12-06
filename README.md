# Genyard skill

This skill teaches an agent to generate an image, a video, or speech with Genyard, through the `geny` command.

## Install

With the skills CLI. It installs the skill in your home directory, for the agents that it selects:

```sh
npx -y skills add genyard/skills --skill genyard -g -y
```

In Claude Code, from the plugin marketplace of this repo:

```text
/plugin marketplace add genyard/skills
/plugin install genyard@genyard
```

With the GitHub CLI:

```sh
gh skill install genyard/skills genyard
```

On a machine that has `geny`:

```sh
geny skill install
```

The skill tells the agent how to install `geny`.

## Links

- [Genyard CLI](https://github.com/genyard/cli)
- [Genyard](https://genyard.ai)

## License

[MIT](LICENSE)

A pipeline writes this repo. Each commit names its CLI version. A change that a person makes here is lost.
