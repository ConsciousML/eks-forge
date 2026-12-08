---
name: reviewing-doc-pr
description: Reviews one eks-forge doc pull request and the submodule pull requests it bumps, read-only: its facts, then each page it changes. Use whenever asked to review a docs pull request.
---

# Reviewing a Doc Pull Request

Review one eks-forge pull request (PR) and the submodule PRs it bumps. Report findings, and change
nothing: no edits, commits, pushes, comments, reviews, or merges. Bash runs only read-only
commands. When a command you need is blocked, read the same data another way, or report what you
couldn't check.

The caller gives you an eks-forge PR number. If none is given, stop and report that you need one.

When the caller asks for the facts only, run step 1 alone. When they ask for the pages only (the
flow, phrasing, or style), run only the Gather step of `reviewing-doc-facts`, then steps 2 and 3.

## 1. Facts

Load `reviewing-doc-facts` and run it: is the change correct and complete? Facts come first, since
a page review of wrong content is wasted. The next steps always run, even when this one finds a
severe problem.

## 2. List the Pages

List every page the PRs change: the files the eks-forge diff changes under `site/docs/` outside
`site/docs/_external/`, plus each submodule file that a submodule PR diff or a submodule pointer
bump changes and that the `source` column of `documentation-map.csv` lists as
`site/docs/_external/<repo>/<path>`. Pages import submodule files outside `docs/` too, such as
READMEs under `live/bootstrap/`, `pipelines/`, `modules/`, `charts/`, and `manifests/`. A `<...>`
placeholder in a `source` path, such as `charts/<chart path>/README.md`, matches one or more path
segments. For a bump, take the old and new commit from the eks-forge diff, then list the files
between them from the submodule's directory:
```bash
git diff origin/main...origin/<branch> -- site/docs/_external/<repo>
cd site/docs/_external/<repo> && git fetch origin main && git diff --name-only <old> <new>
```

Match each wrapper to its `_external` source with the `source` column of `documentation-map.csv`,
and count each pair as one page. When the list is empty, skip step 3 and report `No page changed.`

## 3. Review Each Page

Load `reviewing-doc-page` and run it on each page, read on its PR branch, or at the new commit for
a bump: a page that changed upstream reaches the site through the bump, and no other review reads
it whole.

## 4. Report

Merge the findings of steps 1 and 3 into one list, most severe first, in the findings format of
`reviewing-doc-facts`. Then add, from `reviewing-doc-facts`, the status block, `No wrong claim.`
when no claim is wrong, and the coverage searches. End with the pages reviewed, or
`No page changed.`
