---
name: kompas-troubleshooting-memory
description: "Look up KOMPAS-3D errors in BB memory before retrying and save verified CAD/API workarounds for future threads. Use with the memory skill when a CAD operation fails or a workaround is verified."
---

# KOMPAS troubleshooting memory

This skill adds CAD policy to the generic `memory` skill. Read that skill for
the `bb_memory` tool, commands, scopes and record format.

## Task files are not memory

Workflow files such as research.md and proposal.md, and CAD notes attached to a
working model, hold the state and deliverables of the current task. They do not
replace BB memory. Keep temporary progress, model measurements, open hypotheses
and pending actions there. General CAD/API knowledge without private model data
belongs in global memory across projects; durable project-specific knowledge
belongs in project memory across that project's sessions. Workspace/CAD write
limits do not by themselves prohibit knowledge writes through BB memory; an
explicit instruction disabling memory still takes precedence.

## KOMPAS-3D troubleshooting memory

When a KOMPAS operation fails, returns no effect, or produces broken geometry,
search memory before retrying or rediscovering a workaround. Do this even when
the injected catalog has no matching summary: it is truncated, not exhaustive.

1. Use `bb memory search "kompas <API method or error code>" --scope all --json`.
   Also search the distinctive error text and Russian operation name separately
   when needed. Search is keyword-based (FTS5), not semantic; the terms are ORed,
   so a broad `kompas` match alone does not establish relevance.
2. Read promising records with `bb memory get <id> --scope all --json`. Compare
   the KOMPAS version, connector/API version if known, document type, geometry
   preconditions and failure signature. Never apply a workaround from its
   summary alone or assume it applies to another version.
3. Follow the current kompas-engineering workflow for probes, changes and
   validation. Re-resolve object references in the current document; do not reuse
   saved object IDs or file paths. Memory does not authorize a model change.
4. At the first verified solution, persist the reusable learning before
   continuing the larger task, only after
   checking the intended CAD result. Inspect verdict/effect and relevant numeric
   checks; confirm the stage completed without introducing broken operations.
   An exception-free call or a successful probe alone is insufficient evidence
   that the final model is correct. If verification is incomplete, do not save
   the workaround as proven.
   For a read-only API fix, check that the returned values match independently
   observed model facts (for example, the known number and markings of
   embodiments). No change stage is needed for a read-only fix. Preserve that
   narrow method/version scope rather than claiming a universal API rule.
5. Search by topic and proposed name before writing. Update an overlapping
   record with its current expected version; preserve valid applicability
   limits and evidence. Record a counterexample when a previously saved fix
   fails under different conditions, without generalizing beyond the evidence.

Use `--scope global --kind procedure --tag kompas --tag v19` for a verified,
general v19 API workaround. Use the actual tested version tag for other versions;
do not launch another KOMPAS version to test memory. Use project scope when the
solution depends on a particular model, assembly or project configuration.
Strip customer names, model paths and proprietary geometry from global records;
if that makes the solution unusable, keep it project-scoped. Global here means
across this BB profile's projects, not publication to other users.

Use a stable name such as `kompas-v19-<api-method>-<symptom>`. Put `kompas`,
`КОМПАС`, the exact API method, error code/text and Russian operation name in
searchable text. Summaries should identify the symptom and the tested remedy.
Use this details template, omitting sensitive data and marking unknowns:

```text
Symptom: exact error code/text, API method and operation name.
Environment: tested KOMPAS version, connector/API version if known, document type.
Preconditions: relevant geometry and operation parameters, expressed generically.
Cause: established cause, or explicitly unknown; distinguish it from hypotheses.
Solution: minimal reproducible steps or a small code fragment with placeholders.
Validation: observed verdict/effect, numeric result, stage completion and checks.
Applicability: tested conditions, known exceptions, and conditions not tested.
```

Do not bulk-import guesses, entire logs, or existing pitfalls documentation.
If memory is unavailable, continue troubleshooting with the connector and its
skill, report that persistence was unavailable, and never claim a failed write
was saved. Do not repeatedly retry an unavailable memory service.
