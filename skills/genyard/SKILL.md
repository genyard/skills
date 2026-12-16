---
name: genyard
description: Use Genyard, through the `geny` CLI, for each task that generates an image, a video, or speech.
---

# Genyard

For generation, start with `geny whoami` (Sign in). Pass input paths directly to `geny`. Only `geny` checks or reads inputs. Deliver only Genyard Job output. If these steps fail, stop and tell the person. Never make a local substitute.

Run each `geny` command alone in its call. Never add a command to print the exit code. If the harness refuses a call, stop. Explain the call and its purpose. Do not work around the refusal.

`geny --help` lists commands, terms, and exit codes.

Use simple words with the person. Run each command yourself except the command with `--consent`. Only the person who pays can agree.

- To set up Genyard, or when `geny` is missing, ends with exit code 8, or refuses a command or flag of this skill as incorrect usage: do the matching section of [`references/setup.md`](references/setup.md), then continue here.
- If `geny` has no binary for this system, or you have no shell, do [`references/mcp.md`](references/mcp.md).
- For a task that this skill does not cover, read the index https://www.genyard.ai/docs/llms.txt, then one `.md` page that it lists. Skip `llms-full.txt`.

## Sign in

1. First run only `geny whoami`.
2. If it uses an API key or shows a Member without a sign-in request, go to Organization. If it asks you to sign in, run `geny login` in the background. Send the URL and code to the person immediately. Wait for it to end.
3. If it ends without a session, run `geny login` once more and send the new URL and code. If that fails, stop and tell the person. After sign-in, go to Organization.

Keep the API key in `GENYARD_API_KEY`. Never print it or put it in a file or command.

## Organization

When the person names an Organization, run `geny org list` and find its ID. If it is not the active one, run `geny org use <organization-id>`. It changes the Organization for each `geny` process on this computer, so do it only when the person asks. If the list does not have the name, or has it two times, show the list to the person and ask.

For a request about auto-recharge or a Saved card, follow [Credits](references/credits.md). For generation, go to Document.

## Document

`geny models` shows each Model with its Job type, its Inputs, and its output. `geny models <model>` shows all the Inputs, the Settings, and the rules of a Model. If the person names a Model, find its Model string in `geny models`, run `geny models <model>`, and use the entry whose Job type agrees with the task. If the person names no Model, use the first Model of `geny models` whose Job type, Inputs, output, rules, and Settings agree with the task.

- One Job makes the result: use a Single. `geny single --help` gives its commands.
- Two or more Jobs make the result, and the output of one is the input of the next: use a Canvas. `geny canvas --help` gives its commands. Start from the Template that has the Job nodes of the task: `geny template list`, then `geny template get <template-id>`. If no Template has them, write a new Canvas document.

Put each value of the task in the document. Put a file in an input of a Single with `geny single upload <single-id> <file> --input <input>`. The document is ready when step 1 of Generate ends with exit code 0.

Work on a Single or a Canvas that you made in this session, or on one that the person names. The lists show the documents of each Member of the Organization. Give the Job type of the task to `--job-type` of `geny single list`. Delete a document of this session only when it has no generation and you do not use it. Add `--force` to the delete only when the person tells you to delete a document that has a generation. Then tell the person the purge time. Until that time, `geny single restore <single-id>` or `geny canvas restore <canvas-id>` gives the document back.

## Generate

Each generate starts Jobs that use GPU time. Run it one time for each result that the person asked for.

1. Check: `geny single generate <single-id> --dry-run`. Exit code 3: correct what the message names, and check again. A `Price:` line: tell the person that line and the next line, then wait for agreement.
2. Start: `geny single generate <single-id> --detach`, with the `--price` of the check, if any. It prints the Chain ID.
3. Wait: `geny chain watch <chain-id> --timeout 90`. Keep `--timeout` below the command time limit of your harness. Exit code 5: the Chain continues, run it again. A Job can stay `queued` many minutes while a GPU starts. The wait is complete at exit code 0, 4, or 6.
4. Download: `geny chain show <chain-id>` gives each Job ID. `geny job download <job-id> -o <path>` writes the file. Use the path that the person named, or the working directory. The task is complete when the file is on disk and the person has its path.

For `insufficient_credits`, follow [Credits](references/credits.md). `price_changed`: do step 1 again.

A Canvas uses the same steps with `geny canvas generate <canvas-id> <node-id>`.

No Chain ID after a generate: `geny single show <single-id>` lists each Variant. The `queued` or `running` one is your generate: `geny job show <job-id>` gives its Chain ID.

Exit code 4: the engine made its own retries. Generate again only after you changed what the error names. If it names nothing that you can change, give the error code and the Job ID to the person.

Stop with `geny chain stop <chain-id>` when the person asks, or when you started a Chain that no person asked for. If you end before the Chain ends, give the Chain ID to the person and say that the work continues.
