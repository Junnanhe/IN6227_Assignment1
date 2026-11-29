Update the scope exclusions for the MDBGTW functional documentation.
Complete this scope update before doing further source analysis.

Read these files under docs/mdbgtw-spec-control/:
- DOCUMENTATION_CONTRACT.md
- STATE.md
- projects.csv and files.csv
- exclusions.csv
- The latest relevant BATCH_LOG.md entries

This explicit user scope change overrides the previous requirement
to document every project.

EXCLUSION RULES
Exclude a project if its name matches ANY condition below.
Use case-insensitive matching:

1. Starts with "Loris.MDBGateway.Misc"
   OR starts with "Loris.MDBGTW.Misc".
2. Contains "Test" anywhere.
3. Contains "Mock" anywhere.

This includes UI.Test, UI.UnitTest, UnitTest, TestAPI,
TestRunner projects, mock projects and all matching Misc projects.

Match project names, not arbitrary filenames, folders or business
terms within an otherwise included project. Exclude all files
belonging solely to matching projects.

REQUIRED ACTIONS
1. Identify and list every matching project using the actual
   project inventory and project definitions.

2. Record each exclusion as:
   "Excluded by explicit user scope decision: Misc/Test/Mock."

3. Update DOCUMENTATION_CONTRACT.md, projects.csv, files.csv,
   exclusions.csv and affected behaviour/entry-point records.
   Preserve existing IDs, evidence and review history.
   Mark excluded records as out of scope, not reviewed or complete.

4. Remove excluded-project tasks from all pending work, including
   BAT-013 and subsequent queued batches.

5. Preserve completed work. Archive standalone chapters or sections
   solely describing excluded projects, and remove them from the
   business navigation and consolidated-publication inputs.

6. Retain business behaviour belonging to included projects.
   Where an included process depends on an excluded project,
   describe the visible dependency and scope boundary.
   Do not deeply review the excluded implementation.
   Do not exclude a shared file still used by an included project
   merely because an excluded project also uses it.

7. Recompute coverage from the updated registers. Report separately:
   - Original project/file totals.
   - Excluded project/file totals.
   - Remaining in-scope totals.
   - In-scope reviewed, partial, unreviewed and blocked counts.
   Keep unresolved external facts and business validation separate.

8. Rebuild the remaining-work roadmap and BAT-013 scope.
   If BAT-013 has no in-scope work remaining, record it as removed
   by the scope change and identify the next in-scope batch.
   Preserve existing batch IDs and history.

9. Update STATE.md, BATCH_LOG.md and relevant review notes.
   Run the existing documentation consistency checks.
   Save the exact next action and a revised ready-to-paste
   resume message that preserves these exclusions.

RESTRICTIONS
Do not delete project folders, remove projects from the solution,
change application code/configuration, execute applications/jobs/
integration tests, commit or push.

Do not start BAT-013 or another source-analysis batch during this run.

Finish by reporting:
- Exact project names excluded.
- Revised coverage counts.
- Remaining in-scope work areas.
- The next batch and its revised scope.
- Files changed and checks performed.
- The ready-to-paste continuation message.
