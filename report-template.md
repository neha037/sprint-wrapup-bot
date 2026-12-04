# Sprint wrap-up report template

Rules version: pilot-v2.

Render this format using the [analysis rules](analysis-rules.md). Double-brace tokens are placeholders, not example findings. Replace every token before publishing. Validate the publication gate before rendering the normal report.

## Rendering conventions

- Use one parent message and five named sections in its thread.
- Preserve the exact section names below and the TEST label.
- Send the contents of the example blocks as messages, without code fences or the surrounding authoring notes.
- Use Slack-native links, for example `<https://example.atlassian.net/browse/DEMO-123|DEMO-123>`; the site and key here illustrate syntax, not a pilot finding. Use full issue keys.
- Label every finding Recorded fact, Interpretation, Recorded action or Suggested action.
- Use at most the configured five findings per non-action section, with a concise claim, evidence and any necessary qualification.
- Aim for a parent under 1,500 characters and replies under 2,500 characters. These are readability targets, not asserted platform limits. Split long replies at finding boundaries, repeat the section heading with “continued”, and keep the same parent thread.
- Keep documented follow-ups visible even if Action needs more than one reply. Keep suggested actions within the configured limit.
- Avoid automatic user or channel mentions in the pilot. Plain owner names are sufficient.
- Retain the complete evidence record for review; do not paste raw API responses, credentials or the full issue ledger into Slack.
- This is not a template to publish while its tokens or reviewer notes remain present.

## Parent message

```text
*TEST — {{SPRINT_NAME}} wrap-up*
Board: {{BOARD_NAME}} ({{BOARD_ID}})
Selection: latest closed | Sprint ID: {{SPRINT_ID}} | Selected: {{SELECTED_AT_UTC}}
Window: {{START_UTC}} → {{ACTUAL_CLOSE_UTC}}
Rules: pilot-v2 | Generated: {{GENERATED_UTC}}

Accessible issues returned for the closed sprint: {{TOTAL}}
Done at closure: {{DONE_AT_CLOSE}} | Open at closure: {{OPEN_AT_CLOSE}}
Newly completed during sprint: {{NEWLY_COMPLETED}}

{{ONE_OR_TWO_EVIDENCE_BACKED_SUMMARY_SENTENCES}}

Coverage: {{JIRA_COVERAGE}}; {{LINKED_PR_CI_COVERAGE}}; {{SLACK_COVERAGE}}.
{{COVERAGE_WARNING_IF_NEEDED}}
Five retrospective sections follow in this thread.
```

The summary must be supported by findings in the thread. Keep it neutral when no broad conclusion is justified. Do not report “all sources complete” for successful indexed Slack searches.

## Thread section 1

```text
*What went well*
• [{{FINDING_ID}}] [{{RECORDED_FACT_OR_INTERPRETATION}}] {{SUPPORTED_OUTCOME_OR_IMPROVEMENT}}
  Evidence: {{DIRECT_SOURCE_LINKS}}. {{NECESSARY_QUALIFICATION}}
```

Repeat the finding pattern as needed. If empty, use: “No qualifying positive outcome or improvement was documented in the collected evidence.”

## Thread section 2

```text
*What didn’t go well*
• [{{FINDING_ID}}] [{{RECORDED_FACT_OR_INTERPRETATION}}] {{DOCUMENTED_SETBACK_AND_EFFECT}}
  Evidence: {{DIRECT_SOURCE_LINKS}}. {{NECESSARY_QUALIFICATION}}
```

If empty, use: “No qualifying setback was documented in the collected evidence.” This does not mean the sprint had no setbacks.

## Thread section 3

```text
*Where are you stuck / confused? Challenges / Blockers?*
• [{{FINDING_ID}}] [{{RECORDED_FACT_OR_INTERPRETATION}}] {{BLOCKER_OR_RECORDED_QUESTION}}
  State at closure: {{CONFIRMED_OPEN_REPORTED_OR_NO_ANSWER_FOUND}}
  Evidence: {{DIRECT_SOURCE_LINKS}}. {{NECESSARY_QUALIFICATION}}
```

If empty, use: “No qualifying blocker or unanswered question was found in the collected evidence.” Include discussion-search limitations in coverage.

## Thread section 4

```text
*What have you learnt?*
• [{{FINDING_ID}}] [Recorded fact] {{EXPLICIT_DISCOVERY_DECISION_OR_LESSON}}
  Evidence: {{DIRECT_SOURCE_LINKS}}. {{SUPPORTED_IMPLICATION_IF_RECORDED}}
```

If empty, use: “No explicit lesson was documented in the collected evidence.”

## Thread section 5

```text
*Action*
• [{{ACTION_ID}}] [Recorded action] {{DOCUMENTED_FOLLOW_UP}}
  Owner/date: {{DOCUMENTED_OWNER_AND_DATE_OR_NOT_RECORDED}}.
  State at closure: {{DOCUMENTED_STATE_OR_NOT_RECORDED}}.
  Evidence: {{DIRECT_SOURCE_LINKS}}.

• [{{ACTION_ID}}] [Suggested action] {{CONCRETE_NEXT_STEP}}
  Addresses: {{FINDING_ID_AND_DIRECT_SOURCE_LINKS}}.
  Owner/date to agree.
```

Omit either pattern when there are no actions of that type. If both are empty, use: “No recorded follow-up or sufficiently supported suggested action was identified.”

## Coverage footer

Append this to the final reply, splitting if needed:

```text
*Coverage and review*
Selection: {{CLOSED_SPRINT_PAGINATION_AND_OWNERSHIP_AND_COMPLETION_RECEIPTS}}.
Jira: {{ISSUES_AND_HISTORY_AND_COMMENT_PAGINATION_RECEIPTS}}.
Done mapping: {{STATUS_IDS_IN_RIGHTMOST_COLUMN}}; captured {{MAPPING_FETCHED_UTC}}, applied to closure statuses.
Linked PRs/CI: {{LINKS_DISCOVERED_READ_UNAVAILABLE_AND_EVENT_LIMITS}}.
Discussions: indexed search of #{{SOURCE_CHANNEL}}, {{SEARCH_WINDOW_AND_SEARCH_SCOPE}}; index coverage through {{KNOWN_WATERMARK_OR_UNKNOWN}}.
Scope: {{FINAL_SPRINT_LISTING_SCOPE_AND_ANY_REMOVED_WORK_LIMITATION}}.
{{SELECTION_NOTE_IF_MORE_FINDINGS_EXIST_IN_REVIEW_RECORD}}
{{UNAVAILABLE_SOURCES_AND_EFFECT_ON_CONCLUSIONS_OR_NONE_IDENTIFIED}}
```

Do not fill unknown coverage or counts with zero. A fully paged Jira result still describes only issues accessible to the bot.

## Diagnostic outcome when Jira is incomplete

Return this instead of the normal summary and sections. Keep it as a preview unless publication of the diagnostic is explicitly requested for the test channel.

```text
*TEST — Sprint wrap-up not generated*
Board: {{BOARD_ID}}
Reason: {{MISSING_RUNTIME_INPUT_OR_SPRINT_SELECTION_OR_JIRA_FAILURE}}
Fetched: {{KNOWN_PROGRESS_AND_PAGINATION_STATE}}
Needed next: {{READ_ACCESS_OR_FETCH_OR_DATA_REPAIR_REQUIRED}}
No normal sprint findings or delivery totals were published.
```
