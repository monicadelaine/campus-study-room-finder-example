# Campus Study Room Finder — Spring 2027 Senior Design Example (review draft)

The repository demonstrates the complete engineering workflow:

**Issue → Project planning → branch → tests → implementation/documentation → Pull Request → review/checks → merge → Done**

## Course expectations — start here

- [Grade-to-expectation guide for every assessed item](CS495_Deliverable_Descriptions.md)
- [Preliminary setup and presentation](course/expectations/preliminary.md)
- [Sprint 1 GitHub](course/expectations/sprint-1-github.md) · [Sprint 2 GitHub](course/expectations/sprint-2-github.md) · [Sprint 3 GitHub](course/expectations/sprint-3-github.md)
- [Presentation expectations](course/expectations/presentations.md) · [Final software feature assessment](course/expectations/final-software.md) · [Assigned documentation](course/expectations/assigned-documentation.md)
- [Common submission checklist](ITERATION-SUBMISSION.md) · [Worked issue-to-evidence example](course/expectations/worked-example.md)

Spring instructions are a review draft; approved Blackboard criteria and assignment deadlines govern. The example application remains a clean baseline, not a finished semester project. Fall materials are preserved in the archival version.

## Project Goal
Help students identify study rooms based on location, group size, and desired features.

## Project Status
Baseline example. The building, capacity, and feature filters work and are covered by automated tests. The `floor` enhancement is intentionally absent so it can be demonstrated live.

## Major Features
- Filter rooms by building
- Filter by minimum capacity
- Filter by desired feature

## Project Management
Use the linked GitHub Project as the living Product Backlog and iteration-management record. Run `setup-student-github.sh` to create the standard labels, fields, and submission views.

## Documentation — Handoff
Durable documentation intended for users, sponsors, future developers, deployers, and maintainers lives under [`docs/`](docs/):
- [Development Guide](docs/development-guide/)
- [User Guide](docs/user-guide/)
- [Deployment Guide](docs/deployment-guide/)
- [Testing Plan](docs/testing/test-plan.md)
- [Project Handoff FAQ](docs/faq/)
- [Security](docs/security/)
- `docs/decisions/`, `docs/investigations/`, and `docs/recommendations/` as needed

## Course / Process Records
Semester-specific records live under [`course/`](course/):
- preliminary presentation PDF under `course/presentations/`
- sprint presentation PDF, planning, review, retrospective, evidence index, and required GitHub Project screenshots under `course/iterations/iteration-N/`

These records remain in version control for grading/history but are separate from the handoff documentation set. Formal stand-ups are GitHub Issues/comments, not Markdown files.

## Testing
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pytest -q
```

## Iteration Submission Tags
At each deadline create and push an annotated tag:
- `sprint-1-deliverable`
- `sprint-2-deliverable`
- `sprint-3-deliverable`

Do not move/delete a submitted tag. The tag freezes repository files, including screenshots saved with the iteration. The final [ZIP](course/expectations/final-zip.md) includes the tagged repository, completed documents and actual video.

Sprint 3: initial tagged ZIP due Friday April 23, 11:59 PM Central; penalty-free updates through Monday April 26, 1:45 PM Central. Use `sprint-3-deliverable-update` for a revision; retain the original tag.
