# Common Sprint GitHub Submission Specification

GitHub is the authoritative engineering record; Blackboard records submissions and grades. The specific grading requirements are [Sprint 1](course/expectations/sprint-1-github.md), [Sprint 2](course/expectations/sprint-2-github.md), and [Sprint 3](course/expectations/sprint-3-github.md).

## Deadlines (Central time)

- Presentation PDF: **Monday of the presentation week, 1:45 PM**, for every team, including teams presenting Wednesday.
- Other assignments: **Wednesday of their scheduled week, 11:59 PM**.
- Sprint GitHub deliverable: Wednesday of the presentation week at **11:59 PM**, unless an instructor-announced exception applies. Confirm the final Sprint 3 deadline in Blackboard because of the academic calendar cutoff.
- Submit the Monday version of the presentation PDF to Blackboard; preserve that submitted PDF in the sprint's repository directory. Do not silently replace it with a later revision.

## Repository organization

For each sprint use `course/iterations/iteration-N/` (N = 1, 2, 3):

```text
iteration-N/
  presentation.pdf
  planning.md
  review.md
  retrospective.md
  evidence.md
  views/
    product-backlog.png
    iteration-planning.png
    iteration-results.png
    team-contributions.png
    engineering-quality.png
    decisions-investigations.png
    remaining-backlog.png
```

### During planning

Record the sprint goal, sponsor planning notes, selected work, responsibilities and scope decisions in planning.md. Capture `views/iteration-planning.png` immediately after planning. Keep this original planning screenshot unchanged.

### Throughout the sprint

Keep actual work in Issues and Project; assign work, keep status accurate and link verifiable completion evidence. Work in branches and PRs for substantive changes; complete PR template and demonstrate testing/verification. Use specific, meaningful commits. All scheduled stand-ups have a separate labeled, dated Issue; each participating student authors their own contemporaneous comment with prior commitment/outcome, completed work and specific evidence, next commitment, blockers/help and applicable AI verification. Close completed meeting Issues. Most new development work should reference distinct relevant PRs/commits or relevant non-code evidence. No stand-ups in presentation weeks or spring break.

### At the sprint submission deadline

Capture the six required views using their saved filters and the current iteration. Capture the Current Iteration a second time as the results snapshot. Save the actual screenshot files in the corresponding iteration's `views/` directory. Include visible view name, relevant fields, filter, issue titles/IDs, assignees, and statuses. If a view spans more than one screen, take consecutively named screenshots (e.g. `product-backlog-01.png`, `product-backlog-02.png`); don't omit rows or hide incomplete/blocked work. An empty Decisions & Investigations view is valid if it accurately reflects project state. Record capture dates/times and view URLs in evidence.md. Avoid secrets and confidential information in screenshots.

- [ ] Repository URL and GitHub Project URL; verify instructor/TA access.
- [ ] Required view screenshots, including planning and results, committed in `views/`.
- [ ] Links to **every scheduled formal stand-up Issue** for the sprint, with individual comments.
- [ ] planning.md, review.md, retrospective.md (Keep / Problem / Change / Action), evidence.md.
- [ ] Monday-submitted presentation PDF, `presentation.pdf`.
- [ ] Current handoff documentation under docs/ according to sprint-specific requirements, plus source/tests and relevant evidence.
- [ ] Capture results before replanning unfinished work. Done means criteria met with evidence; incomplete and blocked work stays visible.
- [ ] Commit and push the final sprint state, then create/push the exact annotated tag; submit the repository and tag link through Blackboard.

## Tag each sprint deliverable

```bash
# After committing/pushing the sprint deliverable to the designated branch:
git tag -a sprint-1-deliverable -m "Sprint 1 deliverable"
git push origin sprint-1-deliverable
```

Use exactly `sprint-1-deliverable`, `sprint-2-deliverable`, and `sprint-3-deliverable`. Do not move or delete submitted tags. Correct later deficiencies in subsequent commits. The tag freezes committed repository files, including screenshots, but not live GitHub Project fields, Issue edits, PR metadata or stand-up comments. Link original evidence in evidence.md. Missing tags are required corrections; grading follows the approved rubric.

## Final submission

For Sprint 3, also submit a single [final ZIP containing the tagged repository, documents and actual video file](course/expectations/final-zip.md) through Blackboard. The ZIP is a portable copy of the final deliverable, not a substitute for the GitHub tag.
