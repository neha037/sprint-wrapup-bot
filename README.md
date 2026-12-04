# Sprint wrap-up pilot

Generate a manual report for the configured board's latest closed sprint. The workflow analyses accessible Jira work across that sprint's projects, linked PRs and CI, and relevant discussions. Review the report in a test channel before adding recurring execution.

Source repository: [neha037/sprint-wrapup-bot](https://github.com/neha037/sprint-wrapup-bot). Manual entrypoint: [prompts/sprint-wrap-up-pilot.md](prompts/sprint-wrap-up-pilot.md).

## Public workflow and private inputs

The repository contains reusable [analysis rules](analysis-rules.md), a [report template](report-template.md), the manual playbook, and generic [configuration](config.json). These are pilot-v2 instructions for review; an automated collector/helper and live integration validation are still pending.

Supply these workflow inputs privately to the bot:

- `jiraSite`: the Jira site to use with its configured integration.
- `boardId`: the numeric team board ID.
- `sourceChannel`: the discussion channel to search.
- `outputChannel`: the permitted pilot destination.

These names are this workflow's input contract, not a claim about native Chai YAML fields. Put the values in an authorised manual request or have the Chai maintainers include the input block in the test task's private instructions. The bot uses its existing Jira, repository and Slack credentials.

[runtime.example.json](runtime.example.json) shows the input shape with empty values. It is not a working configuration. A missing or conflicting required input stops the run; values must not be guessed from repository history or another team's setup.

An ignored `runtime.local.json` can preserve a developer's values locally for the private handoff. It is not committed or sent to Chai automatically. A remote Chai run needs its own private input block; a file on a laptop is not a remote data source.

Keep real runtime inputs and generated evidence out of Git. Only generic workflow files belong in this repository.

## Select the latest closed sprint

On every new invocation, read all closed-sprint pages for the configured board. Jira can include sprints whose originating board is different; keep only candidates whose verified `originBoardId` matches the configured board.

Select the candidate with the latest actual `completeDate`, comparing parsed UTC instants. Sprint name, numeric ID, planned end date and page order do not establish recency. Numeric ID is only a deterministic tie-breaker when actual completion times are equal.

Fetch missing ownership or completion metadata before selecting. If the latest candidate cannot be established, or no matching closed sprint exists, return a diagnostic instead of reusing a cached ID or the active sprint. Record the chosen ID and selection time and keep that sprint fixed for the rest of the run.

## Connect the manual workflow

Provide the Chai maintainers with the readable repository URL, reviewed commit and entrypoint. Public workflow files must be loaded from the same commit. Supply the private input block separately and grant only the required source access and output-channel permission.

Check the test persona's audience before including private discussions. Keep existing production persona instructions, channel mappings and shared source profiles unchanged. File presence or a public repository alone does not register the workflow or grant access to internal systems.

After registration, a suitable request in the authorised test context is:

> Load the reviewed pilot-v2 playbook, rules and template, together with the private runtime inputs configured for this test task. Resolve the board's latest closed sprint now and generate a preview. Return the evidence and coverage checks. Do not publish the preview.

Review the selected sprint, fetched population, counts, source coverage and wording before requesting one test publication. An uncertain send outcome must be reconciled with the existing thread before retrying.

## Review cases and pilot acceptance

Exercise these cases without publishing fabricated findings:

- The newest closed sprint is on a later page; a higher-ID sprint closed earlier.
- A newer foreign-origin sprint appears in the board listing.
- Two owned sprints share a completion timestamp; an ownership or date field is missing; no eligible closed sprint exists.
- An issue was already Done before start, reopened during the sprint, or remained open after its PR merged.
- CI recovered before closure or first failed after closure.
- Several issues share a PR; discussion search is stale; a section has no supported findings.
- Jira pagination/history is incomplete; a linked PR/CI or discussion source is unavailable.

The preview must reconcile counts, retain all five sections and support every finding with evidence. Demonstrate a live read of each intended source type before calling the full integration validated. A partial-source report validates only sources actually exercised.

After the report is useful and accurate, discuss production access and a manual production run. Scheduling remains a later step.
