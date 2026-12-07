# Set up Genyard

This file installs `geny`, the Genyard CLI, upgrades it, and gives you the skill of the installed `geny`.

## Setup

Do this section when the person asks you to set up Genyard. Run each command yourself: the person only approves and signs in. Your messages give the person only what the person must do or approve, in simple words. Keep each path, shell file, `PATH` change, and exit code out of your messages, unless the person must act on it or asks for it: the person has no terminal step to do. The setup is complete when `geny org list` ends with exit code 0 and you told the person that Genyard is ready.

1. Run `geny --version`. If the shell does not find `geny`, do the section "Install".
2. Run `geny org list`. Genyard checks the sign-in or the API key.
   - Exit code 2, and the output tells you to run `geny login`: do the section "Sign-in choice".
   - Exit code 2, and the output says that an API key starts with `sk_`: tell the person to copy the key again, with no spaces, then to open the agent app again. Stop.
   - Exit code 8, or a different exit code 2: do the section "Upgrade", then do this step again.
   - A different exit code than 0: give the output to the person in simple words, and stop.
3. Tell the person that Genyard is ready, and give one example of a request, for example "Make an image of a red bicycle on a beach." This message has only these two parts.

## Sign-in choice

1. Ask the person, with your advice, for example:

   "How do you want me to connect to Genyard?
   1. Sign in with your browser. This is best when you work with me. When the sign-in ends, I give you a new link.
   2. An API key. This is best for work that runs when nobody is present. You select how long the key stays valid."

   Advise the browser, unless the work runs when nobody is present.
2. Browser: do the section "Sign in" of `SKILL.md`. When you give the sign-in URL, also tell the person that the URL goes on to the page of our sign-in service, on a different host. Then do step 2 of "Setup" again.
3. API key: give the person these steps, one at a time:
   1. Open https://studio.genyard.ai and sign in. Select **Settings** at the top, then **API keys**. The key works only for this Organization.
   2. Select **Create API key**. Type a name, and select an expiration. **Never** is best for work of many days. Then select **Create API key**. Copy the key: the Studio shows it only one time.
   3. Put the key in the variable `GENYARD_API_KEY` where your agent app runs. Then close the agent app and open it again.

   For step 3, tell the person where your agent app reads its variables. Tell the person to keep the key out of the chat, and to ask for the setup of Genyard again after that. Then stop: the app gets the key only when it starts.

## Install

Do this section when the shell does not find `geny`. The install is complete when `geny --version` prints a CLI version.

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

   Exit code `0` means that `geny` is installed. The first line of the output ends with the full path of `geny`. The other lines are for a person who types in a terminal. This file gives your next steps.
2. Run `geny --version`. If the shell does not find `geny`, use the full path in place of `geny` in each command, until the end of the task.
3. Do the section "Skill".
4. Tell the person: "Genyard is installed."

If the command of step 1 fails, its output gives the cause:

- The output says that `geny` has no binary for this system. Do [`mcp.md`](mcp.md) in place of this file.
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

1. Run `geny skill install`. It writes the skill that is inside the installed `geny`, with no download, and it prints each path with the result. If the command fails, continue, and give its output to the person in your report.
2. If the output says that the command wrote or replaced the skill, the text that you read before is of a different CLI version. Read `SKILL.md` again at a path of the output, and use it in place of the skill text that you read before. The rules of your harness and of the person stay in effect.

## Other install tasks

The README at https://github.com/genyard/cli holds these tasks: a different install directory, a given CLI version, and the removal of `geny`.
