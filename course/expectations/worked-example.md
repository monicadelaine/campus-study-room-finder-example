# Worked Example — From Expectation to Evidence

The Campus Study Room Finder baseline implements building, capacity and feature filtering. Floor filtering is intentionally absent; this hypothetical enhancement is a teaching example, not a mandated project or a claim that the feature is implemented.

| Artifact | Example |
| --- | --- |
| Sponsor/user need | As a student, I want to find study rooms on a particular floor so I can choose one near my class. |
| Acceptance criteria | Selecting a floor returns only matching rooms; no floor selection preserves current behavior; combinations with existing filters still work; invalid/missing values behave as documented. |
| Backlog issue | Feature issue describing need and criteria; prioritize, assign and move into Iteration. |
| Planning | Agree to the feature or a testable subset with sponsor; record scope and expected verification. |
| Stand-up | Student explains previous commitment and actual new work; links specific PR or commit; records next work and blocker. An investigation can link a specific report. |
| PR | Reference issue; describe change and reason; include tests for criteria, actual results, documentation changes and material AI assistance/verification. |
| Review/results | Record actual merge and verified behavior. If criteria not met, keep issue open or split remaining work with explanation. Capture Plan versus Results. |
| Handoff docs | Update user guide for floor filter; update development/testing guidance; record limitations. |
| Final feature assessment | Match actual integrated behavior to agreed criteria; demonstrate and link tests; record sponsor feedback and remaining work. |

Correct process alone does not make floor filtering a completed feature. Conversely, a working floor filter is not proof that the team maintained its backlog, stand-ups, PRs or documentation. This is why GitHub sprint grades and final software grades are separate.
