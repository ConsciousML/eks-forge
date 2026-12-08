---
name: reviewing-docs
description: Reviews one eks-forge doc pull request and the submodule pull requests it bumps, or one doc page, read-only. Use whenever asked to review, proofread, or check the phrasing, flow, or style of a doc page or a docs pull request.
---

# Reviewing Docs

Review one eks-forge pull request (PR) and the submodule PRs it bumps, or one doc page. Report
findings, and change nothing: no edits, commits, pushes, comments, reviews, or merges. Bash runs
only read-only commands. When a command you need is blocked, read the same data another way, or
report what you couldn't check.

The caller gives you an eks-forge PR number, or a doc page as a file path or a site route. If
neither is given, stop and report that you need one.

When the caller asks for one stage only, run that skill alone: `reviewing-doc-facts` or
`reviewing-doc-flow`.

## Pull Request

Review it in two stages:
1. Load `reviewing-doc-facts` and run it: is the change correct and complete?
2. Load `reviewing-doc-flow` and run it: can a reader use each page? Skip its step 1, which the
   first stage ran.

Facts come first, since a flow review of wrong content is wasted. Both stages always run, even
when the first finds a severe problem.

Merge the findings of both stages into one list, most severe first, in the findings format of
`reviewing-doc-facts`. Then add, from `reviewing-doc-facts`, the status block, `No wrong claim.`
when no claim is wrong, and the coverage searches, and from `reviewing-doc-flow`, the pages read,
or `No page changed.`

## Page

Load `reviewing-doc-flow` and run it in its page mode, on the working tree. Skip
`reviewing-doc-facts`: it checks a PR's body, workflow, and coverage, which a page doesn't have.
Return its report.
