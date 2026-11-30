
Review test coverage for module: [MODULE NAME].

Inputs:
- Draft Excel test cases: [WORKBOOK PATH, SHEET NAME]
- Attached Excel screenshots, if any.
- Relevant functional documentation under docs/mdbgtw-functional/.
- Relevant Playwright specs, page objects, fixtures, helpers and data:
  [PATHS]

This is a review task. Preserve the original Excel workbook,
application code and Playwright tests.

1. Identify the module’s documented actions, permissions, inputs,
   validations, rules, statuses, workflows and failure outcomes.
   Follow related chapter/workflow references as needed.

2. Read the Excel cases, including steps, data and expected results.
   Preserve existing case IDs or identify cases by sheet and row.
   Report unreadable, truncated or unavailable content. Do not claim
   complete Excel coverage when only screenshots are available.

3. Inspect the Playwright implementations and actual assertions.
   Distinguish full coverage, partial coverage, no coverage and
   skipped/disabled tests. Do not infer coverage from test names.
   Do not execute tests or claim they passed.

4. Map each functional requirement/rule to:
   - Existing Excel cases.
   - Existing Playwright cases.
   - Remaining coverage gaps.

5. Classify Excel cases as:
   Keep / Revise / Consolidate / Candidate for removal /
   Needs clarification.

   Explain each recommendation with the relevant functional rule
   or workflow reference. Recommend removal only with clear evidence.
   Record implementation/specification conflicts as questions.

6. Propose missing cases covering applicable:
   - Normal and alternative flows.
   - Required, invalid, boundary and conditional inputs.
   - Permissions and unavailable actions.
   - Status transitions and rejected actions.
   - Failures, partial completion and repeated actions.
   - API/message/job effects relevant to this module.

   Avoid generating variations with no distinct business outcome.

7. For each proposed case provide:
   Title, requirement/rule reference, priority with rationale,
   preconditions, test data, steps, expected results and suggested
   manual/automated coverage.

8. Save a module test review containing:
   - Coverage matrix.
   - Existing-case recommendations.
   - Proposed missing cases.
   - Playwright coverage gaps.
   - Questions and review limitations.

Keep test instructions business-readable and source references
in a separate evidence column. Mark conclusions based on draft
or incomplete specifications as provisional.
