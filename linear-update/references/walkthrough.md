# Implementation Walkthrough · Revision N

Use this structure for the exact comment payload. Omit empty optional sections; never omit verification gaps or review instructions.

## Summary

Explain the delivered behavior and user impact in two or three sentences.

## Approach

Describe the core implementation, module responsibilities, data flow, and important tradeoffs. Link an ADR when needed; avoid a file inventory or prose translation of the diff.

## Verification

Map each original AC by its text or stable reference to developer evidence. Report `verified`, `failed`, or `not verified`; these are evidence labels, not product acceptance or checked AC boxes. Give actual commands, environment, results, and relevant artifacts. Never claim a check ran merely because it was planned.

Separate completed checks, unverified items, and known issues. Identify which remaining work is required developer verification versus user acceptance. Required developer gaps block an In Review transition; pending user acceptance is expected at In Review.

## Review Guide

Give reproducible steps, expected observable outcomes, prerequisites, and important boundaries for the user's acceptance review.

## References

Identify the actual commit or PR containing the delivery and supporting evidence. Do not invent a reference; a missing delivery reference keeps the review-transition draft incomplete.

## Revisions after review

For revision 2 and later, link the previous walkthrough and summarize failed criteria, fixes since that attempt, additional checks, and what needs retesting. Do not overwrite the original or repeat unchanged explanations unnecessarily.

End the payload with the exact stable operation marker required by the patch document.
