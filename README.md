
MDBGTW functional documentation — Copilot prompt pack
Version 1.0 · 27 November 2026
What this pack is for
Use this pack in the MDBGTW repository to produce a business-readable, code-backed description of the application as implemented. The intended readers are incoming business analysts, application support staff and business users who do not know the application. They should be able to understand its purpose, processes, decisions, contract lifecycle, information exchanges and failure outcomes without reading code.
This pack does not contain the MDBGTW specification itself. Its prompts tell Copilot how to create that specification from the actual repository, in manageable batches, with persistent progress and verifiable coverage. No MDBGTW source code was inspected to prepare this pack. References to contracts, CORE, APIs, batch jobs and Kafka are areas to investigate, not findings about the current implementation.
The intended result is a connected documentation library plus one consolidated functional specification. Business readers use the library; developers retain a separate evidence and coverage workspace for checking and maintaining it.
No prompt can guarantee that an AI misses nothing. This process makes omissions visible through a complete source inventory, behavioural inventories, evidence links, independent review passes and explicit unresolved questions. Static code review establishes what the inspected code implements. It does not prove live configuration, deployed behaviour or business approval.
How to use it
Put this file, with its filename unchanged, in the root of your MDBGTW repository. Open that whole repository in VS Code so Copilot can inspect all projects and supporting folders. Include other repositories only if they are available and authorised for this review.
Open Copilot Chat in Agent mode with workspace file and terminal tools available. Attach this file, or reference it using your IDE's file attachment feature. No MCP server or external connection is required for the repository review.
Send the Start message below. Copilot should create its working contract, inventory and progress files, then perform the first discovery batch. It should produce files, not just describe a plan.
Send the Continue message repeatedly. Each run reads the saved state and completes one bounded batch. It can be used in a fresh chat; progress must not depend on chat memory.
Once source review is reconciled, use Prompt 3 to audit and repair gaps. Repeat it if needed. Then use Prompt 4 to assemble the business library and consolidated document.
Let the BA/business and support reviewers validate the documented behaviours and unresolved questions. Their review is separate from Copilot's code coverage assessment. Record their actual decisions; do not mark approval on their behalf.
After code changes, use Prompt 5 to update the affected documentation. Use Prompt 6 if the saved state is missing or inconsistent.
If Copilot stops because of a response, tool or context limit, send the Continue message again. A prompt cannot remove the tool's execution limits or guarantee that one chat will run unattended until completion.
Do not paste the whole pack into `.github/copilot-instructions.md`. It is a workflow, not a global instruction for every coding task. Existing repository instructions should be read and preserved. The prompts explicitly load the documentation contract on every run.
Start message
```text
Read MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md in full.
Execute Prompt 1: Initialise and discover.
Persist the documentation contract and progress in the locations specified in the pack.
Work on the actual repository. Create the required files and complete the first discovery batch; do not stop at proposing a plan.
Do not change application code or execute the application, APIs, jobs or integration tests.
```
Continue message
```text
Continue the MDBGTW functional documentation using Prompt 2 in MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md.
Read docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md and STATE.md first.
Complete the next bounded batch, update all affected documentation and coverage records, and save the next exact action.
Do not rely on previous chat memory or claim completion while coverage gaps remain.
```
Expected outputs
Location	Audience and purpose
`docs/mdbgtw-functional/README.md`	Business landing page and reading routes
`docs/mdbgtw-functional/`	Canonical business specifications, catalogues and diagrams
`docs/mdbgtw-functional/MDBGTW_Functional_Specification.md`	Generated consolidated document containing the full specification
`docs/mdbgtw-spec-control/`	Developer evidence, inventories, questions, batch history and progress; not part of the business publication
Project folders are not the business table of contents. One business workflow can cross several projects; one project can support several business processes. Copilot must map both directions.
---
Documentation contract
The content between the next two markers is the persistent contract. Prompt 1 must copy it in full into `docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md`, preserving every requirement. Subsequent prompts must read that saved contract before working.
<!-- BEGIN MDBGTW DOCUMENTATION CONTRACT -->
MDBGTW documentation contract
A. Objective, readers and boundaries
Create a complete, navigable, business-readable functional description of MDBGTW as implemented in the inspected source baseline. Cover every discovered project and every relevant source area, including files outside the main solution. Explain what the application does, who or what triggers it, why each step matters to the process, the conditions that change the outcome, the information read or changed, and what users or connected systems observe.
Cover all discovered functional areas, not only familiar contract screens. Investigate UI behaviour, APIs exposed and consumed, batch jobs, Kafka producers and consumers, DB-side logic present in source, files, reports, notifications, access rules, reference data, support processes and shared behaviour that changes a business outcome. These are search categories; do not invent a feature just because it appears in this list.
The main readers do not need programming knowledge. API and DB are acceptable terms when explained. Introduce Kafka as the mechanism used to exchange business messages, and explain a topic as a named message channel. Prefer business language for every rule and outcome.
Produce an as-implemented specification, not a proposed design, a developer handbook or a statement that the code is necessarily the correct business requirement. Do not change code to make the implementation fit a nicer story. Record apparent bugs, contradictory paths and differences from old specifications as findings and questions.
Treat executable source and relevant, available configuration as evidence of implemented behaviour. Old specifications, comments, tests, naming and memory are leads or supporting evidence, not substitutes for inspecting the implementation. A test describes an expectation and may disagree with the implementation; it does not prove a deployed outcome or that it was executed during this work.
The repository is authoritative only for behaviour it actually contains. It may not contain the live scheduler, DB procedures, upstream rules, external package internals, deployment overrides or downstream processing. Mark those boundaries and questions precisely. Do not imply that a repository review proves current production behaviour.
B. Working permissions and safe inspection
This is a documentation task. Read applicable repository instructions before work. Preserve existing instructions and existing documentation. Do not overwrite unrelated files or append this whole contract to global Copilot instructions.
Only create or update this task's documentation and its local, side-effect-free inspection utilities under `docs/mdbgtw-spec-control/tools/`. Do not refactor or fix application source, change configuration, generate migrations, commit, push or deploy. Do not call application endpoints, publish or consume messages, run batch jobs, connect to a DB, or run tests that can reach shared systems. No application execution is necessary to complete the static review.
Use available workspace searches, text reads and local parsers. Read-only file enumeration, local Git inspection and static analysis scripts that only read local files and write documentation reports are allowed. Do not install packages, build projects or evaluate project scripts just to inspect them. If a tool is unavailable, use a safe local alternative and record any impact on coverage.
Do not copy secrets, credentials, tokens, connection strings, private keys, personal data or real customer/contract data into documentation, terminal output or examples. Inspect only the non-secret configuration needed to understand behaviour. Use fictional examples and placeholders for sensitive values. Do not print complete configuration files or environments merely to find one relevant setting. Do not attempt to fetch unavailable environments or external private repositories.
A missing input should normally become a tracked question while independent work continues. Ask only when the answer is necessary to proceed with a dependent action. Do not repeatedly ask permission to read local source or write this task's documentation.
C. Baseline and exhaustive discovery
C1. Record what is being documented
Record repository roots, branch, commit where available, inspection date, working-tree status and the inventory method. A commit alone is insufficient if relevant files have local modifications. Record their paths and non-sensitive content fingerprints so the inspected baseline is identifiable. If no Git repository exists, record the root, time and file manifest/fingerprints instead.
Inventory all available repository files within the authorised scope, including projects not in the main solution, scripts, SQL, configuration templates, scheduler/deployment definitions, UI assets and tests. Use file-system/Git enumeration rather than relying only on IDE search, solution membership or search results. Reconcile tracked files, relevant untracked files and relevant ignored first-party source separately. Never recursively dump dependency folders or secret stores. Investigate additional source roots referenced by solutions or project files; record unavailable roots as gaps.
Distinguish first-party application source from generated output, third-party/vendor content, binary assets and documentation. Generated or vendor code may be classified without line-by-line manual review when its origin is verified; inspect the first-party input/configuration and any behavioural dependency. Excluding a file from manual review never excludes the behaviour it supplies from investigation.
Do not silently omit infrastructure or utility projects. Classify every project. If it supplies only cross-cutting technical mechanisms, explain any observable business effect once and map all relevant callers. Do not create a fictional business module for a library that has no separate business function.
C2. Discover more than filenames
Find every candidate entry point and observable action. Use multiple searches plus content review, not one naming convention or one framework pattern. Investigate at least:
Screens, menus, forms, dialogs, JavaScript behaviours, user actions, searches, filters, sorting, paging, downloads and uploads, including defaults and hidden/disabled actions.
Public/internal APIs, routes, versioned routes, alternate routes, callbacks and any other discoverable invocation points. Resolve inheritance, shared configuration, registrations and dynamic routing where present.
Outbound API/client calls and the business processes that invoke them.
Executables, batch runners, job dispatchers, job registration, startup tasks, timers, hosted services and scheduling definitions present in source.
Kafka producers, consumers, topics, event types, routing filters, message handlers, shared wrappers and relevant configuration references.
DB access, queries, stored-procedure calls and definitions, scripts, views, triggers, functions, seed/reference data and migrations when they influence current behaviour.
Shared validation, calculations, mappings, permissions, audit/history, notifications, reports, file exchanges, retries, fallbacks and feature/environment switches.
Tests and old documents for missing scenarios or contradictions; investigate their implementation paths before accepting their claims.
Frameworks and naming conventions may differ across projects. Search results are candidates. Open the actual implementation, resolve the invoked implementation, and follow its relevant dependencies.
Register defined entry points even if their registration, deployment or reachability is uncertain. Use explicit availability states such as `registered`, `defined-but-availability-unconfirmed`, `disabled-by-known-config` and `legacy-candidate`. Do not call something unused solely because a text search finds no direct caller: reflection, schedulers, HTTP callers and messages may invoke it.
C3. Trace complete functional slices
For each action or process, trace from trigger to observable outcome across all relevant projects: input, access checks, validation, transformations, decisions, reads/writes, outgoing calls/messages, response, later processing and exception paths. Include consequential shared helpers, mappings, SQL and configuration. Document the actual execution order where it affects business behaviour.
When a workflow crosses the repository boundary, trace to the visible request or message and the visible response handling. Do not invent what the remote system does internally. Clearly distinguish an accepted request, a published message, a completed local update and confirmation of downstream completion.
Add newly discovered behaviour, files, dependencies or entry points to the registers and queue immediately. A previously planned batch list is not a closed definition of scope.
Read the relevant implementation body and branches. Reading an interface, filename, method signature, one search hit or the first part of a file does not count as reviewing the behaviour. For large files, track read segments; complete all relevant segments or explicitly leave the file partial. Business-free first-party code can be classified only after enough inspection to justify that conclusion.
C4. Reconcile missing dependencies
Track any functional dependency not inspectable in this scope, including a referenced project outside the checkout, a private NuGet/package implementation, a DB-side routine whose body is absent, a live scheduler, an external reference-data source or a configuration value supplied only at deployment.
State exactly what is visible, what remains unknown, why it matters, and what artifact or person can resolve it. Do not invent schedules, mappings, statuses, retry counts or external outcomes. An unresolved local first-party file remains a source coverage gap; an unavailable external dependency remains an external evidence gap. Keep both visible without changing the denominator to hide either.
D. Persistent working records
Create the following structure. These control files are not included in the business publication.
```text
docs/mdbgtw-spec-control/
  DOCUMENTATION_CONTRACT.md
  STATE.md
  baseline.json
  projects.csv
  files.csv
  entrypoints.csv
  behaviours.csv
  dependencies.csv
  evidence.csv
  traceability.csv
  exclusions.csv
  questions.csv
  review-notes.md
  BATCH_LOG.md
  tools/                     # only if useful
```
Use stable IDs; never renumber existing records when new items are found. Suggested prefixes: `PRJ`, `SRC`, `ENT`, `MOD`, `PROC`, `WF`, `RULE`, `API`, `JOB`, `EVT`, `DATA`, `ROLE`, `CLM`, `EVD`, `GAP`, `Q`, `BAT`. Use `CLM` for a consequential assertion that is not already identified by a rule or other behaviour ID. A workflow, API and rule are different record kinds even when they share implementation. Reuse an ID for one canonical behaviour; link multiple callers rather than duplicating its meaning.
Use properly quoted CSV, UTF-8, repository-relative paths and semicolon-separated lists inside list-valued cells. Do not store sensitive data. If an existing control schema is present, extend it safely rather than discarding records.
D1. Minimum register columns
File	Required columns
`projects.csv`	project_id, path, project_kind, business_purpose, classification, availability, review_state, related_behaviour_ids, gaps
`files.csv`	source_id, path, project_ids, file_kind, inventory_disposition, review_state, reviewed_ranges_or_basis, fingerprint, related_behaviour_ids, evidence_ids, exclusion_id_or_gap_id
`entrypoints.csv`	entrypoint_id, project_id, source_id, kind, technical_locator, business_name, trigger, availability, behaviour_ids, review_state, evidence_ids, gap_ids
`behaviours.csv`	behaviour_id, kind, parent_ids, business_name, trigger_or_condition, source_ids, entrypoint_ids, dependency_ids, chapter_and_anchor, review_state, validation_state, question_ids
`dependencies.csv`	dependency_id, from_id, to_id_or_system, dependency_kind, business_information_or_effect, boundary, availability, evidence_ids, question_ids
`evidence.csv`	evidence_id, claim_or_rule_id, source_id, path, symbol_or_section, line_or_range, baseline_reference, finding, evidence_kind, verification_scope
`traceability.csv`	behaviour_id, claim_or_rule_id, chapter_and_anchor, evidence_id, related_entrypoint_ids, related_dependency_ids
`exclusions.csv`	exclusion_id, source_or_project_id, category, inspected_basis, reason, functional_impact, related_behaviour_ids, review_state
`questions.csv`	question_id, affected_ids, severity, category, question, observed_evidence, business_impact, needed_artifact_or_owner_role, status, resolution, resolution_evidence
Do not require a separate rule for every code line. Combine code branches that express the same business decision, while retaining all consequential conditions and different outcomes. Use ranges or groups of records for purely technical assets only if every file still has a manifest row and an auditable classification.
D2. Review and validation states
For source files use `unreviewed`, `partial`, `reviewed` or `blocked`. Classification is a separate field: `first-party-functional`, `first-party-supporting`, `test`, `configuration`, `database-source`, `generated`, `vendor`, `asset`, `documentation`, `output-artifact` or an explained extension. A classified file is not automatically reviewed.
For behaviours use `discovered`, `tracing`, `drafted`, `code-reviewed` or `blocked`. `Drafted` means prose exists. `Code-reviewed` additionally requires the complete relevant path, branches, evidence and corresponding business documentation to be reconciled. Track BA/business validation separately as `pending`, `confirmed` or `disputed`; an AI must not claim human approval.
Do not mark an entire project complete because its controller or main service was read. Project review state derives from its files, entry points, dependencies and behaviour mappings. Framework/generated exclusions still require justified classifications and dependency checks.
D3. STATE.md
Keep this short enough for a new chat to read first. Include:
Current baseline and whether it has drifted.
Stage: `discovery`, `analysis-and-drafting`, `audit-and-repair`, `publication` or `maintenance`.
Current inventory totals, raw coverage counts and remaining gaps.
Completed batch IDs and references to BATCH_LOG.md; do not repeat its full history.
Next 3–5 bounded work items in dependency order.
Current exact resume point: files, symbols or ranges, behaviour IDs, unfinished branches, pending questions and intended next output.
Checks actually performed and any incomplete checks.
A precise next action and the prompt to use.
In BATCH_LOG.md append a record for every batch: baseline, scope, files actually inspected, paths traced, discovered/updated IDs, documents changed, checks and results, gaps, coverage changes and next action. Distinguish files merely enumerated from files read.
Persist progress after completing a useful slice and before ending a response. Do not keep the next action only in chat. If a tool fails or a context limit approaches, save partial state and leave honest statuses.
E. Business publication structure
Use this default structure and adjust module/workflow chapter counts to the discovered application. Do not invent empty modules or fill headings with unverified assertions.
```text
docs/mdbgtw-functional/
  README.md
  01-purpose-and-system-landscape.md
  02-users-access-and-responsibilities.md
  03-process-catalogue.md
  modules/
    <business-module>.md
  workflows/
    <business-workflow>.md
  04-business-data-and-reference-data.md
  05-apis-and-information-exchanges.md
  06-batch-jobs-and-background-processing.md
  07-rules-calculations-and-status-lifecycle.md
  08-exceptions-and-support-guidance.md
  09-glossary.md
  10-open-points-and-validation.md
  diagrams/
    <business-diagram>.mmd
  MDBGTW_Functional_Specification.md
```
The individual chapters are canonical. The consolidated document is generated from those chapters and must contain their complete content in reading order. Do not create a second manually maintained specification. It must carry the same baseline, publication status and unresolved limitations. It must not include this contract, control registers, code evidence or internal review logs.
The landing page must provide a new-joiner reading route and task-based links, for example understanding a contract's journey, finding why an action is unavailable, following an information exchange or finding a failed job's business impact. Use only journeys supported by the discovered application.
Every canonical chapter must show a business title, stable IDs where relevant, source baseline/date and validation status. Use readable IDs such as `RULE-017` to support cross-references without exposing code. Link to the business open-points page when an unresolved issue affects the chapter. Keep detailed source evidence in the separate control workspace.
E1. Module and process template
For every actual module and process, explain the following. Use headings and tables only where they help. Explicitly state `not applicable` with a reason when a required dimension truly does not apply; do not silently omit it.
Purpose and scope: the business task, supported outcomes and its relationship to surrounding processes. Do not invent a business motivation not evidenced by behaviour or confirmed knowledge.
Who or what uses it: users, roles, connected systems and automated triggers; what each can do.
Starting conditions: required state, required information, access, dependencies and conditions that prevent starting.
Inputs: business names and meanings, mandatory/optional/conditional status, defaults, allowed values, lengths/ranges/formats, source and validation. For screens include displayed field labels, editable/read-only/hidden conditions, action availability and relevant validation messages where available. Distinguish what the UI requires from what an API or batch independently enforces.
Normal flow: numbered steps from the trigger to observable completion. Each step identifies the actor/system, decision and change of information. Explain background work relevant to users.
Alternative flows and decisions: conditions, precedence, boundary values, outcomes and exceptions. Cover all materially different branches, not only the happy path.
Rules and calculations: link stable rule IDs, exact decision tables/formulas, units, rounding, date/time basis and null/empty handling when applicable and evidenced.
Information created or changed: records and business fields, ownership, relationships, status effects, history/audit and outgoing exchanges. Explain the business meaning rather than table/class implementation.
Completion and later processing: distinguish saved, accepted, pending, sent and confirmed outcomes when the source does. Explain when the user is finished and when further automated work remains.
Failures and recovery: what fails, what has already changed, visible outcomes, retry/duplicate behaviour, who can act and what remains unknown. Only describe supported actions; do not invent a retry button or manual support procedure.
Related processes: upstream/downstream dependencies and links to the relevant specifications.
Worked examples: short fictional normal, alternative and rejected examples where useful, labelled as explanatory examples. Expected outcomes must be supported by code; examples are not evidence of executed tests.
Open points and validation: precise questions and their impact, or an explicit statement that none were found in the reviewed scope. Do not use generic filler.
E2. Contract and other lifecycle workflows
Discover every relevant lifecycle, including separate approval, amendment, publication, synchronisation or cancellation lifecycles if they exist. Do not assume a particular set of statuses.
Provide a transition table containing workflow ID, current state, trigger/action, initiating actor/system, preconditions/guards, next state, information changed, outgoing exchanges and rejected/failed outcome. Include initial and terminal states, unchanged-state updates, re-entry, reversals and automated transitions when present.
Describe the distinction between persisted state, status displayed in the UI, API/message status and any status derived at read time. If mappings differ between entry points or environments, show the actual difference. Do not collapse distinct states because their names sound similar. Display actual business status codes where users/support need them, with plain-language definitions.
Identify which system owns each decision/state and which systems hold a copy. Document timeliness or delay only when evidence supports it. If the workflow extends into CORE or another external system whose source is not present, show the visible boundary and the missing portion explicitly.
E3. API and information exchange catalogue
Cover every exposed API operation, every consumed operation and other discovered exchanges. Group them by business purpose while keeping each distinct operation traceable. A generic sentence such as 'integrates with CORE' is not sufficient.
For each operation document its ID, business service/name, sending and receiving systems, direction, triggering process, eligible caller/user, required business inputs, validation, data source, transformation/selection rules, result/response meaning, state/data changes, error outcomes, timeout/retry/fallback behaviour and related workflow/rule IDs. Document file exchanges and notifications similarly where present.
Keep raw route paths, HTTP methods, HTTP status numbers, source symbols and payload schemas in the control evidence/entry-point records. The business catalogue must still map every operation through its stable ID and business name. It can show a verified non-secret external reference name if needed for identification. Describe business payload fields using a field dictionary instead of JSON or XML dumps.
For Kafka, explicitly document every discovered topic or topic template, business message/event type, producing and consuming systems, direction, triggering condition, selection/filtering, key business fields, matching identifiers, processing rules, changes made, outgoing messages, error handling, retries, duplicate handling, ordering assumptions and replay behaviour where evidenced. A topic can carry several event types; one event can be used in several processes. Map those relationships.
Explain a technical topic name in plain language when it is useful to business/support readers. If the literal name is supplied at deployment, record the configuration reference in control and state 'topic name supplied by environment; not verified' in the appropriate reference table. Do not infer production topic names from INT names or prefixes.
Never claim guaranteed delivery, exactly-once processing, ordered business processing or successful downstream completion solely because Kafka or an API is used. Describe only the guarantees the inspected implementation and available evidence support. If processing acknowledgement, offsets or transaction boundaries affect loss/duplicate/partial-processing outcomes, explain the business consequence and keep the mechanism in control evidence.
E4. Batch jobs and background processing
For each discovered job document its ID, business name/purpose, trigger, confirmed schedule/time zone or 'schedule not available in repository', selection criteria and look-back windows, prerequisites, per-record decisions, calculations, updates, outgoing exchanges and completion meaning.
Also cover empty runs, invalid records, record-level versus whole-job failure, partial completion, reruns, duplicates, overlapping runs, concurrency controls, cut-off dates, missed-run/catch-up behaviour and any history/output used to identify the result. Distinguish intentional skipping from failure.
A job implementation does not prove it is scheduled or deployed. A local/test setting does not prove the live schedule. Describe support actions only if implemented or separately confirmed; otherwise track the missing runbook or owner as a question.
E5. Business data, rules, access and exceptions
Create a business data dictionary: entity/information item, business field name, meaning, source/owner, mandatory conditions, allowed values and formats, defaults, relationships, matching/deduplication rules, authoritative system and relevant processes. Capture derived values, units/currencies, date meanings and time-zone rules, reference-data mappings, retention/deletion or anonymisation behaviour when present. Distinguish missing, blank and zero values where they cause different outcomes. Do not publish a raw DB schema.
For searches/reports/exports, document dataset eligibility, filters/defaults, sorting, date boundaries, paging or result limits when they affect results, transformations and access restrictions. For imports, include file/business-field expectations, validation and partial/rejected records when present.
Create decision tables for complex validations and rule precedence. Each rule needs a stable ID, condition, outcome, exceptions/priority, applicable entry points and evidence. Capture differences between UI-only restrictions, API rules and shared enforcement. Do not assume two callers apply a shared rule identically.
Create a role/action/data visibility matrix based on actual checks. Distinguish menu visibility, UI enablement and server-side permission enforcement. Code can show supported roles/checks; it may not show actual user memberships or identity-provider assignments. Record that boundary. Do not expose security-sensitive configuration.
Describe exceptions in business language: trigger, visible symptom, information/state impact, whether the process stops/continues, whether a repeat is supported, and known next action. Where an internal exception has no useful user message, say so rather than inventing one. Do not turn every low-level log entry into a business rule; capture consequential failures and fallback behaviour.
E6. Diagrams
Include a business system landscape showing MDBGTW, actual users, discovered upstream/downstream systems, ownership and the important information exchanged. Show API, message and file exchanges with short business labels. A system can be both a sender and receiver; determine direction per exchange rather than assigning one global upstream/downstream label.
Include end-to-end workflow diagrams for the main journeys, lifecycle state diagrams and selected event/job flows when they clarify branching, hand-offs or asynchronous work. Use Mermaid and keep reusable `.mmd` sources. Embed the diagrams in their business chapters so readers do not have to interpret raw diagram code.
Use business/application names and short step labels, not namespaces, class names or deployment components. Keep diagrams readable, split crowded views and use no more than five nodes horizontally. Prefer a table or prose for a simple relationship. Use a legend, label uncertain/external boundaries, and link diagrams to workflow/exchange IDs. Every arrow, state and condition must reconcile with the underlying catalogues and evidence. Rendering is a separate check from semantic accuracy.
If the available publication tooling can render diagrams locally, include rendered copies with the publication. Do not claim images, Word or PDF exports were created if they were not. Source Markdown remains the canonical format even if additional exports are produced later.
F. Writing rules and evidence quality
Write plain, specific English. Prefer 'The system checks whether the contract can be published' to 'The controller invokes the validation service'. Prefer 'The update is saved before the message is sent; a sending failure can therefore leave the change saved without downstream confirmation' to a description of exception types or DB transactions.
Explain terms the first time and maintain a glossary. Preserve established business names and actual business codes. Do not invent names or meanings for acronyms; flag uncertain terminology. Use exact conditions and outcomes, not 'appropriate validation', 'normal processing', 'etc.' or 'as required' as substitutes for details.
Do not include C# snippets, SQL queries, stack traces, namespaces, class/method names, file paths, library names, dependency injection, middleware or ORM descriptions in the business publication. Translate a technical mechanism only to the extent it changes a business outcome. Keep the original symbols and source locations in control evidence.
The publication must read as connected process documentation. Catalogues and tables support the narrative; they do not replace end-to-end explanations. Avoid copying generic boilerplate into every module or presenting one paragraph per source file.
F1. Claim evidence
Every consequential rule, transition, calculation, selection criterion, exchange, access restriction and failure/recovery claim must have a traceability row pointing to evidence. Record repository path, symbol/section, line range and baseline. Line numbers alone are fragile; keep the symbol and content fingerprint/baseline too.
Evidence must support the actual claim, not merely a nearby class or interface. For a claim that depends on several layers, include those layers. A search hit is a lead, not proof of a complete path. Reuse an evidence row only when it really supports each linked claim.
Distinguish evidence kinds: `implementation`, `repository-configuration`, `database-source`, `test-expectation`, `legacy-document`, `external-confirmation` and `inference`. An inference must be visibly qualified and tracked for confirmation; it cannot be presented as an established rule. Existing logs/screenshots or reviewer input may be supporting evidence if authorised and available; never fabricate them.
If two paths behave differently, document both and raise the discrepancy. Do not silently choose the expected behaviour or blend them into one false rule. If a comment conflicts with executable code, describe the implementation and register the conflict as a question.
Detailed evidence is maintained separately from the business library. Business readers see the rule/exchange/process ID and relevant open question, not developer file references. This separation preserves readability without losing auditability.
F2. Unknowns and validation
Use questions with explicit scope and impact, for example: 'The repository contains the job but no live scheduling definition. Its production frequency and cut-off time require confirmation from the scheduler owner.' Do not write vague 'TBD' sections or invent plausible values.
Keep unknown facts, implementation contradictions, suspected defects, missing external artifacts and business validation questions distinct. Group questions by likely owner role and severity. Do not invent a person's name, an agreed owner, an answer or an approval date.
Business validation confirms business meaning, acceptability and terminology; code review confirms what the inspected implementation does. Record both separately. If business intent differs from code, retain the current behaviour in the as-implemented specification and create a discrepancy/change question.
G. Batch execution and continuity
Work in bounded batches small enough to read implementations carefully and save reliable state. A useful batch is one coherent business process or a small set of related entry points with its transitive functional dependencies, not an arbitrary number of projects. Size it to the available context; split a large workflow at explicit boundaries and mark the remaining branches.
For each batch:
Read this contract, STATE.md, current baseline and relevant existing records/chapters.
Check for application-source changes. Record drift rather than silently mixing snapshots. Documentation-only changes do not create source-baseline drift.
Select the next item in the queue and define the batch boundary and completion criteria.
Inspect source bodies, branches, invoked implementations, relevant configuration and SQL. Resolve shared dependencies across project boundaries.
Record discoveries and missing inputs immediately. Extend the queue as needed.
Draft or update the business chapters and evidence together. Never leave facts only in analysis notes.
Reconcile the batch in both directions: source to documented behaviour; documented claim to supporting source.
Check local links/IDs, required fields, conflicting descriptions and applicable diagram consistency. Use lightweight local scripts only when useful.
Update all affected statuses, raw coverage counts, batch history and the exact next resume action.
Report a short result: completed scope, changed documents, remaining gaps and next action. Do not claim full completion from finishing one batch.
Do not spend each fresh chat rediscovering the entire repository. Reuse the saved inventories and only re-inspect what the next task, new discovery or source drift requires. Do not load the entire evidence corpus into every context; follow the saved IDs to the relevant records.
Do not force completion to fit one response. Do not shorten unreviewed branches into generic summaries. If limits approach, preserve partial work and precise remaining scope. The queue must survive a new chat with no memory of prior messages.
H. Coverage measurements and completion gates
Coverage has several dimensions. Report raw numerators and denominators, not one impressive percentage. Recompute totals from registers; do not hand-edit totals to look complete. State the snapshot/date and any inventory limitations.
Inventory reconciliation: all discovered projects and files have a unique record and disposition. Reconcile against a fresh bounded file enumeration, including relevant files outside the solution. A listed file is accounted for, not necessarily reviewed.
Source review: first-party review-required files are reviewed, partial, unreviewed or blocked. Publish the counts for each state and justify all manual-review exclusions. Tests, configuration and DB source must have their own visible counts; do not make them disappear from the totals.
Behaviour coverage: every discovered entry point and behaviour is documented/reconciled or explicitly blocked. Show totals by kind: user actions, workflows, rules, exposed APIs, consumed APIs, jobs, message producers/consumers/events, data/access and other discovered categories.
Evidence coverage: all consequential documented claims have supporting evidence; no dangling IDs, unsupported claims or materially untraced branches.
Boundary gaps: enumerate unavailable external dependencies, live configuration/schedule uncertainty and unverified external outcomes. These are not erased by 100% local file coverage.
Human validation: show the actual count/status of business/support confirmations separately. AI drafting and source review never count as BA sign-off or runtime testing.
H1. Source completion gate
Do not report source review complete while a relevant local project/file/entry point/branch is unreviewed, partial, blocked or missing from the mapping. Disclosing a local review gap does not make it complete. Do not delete records or move difficult code to exclusions to pass a gate. A justified generated/vendor exclusion is not the same as an unresolved functional dependency. A visible local boundary can be fully inspected while its unavailable external dependency remains explicitly unverified; report those dimensions separately.
H2. Specification completion gate
Before declaring repository coverage reconciled, require:
All local inventory differences explained; all review-required local functional source reviewed.
All discovered functional entry points and dependent rules mapped to canonical business documentation with evidence.
Shared rules traced to their distinct business callers, including different validations and conditions.
Lifecycle transitions, API/message/job effects and failure/partial/duplicate paths reconciled across chapters and diagrams.
Full topic/event, API and job catalogue reconciliation; no undocumented operation hidden under a broad integration heading.
All exclusions justified; all unavailable dependencies and unknown facts have explicit impact and questions.
No unsupported consequential claims, broken references, duplicate conflicting rules or misleading claims of deployed availability.
An audit that reopens representative complex paths and fresh discovery searches, rather than only reading generated prose.
Audit sampling is additional assurance, not a substitute for completing the full inventory and path review.
H3. Publication and status gate
Generate a reviewable draft even when external facts or business validation remain pending; do not wait indefinitely for approvals before producing useful documentation. Mark the draft accurately and make affected limitations visible in the relevant chapters and open-points page.
Use distinct labels such as `Partial draft — local review incomplete`, `Repository coverage reconciled — external confirmation pending`, and `Business validated` only when the corresponding evidence exists. If only business validation remains, say so. Never label the document approved or fully verified without actual recorded review. Never claim 'nothing can be missing' or '100% business correctness'.
State what was actually checked. If no application/test execution occurred, say 'Static source review; runtime behaviour not tested in this documentation exercise' in the validation statement. Existing tests can inform scenarios but are not proof that this work ran them.
H4. Maintainability
Record the source baseline and preserve stable IDs. After changes, analyse changed files and affected callers, shared dependencies, downstream outcomes and diagrams; do not update only the nearest paragraph. Reconcile new/deleted entry points and regenerate the consolidated document from canonical chapters. Source changes invalidate affected evidence and validation status until re-reviewed; they do not erase earlier review history.
<!-- END MDBGTW DOCUMENTATION CONTRACT -->
---
Prompt 1 — Initialise and discover
Use once to create the workspace and begin source discovery. If interrupted, Prompt 2 resumes it. This prompt must produce actual files.
```text
You are creating the MDBGTW as-implemented functional specification for incoming business analysts, business users and application support.

Read MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md completely, including the contract between BEGIN MDBGTW DOCUMENTATION CONTRACT and END MDBGTW DOCUMENTATION CONTRACT. Follow that contract throughout this task.

Read applicable repository instructions. Inspect the repository root and existing task outputs without changing application code or existing unrelated documentation.

1. Create docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md containing the full contract verbatim. Prefer extracting the text between the exact HTML comment markers with a safe local text operation, then verify the saved text matches that source section; do not summarise the contract. If a version already exists, compare it and preserve useful existing progress; do not reset completed work.
2. Establish the source baseline, including local source modifications and relevant untracked files. Record the enumeration scope, restrictions and any unavailable roots. Do not output secrets.
3. Enumerate the available projects and files. Reconcile solution membership with all project files, first-party source roots, scripts, SQL, UI and configuration areas. Classify generated/vendor/output folders with reasons. Every discovered file needs a manifest record; enumeration does not mean reviewed.
4. Create the required registers, STATE.md and BATCH_LOG.md. Use the contract's columns and stable IDs. Initialise unreviewed/partial states honestly. Ensure CSVs are valid and preserve one unique identity per source item.
5. Inspect enough entry-point registration and representative implementation to propose the initial business module/process map and dependency-based queue. Do not treat the proposed map or entry-point list as final. Discover actual APIs, jobs and message handlers rather than inventing them from prior knowledge.
6. Create the business landing page and a preliminary process catalogue containing only evidence-supported discoveries, clearly marked provisional. Create other chapters as real content becomes available; do not present empty templates as completed specifications.
7. Complete one bounded discovery slice. Record what was enumerated versus read, findings, potential business processes, external gaps and exact next tasks. Save partial discovery if a full census cannot fit this run.
8. Validate the manifests and local references that you created. Record counts and a checkpoint in STATE.md and BATCH_LOG.md.

Do not produce a superficial final specification during discovery. Do not stop at a proposed plan. Do not ask me to name the modules that can be discovered from source. Raise necessary questions while continuing independent review.

At the end report: baseline, inventory scope/counts, actual inspected slice, provisional process groups, saved outputs, important gaps and the exact next batch. Tell me to use Prompt 2 to continue. Do not claim complete coverage.
```
Prompt 2 — Continue the next bounded batch
Use repeatedly, including in a fresh chat. It handles remaining discovery, analysis and drafting. The short Continue message above invokes this prompt.
```text
Continue the MDBGTW functional documentation. This is execution of the next batch, not a request for a new plan.

Read docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md and STATE.md first. If either is missing, use Prompt 6 in MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md to recover them. Read the relevant registers and canonical chapters for the next queued scope. Do not rely on prior chat memory.

Check the source baseline and working tree. If application source changed, record affected paths and revalidation work before mixing new evidence into the old snapshot. Preserve documentation progress and unrelated edits. If changes are local and inspectable, handle them through a bounded baseline reconciliation; do not stop merely because documentation files changed.

Select the next dependency-ordered work item from STATE.md. Work at the current stage:

A. If discovery/inventory is incomplete, continue the census, classification and candidate entry-point discovery. Reconcile the missing scope. Record newly found roots and gaps. Then save an exact checkpoint.

B. If discovery is sufficiently reconciled for the selected area, trace one coherent functional slice from entry point to outcome across all relevant projects, shared rules, mapping, SQL and configuration. Read implementation bodies and consequential branches, not only signatures. If a dependency is missing, describe the visible boundary and record the missing evidence.

For that slice:
- Explain its purpose, actor/trigger, access, prerequisites, business inputs, defaults and validation.
- Document the ordered normal flow and every material alternative, rejection and failure path.
- Capture exact decisions, selections, calculations, statuses and information changes, with stable rule/process IDs.
- Trace exposed/consumed APIs, Kafka events/topics, batch work and later processing that this slice uses.
- Cover partial completion, timeout/fallback, retries, duplicates, skipped items, ordering and environment/feature conditions where they apply. Mark unknowns rather than making assumptions.
- Identify different enforcement at UI, API, job and message entry points.
- Update canonical business chapters, catalogues, data/rule/status tables and relevant diagrams. Write complete process explanations, not code summaries.
- Add evidence and traceability for every consequential claim. Keep code paths and symbols in control records only.
- Discover additional behaviours and enqueue them. Reuse shared rule IDs while documenting caller-specific differences.

C. If the source-analysis queue appears exhausted, perform the source-completion reconciliation before advancing to audit. Do not treat an empty queue as proof that all source was reviewed. Re-enumerate the relevant scope and check unreviewed files, unresolved registrations, orphaned entry points, missing API/job/topic records and untraced dependencies. Add work for gaps. If source review is reconciled, set the next stage to audit-and-repair and run a bounded audit slice under Prompt 3, or save that exact next action if this run is already full.

D. If STATE.md is already in audit-and-repair or publication, continue the corresponding next action from Prompt 3 or Prompt 4. Do not repeat discovery from the beginning.

Before ending every run:
1. Reconcile inspected source -> business behaviour -> canonical documentation, and claims -> supporting evidence.
2. Check the updated slice for unsupported assertions, contradictory rules, dangling IDs and applicable diagram/catalogue differences.
3. Update file/project/entry-point/behaviour states from actual work. Enumeration is not review; drafted is not code-reviewed.
4. Recompute raw counts from the registers. Keep external gaps and business validation separate.
5. Append BATCH_LOG.md and update STATE.md with the exact next files, IDs, ranges and unfinished branches. Save partial work if limits approach.

Make real progress and write files. Do not compress remaining unreviewed logic into generic prose. Report briefly: completed batch, business coverage added, outputs changed, gaps, current counts and next action. Never say the entire specification is complete because one process or project is done.
```
Prompt 3 — Audit coverage and repair gaps
Use when analysis looks complete, and repeat until local coverage and evidence are reconciled. A fresh chat is useful for this pass; it must still read the saved evidence and actual source.
```text
Audit the MDBGTW functional documentation as a sceptical reviewer. Read docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md, STATE.md and the saved baseline. Verify the result against actual source; do not accept the previous chat's completion claims.

Perform the audit in bounded batches, persisting remaining audit scope in STATE.md. Repair discovered documentation/evidence gaps where the source is available. Do not change application code.

1. Inventory reconciliation
- Compare a fresh file/project enumeration to the registers. Investigate source outside the solution and relevant ignored/untracked first-party areas. Explain additions, deletions and exclusions. Verify source baseline drift.
- Find every review-required local file still partial/unreviewed/blocked and inspect the missing scope. Challenge overly broad generated/vendor/technical-only exclusions.
- Verify that project completion derives from source/entry-point review, not a manually checked project list.

2. Behaviour and entry-point reconciliation
- Run fresh, varied searches for UI actions, API registrations/operations, outbound calls, job dispatch/schedules, Kafka producers/consumers/topics, SQL/procedure references, access checks, rules and feature/environment switches.
- Compare each discovered operation and executable process with its entry-point record and business specification. Investigate orphaned methods/handlers and uncertain registrations without assuming they are unused.
- Trace shared-rule callers and alternate paths. Ensure no material rule lives only in an overlooked helper, UI script, mapping, query or stored procedure definition.
- Reconcile every state transition and every API/message/job effect across catalogues and workflows. A topic can have several message types; a background process can be invoked in more than one way.

3. Evidence and accuracy
- Check every consequential documented claim has evidence that supports its exact condition/outcome. Validate IDs, path/symbol locations and baseline references. Evidence beside a claim is insufficient if it does not support it.
- Reopen representative complex paths, including at least a contract lifecycle path if present, an API path, a batch path and a Kafka path if present. Re-derive selection, branching, failure and partial/duplicate outcomes. This is additional assurance, not a substitute for full inventory review.
- Challenge statements about live schedules, external DB/package logic, deployment availability, retries, delivery guarantees and downstream success. Correct unsupported claims and add precise questions.
- Identify code/comment/test/old-document conflicts. Preserve actual as-implemented differences; do not rewrite them to match expected business intent.

4. Business usability and consistency
- Test whether a new BA can follow a complete journey without opening source or knowing project/class names.
- Identify missing definitions, generic filler, raw developer language, unexplained statuses, incomplete field/rule tables and disconnected catalogues.
- Verify every diagram arrow/state/condition against catalogues and evidence. Check readability and rendering separately if a renderer is already available.
- Verify error and support guidance describes real supported outcomes/actions rather than invented runbooks.

5. Mechanical integrity and reporting
- Check CSV integrity, stable/unique IDs, references, business links and chapter anchors. Use safe local scripts if useful; retain them under the control tools directory.
- Record audit findings, fixes and remaining scope in review-notes.md and BATCH_LOG.md.
- Recompute the six coverage dimensions defined by the contract. Publish raw counts, exclusions and external gaps. Do not remove difficult records to improve percentages.
- Update STATE.md. If any local review/evidence gaps remain, queue precise repair work. If local coverage is reconciled, queue Prompt 4 for publication while preserving external questions and pending human validation.

Return a concise audit result that distinguishes repaired findings, remaining local gaps, external evidence gaps, business validation status and checks actually performed. Do not call a source review business approval or runtime verification.
```
Prompt 4 — Assemble the business library and full specification
Use after audit, or earlier to create an accurately labelled partial draft. Publication must not conceal incomplete review.
```text
Assemble the current MDBGTW functional documentation into a reviewable business library and a complete consolidated functional specification.

Read docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md, STATE.md, baseline, coverage records and audit findings. Determine the correct publication status from actual evidence. If local review remains incomplete, publish only as a clearly labelled partial draft and retain the queue; do not claim completion.

1. Finish the business reading structure in docs/mdbgtw-functional. Use the discovered module/process map, not project names as chapters. Include a new-joiner reading route and task-based navigation.
2. Ensure complete, connected explanations of all documented modules, workflows, rules, information flows and data ownership. Preserve exact decision tables, lifecycle transitions, inputs, validations, API/message/job catalogues and failure/partial/retry/duplicate outcomes. Do not shorten important detail to make the document look concise.
3. Place the business system landscape near the beginning. Embed relevant workflow, lifecycle and message/job diagrams in the chapters. Label uncertain/external boundaries accurately. Keep source Mermaid files alongside the library and avoid unreadable giant diagrams.
4. Provide a glossary, a business data/reference-data dictionary, a role/action/visibility matrix, and a business-readable open-points/validation chapter based on actual evidence. Include only applicable capabilities; do not invent absent features.
5. Remove developer explanations, code snippets, source paths and internal analysis from business chapters. Keep rule/process/exchange IDs, business identifiers and useful topic reference names with plain-language explanations. Preserve the separate developer evidence records.
6. Generate docs/mdbgtw-functional/MDBGTW_Functional_Specification.md from the canonical chapters, containing their FULL content in a sensible reading order, not a summary or list of links. Include all module/workflow chapters and diagrams; do not include the consolidated file recursively. Rewrite internal links/anchors so they work in the consolidated file. Ensure heading anchors/IDs remain unique and cross-references resolve.
7. Mark the consolidated document as a generated publication and document its regeneration method. Where useful, create a small local consolidation/check script under docs/mdbgtw-spec-control/tools. Do not create a second manually maintained source of truth.
8. Check standalone chapter navigation, consolidated links, catalogue completeness, matching rule/status names and diagram references. Render diagrams locally only if tooling is already available; otherwise state that rendering was not checked. Create additional Word/PDF exports only if explicitly requested or readily supported without installations; never claim unavailable exports.
9. Include a validation statement: source baseline/date; static review scope; counts and material limitations; external facts still requiring confirmation; actual business validation status. Do not imply this is the currently deployed production behaviour unless that was separately verified.
10. Create a grouped review agenda from open questions for business/BA, application support, integration owners and scheduler/DB owners as applicable. Do not assign named owners, due dates or approvals without evidence. Continue to make the draft useful without waiting for those answers.
11. Update STATE.md and BATCH_LOG.md with files produced, checks performed, publication status, remaining work and the future maintenance command.

Report the main business entry point, consolidated document, actual coverage/status and any material unresolved areas. Do not say 'nothing is missing' or 'approved' without the corresponding evidence.
```
Prompt 5 — Maintain the specification after source changes
Use whenever the implementation changes, or include it in your normal PR documentation process. This prompt creates local documentation changes; it does not open or publish a PR.
```text
Update the MDBGTW functional documentation to reflect the current source changes.

Read docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md, STATE.md and the previous baseline. Determine the actual diff from the documented baseline to the current checkout, including relevant local/untracked changes. Do not assume HEAD~1 or the most recent PR contains all undocumented changes.

1. Record a new candidate baseline and identify changed/added/deleted/renamed first-party files, configuration, SQL, UI, APIs, jobs and event/message definitions. Preserve existing IDs and review history. If the previous baseline cannot be reconstructed, say so and use a fresh reconciliation of the affected scope rather than claiming an exact delta.
2. Analyse impact through callers, shared rules, data mappings, state transitions, API/message exchanges, batch selection and background effects. Include indirect consumers of a changed shared rule. Distinguish purely technical changes from observable functional changes with evidence.
3. Reopen affected evidence and invalidate affected code-review/business-validation states. Unaffected recorded confirmations can be retained only with a justified impact assessment. Do not mark changed behaviour business-approved automatically.
4. Update canonical business chapters, examples, catalogues, glossary and diagrams in bounded batches. Preserve the separation between business prose and developer evidence. Track removed behaviour with a history note rather than silently reusing its ID for something else.
5. Reconcile new/deleted entry points, files and dependencies. Update the inventories and raw counts; retain unresolved external/configuration gaps.
6. Run a focused source/evidence/consistency audit for all affected paths. Escalate to broader review if the impact boundary cannot be established safely.
7. Regenerate the consolidated document from canonical chapters and validate references. Keep publication status accurate during partial updates.
8. Write a business-readable change summary explaining what users/connected systems observe differently and which processes are affected. Include unresolved business-intent discrepancies; do not report unverified expected improvements as facts.
9. Save STATE.md and BATCH_LOG.md with the current baseline, completed/remainder scope and next exact action.

Do not modify application code, run integrations or publish changes. If the delta is too large for one run, complete a bounded slice and leave the rest queued for Prompt 2.
```
Prompt 6 — Recover or resume without chat history
Use if a chat loses context, progress files are incomplete, or Copilot seems to restart rather than continue.
```text
Recover the MDBGTW functional documentation task from its saved files. Do not rely on chat history and do not reset existing work.

1. Read MDBGTW_Functional_Documentation_Copilot_Prompt_Pack.md and any existing docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md. Restore the saved contract from the pack if missing. Preserve existing progress and record any contract differences.
2. Read STATE.md if present, then baseline.json, the latest relevant BATCH_LOG.md entries, manifests, coverage/traceability records, open questions and affected canonical chapters. Read only the relevant slices of large registers.
3. Verify the current source baseline and reconcile missing/inconsistent records. A chapter's existence does not prove source review. Do not mark review complete based on prose or a prior chat claim.
4. Reconstruct the actual stage, coverage counts and next dependency-ordered tasks. Keep incomplete source paths, external gaps and pending business validation visible.
5. Write a repaired STATE.md with the exact next scope and resume point. Append a recovery entry to BATCH_LOG.md explaining what was verified and what could not be recovered.
6. Execute the next bounded batch using Prompt 2, or the appropriate audit/publication step if analysis is reconciled. Do not stop after describing how recovery would work.

Report briefly what was recovered, what remains uncertain, the batch completed and the saved next action.
```
---
What a useful outcome looks like
A new BA should be able to answer the following using only the business library, with open points explicitly identified where evidence is unavailable:
What business tasks does MDBGTW support, and what belongs to CORE or another system?
How does a contract or other main business record move through its lifecycle?
Who can perform each action, and why might an action be hidden, unavailable or rejected?
Which fields are required, where do values come from, and which rules change an outcome?
What is saved immediately, what happens later, and what does completion actually mean?
Which APIs does MDBGTW expose and consume, for what business purpose and under which conditions?
Which Kafka topics/events are used, what do the messages mean, and what happens when processing fails or is repeated?
What does each batch job select, change and send? What happens on empty, partial, failed or repeated runs?
Which system owns each piece of information, and why might systems temporarily disagree?
What support actions are actually available, and which operational facts still require confirmation?
Behind that readable library, you should be able to select any documented rule or exchange and find the supporting code baseline. You should also be able to select any first-party source file or entry point and see whether it was reviewed, what business behaviour it contributes, or why it has a justified non-functional classification.
Suggested review checkpoints
Do not wait for the entire repository to be documented before checking quality. Review the first completed end-to-end business process with a BA/support reader. If it is too technical or misses important decisions, correct the contract/templates before repeating that style across all modules.
A useful second checkpoint is one asynchronous path: a job or message-triggered process. Check that the document explains selection criteria, partial completion and the difference between sending information and confirmed downstream success.
The final business review should confirm terminology, intent, operational facts and disputed behaviours. It should not be asked to discover which source files Copilot forgot; that is the purpose of the inventories and audit gates.
Optional ongoing repository instruction
After the initial library is established, you may manually merge the following short instruction into your existing repository guidance. Preserve all existing content and follow your team's normal review process. This is optional; the workflow does not modify global instructions automatically.
```text
When an implementation change affects MDBGTW business behaviour, assess its documentation impact using docs/mdbgtw-spec-control/DOCUMENTATION_CONTRACT.md. Update the affected canonical chapters under docs/mdbgtw-functional and their separate evidence/coverage records, including indirect callers of shared rules. Regenerate the consolidated specification using its documented method. Keep business prose non-technical and record unresolved business/configuration questions. Do not mark changed behaviour business-approved without actual review. Technical-only changes may have no business-text change, but record the impact assessment and update affected baseline/evidence references as needed.
```
Copilot setup reference
GitHub's documentation describes repository custom instructions and reusable prompt files. Keeping this pack as a normal attached Markdown file avoids depending on a particular prompt-file UI or modifying existing repository instructions. If your team later packages the prompts as `.prompt.md` files, preserve their explicit contract/state reads.
Official reference: https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/customize-copilot/configure-custom-instructions/add-repository-instructions-in-your-ide
