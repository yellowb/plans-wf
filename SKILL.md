---
name: plans-wf
description: "Initialize or repair workspace plans/ rules with user confirmation. Manage items: create, resume, record or compact progress and decisions, plan or implement within the requested scope, write local Code Review guides, hand off cross-agent reviews, transition or close items, and verify changes across merges using plans/AGENTS.md and plans/README.md."
---

# plans-wf

Operate `plans/` items without making the user repeat the workflow or carry long handoff prompts.

## Preconditions and Scope

- Read the applicable workspace instructions. Before any item operation, including read-only recovery, check `plans/` at the target workspace root and read both `plans/AGENTS.md` and `plans/README.md`. If the directory or either file is missing, or either file is empty or whitespace-only, follow [Workspace initialization](#workspace-initialization) before proceeding. If a path has the wrong type or a rule file is unreadable, pause and report the conflict. Otherwise use the local rules for structure, status, and workflows.
- Identify the current request's goal, allowed actions, and explicit stopping point. Recovering context, discussing, recording, planning, and implementing are distinct actions. `Next Action` describes item memory; it is not an instruction to execute immediately.
- If asked to resume and wait, recover context and wait. Pure analysis or discussion stays in the conversation unless recording is requested or already authorized. Writing or approving a plan does not by itself authorize coding. A request to implement does authorize its necessary in-scope work and records; do not add another confirmation for the same authorization.
- Honor current user instructions and still-applicable decisions. Keep item-specific approval, test, and manual-commit constraints within their recorded scope; do not turn them into universal gates. Resolve discoverable facts before asking about a material ambiguity. If a required action remains blocked, identify the actual rule or tool restriction and its source.
- In Plan Mode, do not edit files or execute the implementation. Discuss unresolved choices before producing a plan.

## Workspace initialization

1. **Ask before writing.** Pause the item request. Name each missing directory, missing rule file, or blank rule file. Ask whether to initialize `plans/`, create the named missing files, or fill the named blank files from the templates. Wait for explicit approval of the paths and operations. An item request does not authorize initialization or rule repair. A refusal or no reply leaves the workspace untouched.
2. **Apply only the approved changes.** Recheck the approved paths. Create `plans/` when needed for the approved setup. Use [AGENTS.md](assets/templates/plans/AGENTS.md) and [README.md](assets/templates/plans/README.md) for the corresponding rule files. Create an approved missing file using a no-overwrite operation. Fill an approved blank file only after rereading it and confirming it is still a readable file with the same empty or whitespace-only content. Preserve other paths and any files that appeared or changed while waiting. Report paths with the wrong type or unreadable contents and leave them in place.
3. **Verify the result.** Read both workspace rule files and confirm any file created or filled matches its template. If a rule is still missing, blank, or unusable, report what remains and keep item operations paused. If initialization or repair added an empty `Items` index to a workspace that already has items, report that the index has no item rows. Initialization and rule repair stop at the rule files unless the user separately authorized item work and wants to continue.

## Workflow Routing

Choose the workflow from `plans/README.md` by the current request, combining workflows only as needed within its scope:

- New requirement, task, or item: `Create New Item`. For each required subdirectory that is empty in a newly created item, add an empty `.gitkeep` so it survives a Git checkout. Apply this even outside Git and when older workspace rules omit the placeholder. Before reporting completion, verify that the item Index links to all required subdirectories and that each link resolves.
- Continue or pick up an existing item: `Resume Item`; for stage progress, use its `Resume Stages` entrypoint.
- Write or update an item's Code Review guide for reviewers before they read the diff: `Write Code Review Guide`. Read that workflow in `plans/README.md` for its outline-review stopping point, local Markdown output, content guidance, and verification.
- Hand off a plan, document, or code change for independent cross-agent review, address findings, or re-review revisions: `Cross-Agent Review`. Follow [Cross-agent review handoffs](#cross-agent-review-handoffs).
- Plan an implementation, implement or verify a stage (including directly re-verifying a passed stage), advance after acceptance, or reopen for repairs or requirement/design changes: `Plan and Execute Stages`. Its planning, execution, acceptance, and dependency-impact rules are authoritative; read the relevant branch before acting.
- Record progress, evidence, decisions, files, or index changes: `Update Item`.
- Condense STATE/context or archive stale memory: `Compact Item Memory`.
- Change status: `Transition Status`.
- Finish, cancel, replace, or archive an item: `Close Item`; stage-based completion also follows `Accept Item`.
- Check changes after merging an item branch into a shared branch, or a shared branch into the item branch: `Verify Public Branch Integrity`.

## Cross-agent review handoffs

Follow `Cross-Agent Review` in the workspace's `plans/README.md`. New and existing items create `review/` at their first review. Use the workflow's Markdown template for each new record and keep one record per independently reviewable object across rounds. On an authorized update to a legacy record, retain its history, finding IDs, signatures, and existing link targets.

When the workspace lacks a record template, use the [bundled record template](assets/templates/plans/README.md#共享审查记录模板). Keep the workflow link local. At the next authorized write, include any missing conventions once under the relevant headings. Explain how to refresh the handoff, number successive re-reviews, and append round history. Give independent findings a new ID in the re-review that discovers them and keep omissions and follow-ups under the original ID.

If the workspace lacks the workflow itself, use the same template and the [bundled review steps](assets/templates/plans/README.md#cross-agent-review). On first handoff or when resuming an externally linked record, embed the steps once in the user's language in a stable subsection near the top of the record, under `当前交接` for a new record. If steps are already embedded, add only the missing conventions there. Link to that subsection from the top and retain it when refreshing the handoff. Point its template reference to the record's own sections. Resolve recovery, update, and stage-acceptance links against the workspace's own rules, relative to the record. Changing the workspace rules themselves requires separate authorization.

On the first review, tell the user there is no preceding review opinion and report the submitting agent and model from the signed submission note. On resubmission, report the submitting agent and model from the updated note for that handoff. For a legacy unsigned submission note, report `交审未署名`. When handling findings or re-reviewing changes, report the signer of each relevant contribution, grouping by finding or task if authors differ. Report `上一轮未署名` for an unsigned prior opinion and `模型：未确认` for a missing model.

End each submission or resubmission note, finding (including one first raised during re-review), revision response (including a disagreement), per-finding re-review decision, and round conclusion (including a clean initial review) with the actual author's signature in the form `Agent name（模型：model name）`. Attribute each entry to the agent and model that finalized its substance. If a planning model authored the judgment and an execution model transcribed it verbatim, credit the planning model. If another model materially revises and finalizes it, credit that model. Use only a verifiable model name, otherwise write `模型：未确认`. Preserve earlier signatures. If the recipient's instructions predate this convention, include it once in the shared record at the next authorized write.

The user switches agents manually. At each handoff, update the record and end the reply with a ready-to-paste prompt containing its actual path and the next authorized action. Follow the workflow's user-decision and optional closing-prompt branches.

## Layered Recovery

Follow `Resume Item` before changing an existing item:

1. Read item `README.md` and `STATE.md`, including `Handoff Notes`. Establish the current scope, position, blockers, evidence, and source links.
2. Inventory `context/` and use the Index and handoff links to read effective item-wide constraints and relevant current decisions, including pages checked through `Compact Item Memory`. These pages suffice for normal recovery; historical source links are for traceability, not instructions to recursively load every original. Handoff notes remain navigation, not a substitute for current decision content. Load requirements, research, plans, or results as needed for the action.
3. Skip historical bodies individually registered in the Index after their current information and sources have been checked. Directory names or an archive-directory entry alone do not establish this status. New unregistered files, missing links, unclear applicability, or contradictions require targeted inspection and wider reading if unresolved. For legacy items without a reliable entrypoint, scan unclassified context content and fully read potentially applicable constraints. Consult registered history when tracing provenance or resolving missing or conflicting evidence; do not discard a decision merely because another file is newer.
4. Check current state mirrors for inconsistencies. Distinguish historical observations from constraints: an old “not pushed” observation is not a requirement to remain unpushed. Verify relevant live baselines before acting; ask only about unresolved conflicts that affect the requested action. Read-only recovery reports relevant inconsistencies without silently fixing them.

Do not resume from `plan/` alone. Reuse material already read in the same session when unchanged; refresh affected sources when new evidence or concurrent edits appear.

## Records and Handoff

Within authorized writes:

- Keep item `README.md` as a stable goal, scope, summary, and Index. Update `STATE.md` in place as the current snapshot, not a cumulative execution log. Keep only current position, next action, unresolved blockers, and necessary evidence or baseline links.
- Maintain links to effective item-wide constraints, current-stage decisions, the next action, and necessary baseline evidence in the existing `Handoff Notes` during normal updates. A new-session prompt can refer to the item and current goal instead of copying the full contract. No bulk migration of old items is required.
- Maintain context by topic: current decisions, key reasons, scope, accepted risks, unresolved questions, and sources. Merge changed decisions in place and record explicit replacement relationships. Preserve traceability through source references or archives rather than duplicating every historical event in current pages. A previously accepted risk is not a new blocker without evidence changing its applicability or impact.
- Put concrete requirements and acceptance criteria in `requirements/`, investigation in `research/`, and implementation plans in `plan/`. Reference authoritative material instead of copying it. Keep readiness checks proportional to the current stage and requested scope.
- Put execution and verification records in `result/`, with long logs in `assets/`. Update relevant results when work completes, pauses, or becomes blocked. Keep actual check outcomes separate from user-approved exceptions and the resulting acceptance decision; an accepted failure is not a passing command.
- Update the item Index when key files change. Update root `Items` for item additions/removals or actual changes to mirrored title, status, related services, summary, or item update date. A read or file mtime alone does not update that date. An explicit single-file scope takes precedence over routine synchronization; report a relevant outside-scope inconsistency without expanding the edit.

## Memory Compaction

Follow `Compact Item Memory` when requested, or during authorized updates when a phase ends, a blocker closes, a decision is replaced, or STATE exceeds its soft budget. Limit routine work to affected content; do not rescan or rewrite the whole item every turn. Read-only and single-file boundaries still apply.

- Default STATE to at most 5 recent relevant evidence summaries and a 3,000-character soft budget for the whole Markdown file. Before removing an older entry, retain any still-needed constraint, risk, unresolved issue, or baseline in its current section or context with a source link. Necessary information may exceed the budget; explain why rather than truncating it or blocking unrelated work.
- Classify individual records by meaning: effective, superseded, duplicated, or unique history. Age, completed phase, and a last-N window never decide whether a constraint remains effective. Keep uncertain content until its applicability is resolved; do not reinterpret approvals, risks, or check outcomes to shorten it.
- Remove duplicate bodies only after verifying an independent authoritative source covers their meaning and provenance. Archive unique history under `context/archive/` without overwriting existing files. Individually register checked historical files in the item Index with short descriptions; a frozen original may remain at its existing path. Preserve frozen plans, protected originals, historical result Runs, and file/heading references.
- Verify current meaning and source coverage before declaring a compacted decision page sufficient for recovery. Do not create new decisions or confirmations. Report before/after character counts, main removals or archives, and limitations. Repeating the same update must not append duplicate summaries or create duplicate archives.

## Subagent Delegation

- Follow the current environment's capabilities and authorization rules, including still-effective user authorization. Do not require a special sentence in the latest prompt or depend on UI prompt insertion or a particular agent type.
- Prefer read-only delegation for independent research, code tracing, inspection, and merge-integrity questions when it helps. Give each agent a bounded scope and require conclusions, evidence locations, uncertainties, and next steps. Delegates do not edit code or `plans/`, or commit.
- The main agent resolves conflicting findings, integrates evidence, and writes only within the current authorization. When delegates materially contribute, briefly summarize their contribution; no routine explanation is needed when none are used.

## Verification

After authorized changes:

1. Re-read the changed content and check the relevant current-state mirrors: position, next action, blockers, summaries, and indexes. Preserve historical result Runs, traceable evidence, and unrelated work; current summaries may be compacted under `Compact Item Memory`. Verify the session's changes against the starting workspace state.
2. Check compliance with `plans/AGENTS.md` and completion of the selected workflow within the requested scope. Do not invent additional approval or business-test gates for documentation changes.
3. For merge integrity, use the README workflow with fixed baseline and result SHAs, explicit merge direction, and per-change semantic conclusions. Branch names or commit ancestry alone do not establish preservation.
4. If `plans/` is inside a Git worktree, run `git -C plans diff --check -- .` and `git -C plans status --short -- .`. Otherwise, verify the affected files directly. Summarize this session's changes and unresolved limitations. Do not commit unless explicitly requested and allowed by the applicable instructions.
