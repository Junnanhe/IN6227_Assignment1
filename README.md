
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




Upload them in stages: establish the overall picture first, then work through one business module at a time. Use the files under docs/mdbgtw-functional/ as the main inputs.

The source-reading work has already produced draft specifications. The company AI should organise and improve those drafts, preserving their detailed rules and limitations.

A good upload sequence is:
Stage	Files to upload	What the AI should do
1. Application overview	README.md, 01-purpose-and-system-landscape.md, 03-process-catalogue.md, 09-glossary.md, 10-open-points-and-validation.md	Understand MDBGTW, identify the business modules and propose the specification’s structure.
2. Shared business information	02-users-access-and-responsibilities.md, 04-business-data-and-reference-data.md, 07-rules-calculations-and-status-lifecycle.md	Understand common permissions, data meanings, rules and statuses.
3. One module at a time	Its file under modules/, related files under workflows/, and relevant diagrams	Produce the detailed specification for that module. Include relevant rules and dependencies from the shared chapters.
4. Integrations and automation	05-apis-and-information-exchanges.md, 06-batch-jobs-and-background-processing.md, related workflows and diagrams	Explain the complete information exchanges and background processes, including those crossing module boundaries.
5. Support and final assembly	08-exceptions-and-support-guidance.md, updated open points, and completed module drafts	Assemble the full specification and check consistency, omissions and cross-references.


Use only files that actually exist and contain substantive content. Keep one consistent snapshot of the documentation throughout this exercise.

Before uploading the first group, send:
I will upload draft functional documentation for MDBGTW in stages.

Your task is to transform these files into a detailed, business-readable
functional specification for incoming BAs and application support.

Preserve documented rules, conditions, exceptions, status transitions,
field meanings, information exchanges and failure outcomes.
Do not reduce the material to a high-level summary.

Treat the files as draft evidence. Preserve uncertainty and open
questions. Do not invent missing behaviour or mark anything approved.

For each upload group:
1. Confirm the filenames received and whether you can read them fully.
2. Explain which specification sections they support.
3. Record missing inputs, contradictions and unanswered questions.
4. Wait until I say the group is complete before drafting its section.

Maintain a source-file list and a checklist of completed, partial and
missing specification sections.

First, use the overview files to propose the document structure.
We will then complete the specification module by module.
