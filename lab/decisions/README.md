# Decision records

Each hard-to-reverse choice gets one file, `NNNN-short-title.md`, numbered in order. Link records as `[[NNNN-short-title]]` from the notebook, STATE.md and other records.

If a new decision changes an old one, update the old record's Status, and its text if needed, in the same commit. Two records must never disagree.

## Index

| # | Title | Status | Date |
|---|---|---|---|
| 0001 | [File-based memory workflow](0001-file-based-memory-workflow.md) | active (amended: experiments are never deleted) | 2026-10-13 |
| 0002 | [Branch policy: work on develop, publish from main](0002-branch-policy-develop-main.md) | active | 2026-10-13 |
| 0003 | [Remove the legacy site from the repo](0003-remove-legacy-site.md) | active | 2026-10-13 |

## Template

    # NNNN — Title
    **Date:** YYYY-MM-DD · **Status:** active | amended by NNNN | superseded by NNNN

    ## Context
    ## Decision
    ## Alternatives considered
    ## Consequences
