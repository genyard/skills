# Credits

## When a command gives `insufficient_credits`

Use the first case that applies.

1. Auto-recharge is adding Credits (`charging`). Tell the person. Wait 1 minute. Run the same command one more time. If it fails, tell the person and stop. Do not start a Top-up.
2. Auto-recharge is paused (`paused`). Run `geny auto-recharge show`. Tell the person the cause and the next step. A Member with the Permission "Add Credits" can correct the problem. Stop. Do not start a Top-up.
3. Otherwise, run `geny wallet show` and tell the person the balance. If they want more Credits, ask for an amount in USD. Run `geny top-up start <usd>`, give the person the link, and stop.

## When the person asks about auto-recharge

Run `geny auto-recharge show`. Tell the person the state and the rule. Only a Member with the Permission "Add Credits" can change the rule or the Saved card.

- To save a card, run `geny card save`. Give the link to the person. Do not open it or ask for card details. When the person saves the card, run `geny card show <card-save-id>` with the ID from the first command. Continue only if the state is `saved`. Run `geny auto-recharge show` again. Tell the person if the rule paused.
- To turn on, change, or resume auto-recharge, ask for the threshold in Credits and the amount in USD. Run `geny auto-recharge on --threshold <credits> --amount <usd>`. At exit code 3 with an agreement, tell the person that nothing changed and that the next command can charge the card at once. Give the person the exact sentence and the full command. Tell the person to run the command only if they agree. Stop. Never run a command with `--consent`, even if the person agrees in chat.
- To turn off auto-recharge at the request of the person, run `geny auto-recharge off`. A charge that started can still complete.
- To remove the Saved card at the request of the person, first make sure that auto-recharge is off. If it is on or paused, ask the person to turn it off. When it is off, run `geny card remove`.
