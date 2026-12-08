---
name: aligning-doc-prose
description: Use whenever asked to rework, rephrase, reword, or fix the phrasing of a doc page or any passage of one (any .md or .mdx under site/docs/, including _external sources), even a single sentence.
---

# Aligning Doc Prose

A page's first draft is never aligned, even when it was written in the references' style. Run this
pass on every page written or edited, before any build or commit:
- Read the closest tagged examples again now, starting with the siblings in the same category.
- Go through the page bullet by bullet, in order, and align each one with its closest reference
  passage, with one Edit per bullet. Keep its content.

## Rules

These rules apply to every passage, and take precedence over the references: when a reference
passage breaks one, align with its structure, not with its wording.

- **No idioms or metaphors.** Use literal words: say what happens, to what. Established technical
  terms are fine, such as error budget burn, scale out, cold start, drain, or spot reclaim: a term
  qualifies when the tool's own docs or the SRE literature use it.

  | Figurative | Literal |
  |---|---|
  | to see how it holds and scales before real users find out for you | to see how it holds and scales before real users reach its limits |
  | so the latency breaks before the end of the run | so latency exceeds the SLO's threshold before the run ends |
  | this test never moves them | an SLO measured at the ALB doesn't count these requests |
  | an SLO measured at the load balancer never sees the load | an SLO measured at the load balancer doesn't count k6's requests |
  | The trade-offs are on your side. | Your machine and its network cap the rate k6 can send. |
