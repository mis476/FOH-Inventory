# Work orders from Anayas

System: **FOH Inventory** (WhimsiLand). Anayas owns this system's rules. He decides; he does not change code. The MIS does the work, with Claude. This file is how Anayas sends work.

## Who is who

- **Anayas** is the head: he gives the rules, answers the questions and is responsible for the systems.
- **The MIS** (mis@whimsilandindia.com) does the work, with Claude.
- **Prayas** is the technical advisor: Anayas or the MIS may ask him a technical question. The final rule is always Anayas's.

## Rules for Claude (read at the start of every session)

1. **Only Anayas adds or changes work orders**, directly or through his Claude.
2. **Explain first.** Before anything else, tell the MIS in plain words each OPEN work order below: what Anayas asked, why, and what you will do now. Keep it short.
3. **Then do them in order.** Start on the first OPEN work order, unless the MIS reports a floor problem that cannot wait. Do not skip ahead.
4. **How each work order is done:** read its spec in full; write the scenario tests first; one change per commit with the tests passing; README.md and CLAUDE.md updated in the same commit; merged to main the same day. Then change its status here to `DONE <date> <commit>`.
5. **Floor fixes are the MIS's to make.** Something broken, wrong data, a screen people cannot use, a request from the floor: the MIS may fix it without asking Anayas. Log each one under **Floor fixes** below (date, what, who asked, commit).
6. **New business rules wait for Anayas.** A change to how something is counted, to who sees or does what, to owners and due times, or to what counts as done is never decided by the MIS or Claude. Write it under **Waiting for Anayas** as a clear question (what is asked, the options, what you suggest) and carry on with other work. At the start of each session, act on every row that now has an answer.
7. **Work from main.** Do not leave work on side branches overnight.
8. **The WhimsiLand MIS Work Board** (https://claude.ai/artifact/6LqbvRFV3yTXAykxHqyMt8): every work order here also has a row on the board. Anayas's Claude adds the row when it writes the work order. The MIS gives his date, moves it, asks his questions and presses **Mark my done work** only on the board; his Claude only reads the board. Every morning at 8 Claude checks done work against this file and the commits: nothing done comes back open; done work is marked done from the day he pressed, and anything missing or wrong comes back as a new work order.

## Work orders

| # | Work order | Spec | Status |
| --- | --- | --- | --- |

## Floor fixes (the MIS logs each one here)

| Date | What was fixed | Who asked | Commit |
| --- | --- | --- | --- |

## Waiting for Anayas (new rules or questions the spec does not answer)

| Date | Question | Asked by | Anayas's answer |
| --- | --- | --- | --- |
