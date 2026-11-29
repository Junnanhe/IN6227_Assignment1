
Update the scope of the MDBGTW functional documentation.

This instruction overrides the earlier requirement to document
every project.

EXCLUDE projects whose names match either condition,
using case-insensitive matching:

1. Starts with Loris.MDBGateway.Misc
   OR starts with Loris.MDBGTW.Misc

2. Contains "Test" anywhere in the project name.

Examples covered:
- Loris.MDBGateway.Misc.*
- Loris.MDBGateway.Test
- Loris.MDBGateway.TestAPI
- Loris.MDBGateway.Tests2
- Loris.MDBGateway.TestRunner.Web
- Loris.MDBGateway.TestRunner.Web.Tests
- Loris.MDBGateway.UI.Test
- Loris.MDBGateway.UI.UnitTest
- Loris.MDBGateway.Mock.TestKafkaConsumer1
- Loris.MDBGateway.Mock.TestKafkaPublisher
- UnitTest

Apply these rules to project names, not arbitrary filenames or
business terms occurring inside an included project.

ACTIONS:
1. Read the documentation contract, STATE.md and current registers.
2. List all matching projects and record them as explicitly
   excluded by user scope decision.
3. Update the documentation contract, projects/files registers,
   exclusions register, STATE.md and remaining-work roadmap.
4. Remove excluded-project work from the upcoming batch queue.
5. Recompute coverage using the remaining in-scope projects/files.
   Report original totals, excluded totals and new in-scope totals
   separately. Do not mark excluded files as reviewed.
6. Preserve previous evidence and review history. Archive any
   standalone documentation solely about excluded projects and
   remove it from business navigation and publication inputs.
7. Retain business behaviour belonging to included projects.
   If it depends on an excluded project, document that dependency
   as a scope boundary without deeply reviewing the excluded code.
8. Update BATCH_LOG.md with the scope change and save a new
   checkpoint/resume message.

Do not delete project folders, edit the solution, change application
code, or execute applications/jobs/tests.

Finish with:
- Exact projects excluded.
- Revised review counts.
- Remaining projects/work areas.
- Next queued batch.

Do not start another analysis batch until this scope update is saved.
