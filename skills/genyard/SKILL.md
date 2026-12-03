---
name: genyard
description: Use Genyard, through the `geny` CLI, for each task that generates an image, a video, or speech.
---

# Genyard

`geny --help` gives each command, each term, and each exit code.

Each step of this skill is one `geny` command, alone in its call. Your first call is `geny whoami`. `geny` reads each input file from its path, so do not examine the files with another tool. If your harness refuses a call, do not stop: continue with the next `geny` step. If you cannot sign in, stop and tell the person. Do not make the file another way.

- If the shell does not find `geny`, do the section Install of [`references/setup.md`](references/setup.md), then continue here.
- If `geny` ends with exit code 8, or refuses a command or a flag of this skill as incorrect usage, do the section Upgrade of [`references/setup.md`](references/setup.md), then continue here.

## Sign in

`geny whoami` shows the session. Exit code 0: go to Document. Exit code 2: sign in.

Sign in: run `geny login` yourself, in the background. It prints a URL and a code. Give them to the person in a message, then wait until the command ends.

Each run of `geny login` has a new code. If it ends with no session, run it one more time, then stop and tell the person.

An API key is a secret. It stays in `GENYARD_API_KEY`: do not print it, do not write it to a file, and do not put it in a command.

## Organization

When the person names an Organization, run `geny org list` and find its ID. If it is not the active one, run `geny org use <organization-id>`. This changes the Organization for each `geny` process on this computer, so do it only when the person asks. If the list does not have the name, or has it two times, show the list to the person and ask.

## Document

`geny models` shows each Model with its Job type, its Inputs, and its output. `geny models <model>` shows all the Inputs, the Settings, and the rules of a Model. They need no sign-in. If the person names a Model, find its Model string in `geny models`, run `geny models <model>`, and use the entry whose Job type agrees with the task. If the person names no Model, examine the Models of `geny models` in their order. For each Model whose Job type, Inputs, and output agree with the task, run `geny models <model>`. Use the first Model whose rules and Settings also agree with the task.

- One Job makes the result: use a Single. `geny single --help` gives its commands.
- Two or more Jobs make the result, and the output of one is the input of the next: use a Canvas. `geny canvas --help` gives its commands. Start from the Template that has the Job nodes of the task: `geny template list`, then `geny template get <template-id>`. If no Template has them, write a new Canvas document.

Put each value of the task in the document. Put a file in an input of a Single with `geny single upload <single-id> <file> --input <input>`. The document is ready when step 1 of Generate ends with exit code 0.

Work on a Single or a Canvas that you made in this session, or on one that the person names. The lists show the documents of each Member of the Organization. `geny single list --job-type video` lists only the video Singles. Give the Job type of the task to `--job-type`. `geny single counts` gives the number of Singles of each Job type. Delete a document of this session only when it has no generation and you do not use it. Add `--force` to the delete only when the person tells you to delete a document that has a generation. Then tell the person the purge time that `geny` prints. Until that time, `geny single restore <single-id>` or `geny canvas restore <canvas-id>` gives the document back.

## Generate

Each generate starts new Jobs, and each Job uses GPU time. Run it one time for each result that the person asked for.

1. Check: `geny single generate <single-id> --dry-run`. It starts nothing. Exit code 3: correct what the message names, and check again.
2. Start: `geny single generate <single-id> --detach`. It prints the Chain ID.
3. Wait: `geny chain watch <chain-id> --timeout 90`. Keep `--timeout` below the time limit of one command of your harness. Exit code 5: the Chain continues, run the same wait again. A Job can stay `queued` for many minutes while a GPU starts. The wait is complete when it ends with exit code 0, 4, or 6.
4. Download: `geny chain show <chain-id>` gives each Job ID. `geny job download <job-id> -o <path>` writes the file. Use the path that the person named, or the working directory. The task is complete when the file is on disk and the person has its path.

A Canvas uses the same steps with `geny canvas generate <canvas-id> <node-id>`.

No Chain ID after a generate: `geny single show <single-id>` lists each Variant. One that is `queued` or `running` is your generate, and `geny job show <job-id>` gives its Chain ID.

Exit code 4: the engine made its own retries. Generate again only after you changed what the error names. If it names nothing that you can change, give the error code and the Job ID to the person.

Stop with `geny chain stop <chain-id>` when the person asks, or when you started a Chain that the person did not ask for. A long wait is normal and needs no stop. If you end before the Chain ends, give the Chain ID to the person and say that the work continues.
