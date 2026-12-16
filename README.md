# my-ai-memory

| Job | When | What it does |
|---|---|---|
| Nightly Scout | Three times a day | Gets new AI tool posts from Hacker News, and Reddit when it answers. Saves one with its link to `long-term-memory.md`. Makes a paid call only if there is something new. |
| Weekly Review | Sundays | Summarises that week's findings into `project_updates.md`, then clears the list. Skips the paid call if there were none. |

**Free test:** Actions, Nightly Scout, Run workflow, leave "Test only" ticked.

## Fixes log

| Date | What broke | Root cause | Fix |
|---|---|---|---|
| 2026-12-16 | Every saved note said the AI could not browse the internet, and the weekly review paid to summarise that | The script asked the model to search Reddit but gave it no search tool. It saved any reply as a finding, so a refusal counted as success. | Posts are fetched first, for free. The model only chooses from real posts. Links come from the source. No findings means no paid call. |
