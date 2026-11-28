# Set up geny

`geny` is the Genyard CLI. This file installs `geny`, upgrades it, and gives you the skill of the installed `geny`. The setup is complete when `geny --version` prints a CLI version.

## Install

Do this section when the shell does not find `geny`.

1. Run the command for your shell.

   Linux or macOS:

   ```sh
   curl -fsSL https://genyard.ai/install.sh | sh
   ```

   Windows, in PowerShell:

   ```powershell
   irm https://genyard.ai/install.ps1 | iex
   ```

   Windows, in a different shell (Git Bash, `cmd`):

   ```sh
   powershell -NoProfile -Command "irm https://genyard.ai/install.ps1 | iex"
   ```

   Exit code `0` means that `geny` is installed. The first line of the output ends with the full path of `geny`.
2. Run `geny --version`. If the shell does not find `geny`, this shell has an old PATH: use the full path in place of `geny` in each command.
3. Do the section "Skill".
4. In your report to the person, say that you installed the Genyard CLI, and give the full path.

If the command of step 1 fails, its output gives the cause:

- The output says that `geny` has no binary for this system. No other install exists. Give the output to the person and stop.
- For each other cause, do what the output says and run the command again. A second run is safe. If the same failure comes back, give the full output to the person and stop.

## Upgrade

Do this section when one of these conditions occurs:

- `geny` ends with exit code `8`. The REST API refuses the installed CLI version, because it is too old.
- `geny` refuses a command or a flag of this skill as incorrect usage (exit code `2`). The skill and `geny` are then of different CLI versions.

Do this section one time for each refused command.

1. Run `geny upgrade`. Exit code `0` means that the installed `geny` is the newest CLI version. If the command fails, do steps 1 and 2 of "Install", with the rules for a failure of step 1: a new install also repairs an install.
2. Do the section "Skill".
3. Run the refused command again.

## Skill

Each CLI version of `geny` holds its own skill.

1. Run `geny skill install`. It writes the skill of the installed `geny`, and it prints each path with the result. If the command fails, continue, and give its output to the person in your report.
2. If the output says that the command wrote or replaced the skill, the text that you read before is of a different CLI version. Read `SKILL.md` again at a path of the output, and use that text from now on.

## Other install tasks

The README at https://github.com/genyard/cli holds these tasks: a different install directory, a given CLI version, and the removal of `geny`.
