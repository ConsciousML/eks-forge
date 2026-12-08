---
name: reviewing-doc-page
description: Reviews one EKS Forge doc page, read-only, and checks a reader can use it, by its Diataxis type: its flow, its writing style, and its structure and links. Use whenever asked to review, proofread, or check the phrasing, flow, or style of a doc page.
---

# Reviewing a Doc Page

Check that a reader can use one doc page: its flow, its writing style, and its structure and
links. Report findings, and change nothing: no edits, commits, pushes, comments, reviews, or
merges. Bash runs only read-only commands. When a command you need is blocked, read the same data
another way, or report what you couldn't check.

The caller gives you a page, as a file path or a site route, and where to read it: the working tree
by default, or a branch or commit when `reviewing-doc-pr` calls you. If no page is given, stop and
report that you need one.

Load `writing-doc-with-diataxis`, `aligning-doc-prose`, `cross-repo-aggregated-docs`,
`documentation-map`, and `linking-doc-pages`.

## 1. Read the Page

Find the page's row in `documentation-map.csv` by its route or `source`. Read both the wrapper and
its `_external` source in full, not only a diff.

## 2. Flow

Read the page as its reader would, in order, and check it against its `diataxis-tag`:
- **tutorial:** a beginner can follow it end to end. Each step uses only what earlier steps
  produced, and every step shows a visible result.
- **how-to:** one task. The prerequisites are stated up front. The steps follow the order of the
  real workflow, no step assumes a later one, and every section serves the task.
- **explanation:** it answers why, builds from context to detail, and doesn't turn into steps or
  reference.
- **reference:** complete, consistent and easy to scan, with no instructions or reasoning mixed in.

## 3. Writing Style

Read the siblings with the same `diataxis-tag`, following wrappers to their `_external` source.
Check the prose of the page against `aligning-doc-prose` and those siblings, bullet by bullet.
Report every idiom or metaphor as a finding, with a literal rewrite (see the Rules of
`aligning-doc-prose`), even when a sibling uses the same phrasing.

## 4. Structure and Links

- Report where the page breaks the structure of its siblings.
- Check every link against `linking-doc-pages`.
- Check the front matter against `<documentation_map>` in `system.xml`: `title` (or an H1),
  `diataxis-tag`, and `description` are set, and the description still matches the page.

## 5. Report

List the findings, most severe first, in the findings format of `reviewing-doc-facts`. For each
break in flow, name the section and what a reader would get stuck on:
```
<repo>:<file>:<line>: <section>: <what's wrong, and what a reader gets stuck on>. Checked against <the rule>.
```

Then list the files read: the wrapper, its source, and the siblings.
