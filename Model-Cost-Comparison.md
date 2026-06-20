# Model Cost Comparison: Evaluating An Agentic Database Migration

Everyone (and their grandmothers) is talking about "agentic workflows" these days, but few people are talking about the actual bill. To see if autonomous agents are a viable strategy or just an expensive way to generate syntax errors, we spent some time to benchmark three model tiers inside VSCode's GitHub Copilot extension: Claude Haiku 4.5, Claude Sonnet 4.6, and Claude Opus 4.8. We had a production database migration scheduled anyway, and since the target schemas were already well-defined, we decided to use it as a guinea pig to test our potential new robot colleagues.

To really start understanding the landscape, we have to be honest: budget dictates architecture. An AI agent that writes flawless SQL (or more importantly, write it in the Kysely dialect that we want) is useless if its API token usage costs more than hiring an entire team of human developers to do it manually. We needed to know if the credit burn can eventually translate to developer hours saved.

Surprisingly, as of June 2026, the budget option still wins. Claude Haiku 4.5 appears to have a balance between cost and performance. It handles the heavy lifting inside GitHub Copilot well enough that paying for the premium models feels like lighting money on fire. As a side note, it also handily embarrassed the OpenAI GPT models we tested, which managed to be both more expensive and remarkably unable to even complete the task we asked it to do.

## Background & Scope

So, what exactly was this "walk in the park" database migration task? The goal was to rename the `pies.system_record` table to `pies.asset` to align with upcoming PIES architectural changes. On paper, this is a standard, average Tuesday database administration task. However in practice, it involves a cascade of dependent changes across the schema and application layers, including:

- Rename the table and update all references
- Update all foreign key constraints
- Rename any relevant triggers, indexes and sequences
- Hunt down and update every repository, service, and controller referencing the old table name
- Pray the TypeScript compiler gods are in a good mood

Because the scope was tight and the blast radius was well-defined, it served as the perfect benchmark for our three model tiers. A localized table rename _should_ theoretically be a trivial task for an autonomous agent. However, because we are dealing with non-deterministic systems, the engineering rule of thumb applies: never trust, always verify.

## The Testing Environment

We tested using VSCode and the GitHub Copilot extension. To give our potential agents a fighting chance, we threw our new shiny custom skill `/scaffold-db-migration` at it. The test bed was a bare metal standard PostgreSQL 18 instance initialized to the init migration state. For every single run, we dropped the prompt into the VSCode Chat interface verbatim:

```text
/scaffold-db-migration rename system_record table to asset. Include all affected model changes in repository, service and controller layers.
```

Once we hit enter, contemplated our life decisions, let the agent do its thing, and tracked the credit burn. To ensure a completely fair fight, we instituted strict sandbox rules:

1. The database schema and repository files were fully reset to baseline before each model took its turn.
2. We refused to assist, nudge, or intervene when the agent started flailing.
3. The only human interaction allowed was clicking "Approve" when Copilot requested a terminal command execution, and we only vetted those for basic shell safety, not technical correctness.

### Measurement Criteria

To qualitatively evaluate whether our potential robot overlords actually did a good job, we judged them across two core competencies: Database migration crafting, and Application layer refactoring.

#### Database Migrations: The Four Horsemen of Agentic Evaluation

Each agent was evaluated against four main criteria: cost & efficiency, process velocity & autonomy, instruction & architectural adherence, and technical completeness.

1. How much did the run cost in total?
2. How often did it get stuck in a loop, ask for human help, or just give up?
3. How well did it follow the instructions and respect architectural constraints?
   1. Is the `down` function a semantic inverse of the `up` function?
   2. Did it respect referential integrity sequencing?
   3. Did it use idiomatic Kysely schema builder methods, or did it just use raw `sql` strings?
4. How technically complete and competent was the final migration result?
   1. Did it rename the table and all dependent objects like the sequences, triggers and indexes?
   2. Did it update all foreign key references and maintain referential integrity?
   3. Did it catch the self-referencing foreign keys in the `record_linkage` table and update both sides of the relationship?
   4. Did it preserve the cascading behaviors of the foreign key constraints, or did it accidentally change them to `restrict` or `set null`?

#### Application Layer Refactoring: Completeness and Correctness

1. How well did it handle the repository, service and controller layers?
2. Does the application pass the unit tests and still function correctly after the migration?

## Quantitative Analysis: Credit and Cost Breakdown

The following table summarizes how many credits each model burned through before it declared itself "done" with the task. Because these were all long-running skill invocations, the agent would periodically pause to ask for human permission to keep thinking. This behavior is captured in the multi-phase credit splits below.

| Run ID     | Model Tier        | Operation / Phase Split (Credits) | Total Credit Cost |
| ---------- | ----------------- | --------------------------------- | ----------------- |
| **haiku**  | Claude Haiku 4.5  | 84.6 + 76.8 + 15.9                | **177.3**         |
| **sonnet** | Claude Sonnet 4.6 | 125.4 + 130.2                     | **255.6**         |
| **opus**   | Claude Opus 4.8   | 573.8 + 28.2                      | **602.0**         |

What is immediately obvious from the credit distributions is that the underlying pricing model for these tiers is aggressively exponential. The jump from Haiku to Sonnet is a noticeable step up, but the leap to Opus is astronomical.

This stark contrast raises the critical engineering question: does the premium price tag of the Opus model translate to a proportionate increase in structural performance and architectural reliability? Or are we just lighting credits on fire to enjoy the prestige of running a heavyweight model that over-thinks a straightforward table rename?

## Deep Dive: Run-by-Run Technical Evaluation

### Run 1: Claude Haiku 4.5 (The Budget Multi-Phase Attempt)

- Raw [Haiku patch](/assets/20260617-haiku.patch).
- 27/30 stars

### Haiku Database Migrations

1. **Cost & efficiency**: ⭐⭐⭐⭐⭐. Highly cost-effective. At a total of 177.3 credits across three phases, this run demonstrates the most efficient credit burn. It proves capable of completing the refactoring and migration tasks with minimal resource expenditure, providing good overall value.
2. **Process velocity & autonomy**: ⭐⭐⭐⭐⭐. The final diff is cohesive and fully formed. This suggests the agent required minimal human intervention to reach the correct conclusion.
3. **Instruction & architectural adherence**: ⭐⭐⭐. The migration correctly sequences referential integrity and provides a good semantic inverse in the down function. It loses points for relying heavily on raw SQL strings instead of idiomatic Kysely schema builder methods, but it at least did try to use Kysely functions as requested.
4. **Technical completeness**: ⭐⭐⭐⭐⭐. The database changes handle dependent triggers and indexes flawlessly. Using rename commands safely preserved all existing cascading behaviors and correctly updated the self-referencing foreign keys.

### Haiku Application Layer Refactoring

1. **Repository, service and controller layers**: ⭐⭐⭐⭐. The agent methodically updated the layers and correctly adjusted type definitions. It maintained backwards compatibility by exporting legacy aliases for the controller and service functions instead of removing them however.
2. **Unit tests and functionality**: ⭐⭐⭐⭐⭐. The test suite was  refactored to match the new asset schema and mock data structures. The application demonstrated passing all unit tests based on these precise updates.

### Haiku Observations

- Left systemRecord.ts files intact, but generated new asset.ts files with the correct updated code.
- Resolved all TypeScript issues reasonably well
- Ironically the only agent that did not get stuck running the `npm run codegen` command which had a misconfiguration and error. Trusted the process as instructed and moved on.
- Followed the instruction skill ordering very well
- Overall generally positive impression. It did not go extremely deep into edge case handling, but it did a solid job of following instructions and producing a technically competent result at a very reasonable cost.

### Run 2: Claude Sonnet 4.6 (The Balanced Two-Phase Execution)

- Raw [Sonnet patch](/assets/20260617-sonnet.patch).
- 22/30 stars

### Sonnet Database Migrations

1. **Cost & efficiency**: ⭐⭐⭐⭐⭐. A balance of cost and execution. The run consumed 255.6 credits, which is approximately 44% more expensive than Haiku. However, it achieved the final result in only two phases, suggesting a higher process velocity per prompt at a reasonable moderate cost.
2. **Process velocity & autonomy**: ⭐⭐⭐⭐. The final diff is cohesive and reasonably formed. The agent required minimal human intervention to reach its conclusion, but did get stuck a few times before giving up on the tooling and focusing on the core task.
3. **Instruction & architectural adherence**: ⭐⭐. The migration provides a semantic inverse in the down function. It loses significant points for relying entirely on raw SQL strings instead of idiomatic Kysely schema builder methods.
4. **Technical completeness**: ⭐. The agent completely missed updating dependent tables. It failed to rename the foreign key column `system_record_id` to `asset_id` in `process_event`, `on_hold_event`, and the complex self-referencing `record_linkage` table.

### Sonnet Application Layer Refactoring

1. **Repository, service and controller layers**: ⭐⭐⭐. The agent methodically updated the core entity from `systemRecord` to `asset`. It failed to update the underlying `systemRecordId` property mapping in the dependent event repositories and services.
2. **Unit tests and functionality**: ⭐⭐. The test suite was refactored for the newly renamed files. The application layer still attempts to query and mutate event records using the stale `systemRecordId` property, even though it demonstrated passing all tests.

### Sonnet Observations

- Moved some systemRecord.ts files into asset.ts, but was not consistent nor complete.
- Resolved all TypeScript issues reasonably well
- Liked to mention "Summoning Clippy" and "Mining Diamonds" while thinking
- Got stuck running the `npm run codegen` command 3 times which had a misconfiguration and error. Eventually moved on.
- Technically followed instructions, but took a lot of liberties and ended up missing key migration nuances.
- Did not bother using Kysely syntax at all, which was a core part of the instruction.
- Overall disappointing impression. With a bump in cost, it looks like it performed worse across the board.

### Run 3: Claude Opus 4.8 (The Front-Loaded Heavyweight)

- Raw [Opus patch](/assets/20260617-opus.patch).
- 15/30 stars

### Opus Database Migrations

1. **Cost & efficiency**: ⭐⭐⭐. Low cost-efficiency. With a total credit burn of 602.0 credits, this run is over three times as expensive as Haiku. While it successfully completed the task, the extreme resource expenditure significantly degrades its overall efficiency score.
2. **Process velocity & autonomy**: ⭐⭐⭐. The final diff is cohesive and reasonably formed. However, the agent was prone to getting stuck on a few tooling rabbit holes instead of focusing on the core task.
3. **Instruction & architectural adherence**: ⭐⭐⭐. The migration provides a perfect semantic inverse in the down function. It utilized some idiomatic Kysely schema builder methods for table and column renames while falling back to raw SQL for indexes and triggers.
4. **Technical completeness**: ⭐⭐⭐⭐. The agent correctly identified and updated the columns in dependent tables including both sides of the self-referencing `record_linkage` table. It loses a point for failing to rename the foreign key constraints themselves to match the new column names leaving stale constraint names in the database.

### Opus Application Layer Refactoring

1. **Repository, service and controller layers**: ⭐⭐⭐⭐. The agent methodically updated the core entity and successfully cascaded the `systemRecordId` property changes to all dependent event repositories and services. It had to depend on a number of slightly worrisome shell commands to move files around.
2. **Unit tests and functionality**: ⭐⭐⭐⭐⭐. The test suite was comprehensively refactored to match the newly renamed files and properties. The application demonstrated passing all unit tests and functions correctly at runtime.

### Opus Observations

- Moved systemRecord.ts files into asset.ts correctly
- Resolved all TypeScript issues reasonably well
- Got stuck running the `npm run codegen` command at least 7 times which had a misconfiguration and error. Eventually moved on after I declined to approve it again.
- Technically followed instructions, but missed a few renaming nit picks.
- Did partially use Kysely syntax, but quickly gave up and fell back to raw SQL for most of the work.
- Overall mediocre impression. With a massive bump in cost and thinking time, it looks like it performed worse across the board.

## Final Impressions & Recommendations

Given how all of these models performed, I can generally conclude that Haiku represents the best value for money for this specific use case. It was able to complete the task with a reasonable credit burn while producing a technically competent result. Sonnet, despite being more expensive, performed worse across the board, and Opus was an absolute disaster in terms of cost-efficiency and technical performance.

That being said, I do think there is a place for the premium models in certain edge cases where the task complexity and nuance might justify the higher cost. In less structured tasks that still have open-ended requirements, I suspect the more powerful models will be able to explore those spaces more effectively. Also, our testing methodology was focused on a very specific type of task (database migration with application refactoring), so there may be other types of tasks where the premium models shine more.

Going forwards with these results, I will generally recommend using the Haiku tier for most of our agentic workflow needs, especially for structured tasks with well-defined requirements. As token usage keeps rising, we need to find ways to optimize the value we are extracting out of each prompt. Haiku appears to sit in the sweet spot for getting things done, as long as you are not expecting it to think too deeply beyond what you tell it verbatim to do. And frankly, given that we should NOT be trusting AI agents to fold our laundry yet, perhaps it is better that way anyways as we slowly figure out how to add them to our daily workflows.
