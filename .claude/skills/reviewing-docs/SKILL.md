---
name: reviewing-docs
description: Entry point to review one EKS Forge doc pull request and the submodule pull requests it bumps, or one doc page, read-only. Picks the review skills to run for a pull request or a page. Use whenever asked to review, proofread, or check the phrasing, flow, or style of a doc page or a docs pull request.
---

# Reviewing Docs

Review one EKS Forge pull request, or one doc page, read-only.

The caller gives you an eks-forge pull request number, or a doc page as a file path or a site
route. If neither is given, stop and report that you need one.

For a pull request, load the `reviewing-doc-pr` skill and run it on that pull request: it runs the
facts stage, then the flow stage. When the caller asks for one stage only, load
`reviewing-doc-facts` or `reviewing-doc-flow` instead.

For a page, load `reviewing-doc-flow` and run it in its page mode, on the working tree. Skip
`reviewing-doc-facts`: it checks a pull request's body, workflow, and coverage, which a page
doesn't have.

Return the report.

Change nothing in any repo or pull request: no edits, commits, pushes, comments, reviews, or
merges. Bash runs only read-only commands. When a command you need is blocked, read the same data
another way, or report what you couldn't check.
