# Final Project ZIP — Submission Checklist

Submit **one ZIP file** containing the final GitHub repository files from `sprint-3-deliverable`, the completed documents, and the actual project video. Also push the annotated tag and submit the repository/tag link as instructed. Use the final deadline confirmed in Blackboard.

## Required contents

- Tagged final source code, tests, README, required project assets and safe configuration examples; no secrets, private data, dependency/build caches or local credentials.
- Complete `docs/` handoff documentation, including assigned student documents, testing and security materials.
- Complete `course/` records, all three iteration directories, presentation PDFs, required Project view screenshots, planning/review/retrospectives and evidence indexes.
- Actual final playable video file, preferably MP4, for example `project-video.mp4` at the ZIP root. A URL or placeholder alone is not sufficient.
- Any required final feature assessment, setup/run instructions and known limitations; clearly identify the tagged version.

## Create the ZIP

1. Commit the final repository state; push `sprint-3-deliverable` as described in [common submission](../../ITERATION-SUBMISSION.md).
2. Download the ZIP for the **tag**, not the current moving main branch, or from a local clone run:

```bash
git archive --format=zip --output=project-sprint-3-deliverable.zip sprint-3-deliverable
```

3. Extract the archive and add the actual video file if the video is not already included. If the video or other large artifacts are stored outside Git, include the actual approved files in the ZIP rather than links or LFS pointer files. Do not modify tracked documents/code in the extracted archive; update the repository before tagging instead.
4. Re-compress the final folder, open the resulting ZIP, verify documents and screenshots open, verify that the video plays, and check that all expected files are present and no confidential materials/credentials were included.
5. Upload the final ZIP to Blackboard, and supply the repository and exact tag link. If the ZIP exceeds the allowed upload size, ask the instructor for an approved submission method; do not substitute a link without approval.

The GitHub snapshot is the exact tagged tracked content, plus the video (and approved large artifact files as applicable). A ZIP is not a full Git-history or GitHub Project database backup; screenshots and evidence links capture the required state. If the project uses submodules or externally stored assets, include the actual required approved content needed for handoff.
