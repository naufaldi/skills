---
name: writing-good-issues
description: "Use when creating an issue or materially rewriting one in any tracker (GitHub Issues, Linear, Jira, GitLab, or similar): new tickets, backlog items, tracking issues, bug reports, investigations, or a scope rewrite of an existing description. Sets the type, an S/M/L level by risk, a separate priority, an outcome title, scope, and an observable Definition of Done with proportionate verification. Not for status comments, triage moves, or label changes."
license: MIT
---

# Writing good issues

An issue is a contract the next person or agent starts from without asking. It must say what done looks like and how to check it, at the size the work actually is. Padding a small ask into a spec costs as much as leaving a big one vague: both make the reader guess.

## Precedence

Your team's tracker conventions and any project rules decide **whether** to file, and own states, labels, assignees, linking and templates. This skill decides **what the description says**. When they conflict, the project rule wins. If the tracker enforces an issue template, fill the template's fields with the content below instead of replacing it.

## 1. Decide whether to write anything

Walk this before drafting:

```
Did someone ask for an issue, or do project rules call for one here (backlog item, cross-team handoff, work that outlives this session)?
├── No → don't file. Do the work, or answer in the conversation.
└── Yes → search for an existing issue (title words, assignee, parent, recent closed).
    ├── Found → update that one in place. Never file a duplicate.
    └── Not found → does filing need someone's approval (a tracker or project you don't own)?
        ├── Yes, not granted → ask; don't file.
        └── Otherwise → draft below. File in one tracker only; link instead of cross-posting.
```

## 2. Classify: three separate fields

Set each independently. Never derive one from another.

- **Type:** bug, feature, UI, docs/config, refactor, investigation, or decision. Pick the one that names the deliverable.
- **Level:** S, M or L. It measures risk and complexity, not effort hours. Pick the highest row any part of the work hits; if unsure, go one up.

  | Level | Hits when |
  |---|---|
  | **S** | 1–2 files, low risk: copy, config, docs, a rename, a refactor already covered by tests |
  | **M** | A feature or bug fix across a few files with no high-risk area |
  | **L** | Auth, permissions, payments, data writes, migrations, concurrency, a new user flow, or many files |

- **Priority:** urgent, high, normal, low (or the tracker's own scale). It measures when, not how hard. An urgent typo is still S; a low-priority migration is still L.

Why separate: priority drives scheduling, level drives how much proof the implementer owes. Merging them makes urgent work under-verified and small work over-planned.

## 3. Write the title

Name the outcome in about 8 words or fewer, as the state of the world when it's done: `Members see only their own invoices`, not `Fix invoice bug` or `Investigate stuff`. No dates, statuses, ticket keys or PR numbers. Investigations name the question: `Decide whether exports need a background job`.

## 4. Write the body to the level

| Section | S | M | L |
|---|---|---|---|
| Header line `**Type:** … · **Level:** … · **Priority:** …` (or the tracker's own fields) | yes | yes | yes |
| Problem: who is affected, what's wrong or missing, where the rule comes from | 1 sentence | 1–3 sentences | 1–3 sentences |
| Scope / out of scope | only if ambiguous | when a neighbor could be mistaken for scope | yes |
| Edge cases and expected outcomes | no | the 2–4 that matter | yes |
| Risks and invariants that must hold | no | only if a high-risk area is touched | yes |
| Definition of Done checkboxes | 1–3 | 3–6 | as many as the invariants need, usually ≤8 |
| Verification line | existing checks | behavior test, plus screenshots for visible changes | regression test + real flow + independent review |

Hard cap for S: under about 80 words, no headings beyond Definition of Done. If an S needs more, it isn't an S — re-size it.

If the tracker has native fields for type, priority or size, set them there and drop the matching part of the header line rather than stating it twice.

## 5. Write the Definition of Done

Each checkbox is an observable result someone else can check without asking you: what a person sees or does, or what a command, response or stored record shows.

- Bad: `- [ ] Improve error handling`, `- [ ] Add tests`, `- [ ] Code is clean`.
- Good: `- [ ] Submitting with an expired session returns to sign-in and keeps the draft`.

Attach proof proportionate to type and level, in the criterion itself or in one **Verification** line:

- **UI or visible output, any level:** matching before/after screenshots of the same screen, steps and viewports (for web, one phone and one desktop width, e.g. 390px and 1280px), inspected by a person or agent — not just captured.
- **Behavior (M bug or feature):** one test of the user-visible behavior, or an extended existing one.
- **High risk (L):** a regression test that fails before the change and passes after, the real flow exercised in an isolated or staging environment, and an independent reviewer's sign-off where the team requires one.
- **Docs, config, or a low-risk refactor:** existing checks pass. No new tests.
- **Investigation or decision:** the deliverable is a finding or a choice. Criteria are "question answered with sources", "options compared with a recommendation", "decision recorded at <location>". Never add implementation, test or screenshot gates to research; they belong on the follow-up issue if one is needed.

Only write requirements you can trace to the request, a spec, or the code. A guessed requirement becomes a false gate. If something is genuinely open, write it as `Open question:` — not as a checkbox.

## 6. Keep the checklist separate from progress

The description holds the current contract. Progress, findings, PR links and evidence go in comments or the tracker's link fields.

- Tick a box only when its proof exists and you saw it. Never tick on intent, a passing build alone, or someone else's unverified claim.
- When scope changes, rewrite the description in place; don't append status logs or "UPDATE:" blocks.
- Never paste secrets, credentials, internal-only URLs or personal data into an issue, especially in a public tracker.

## 7. Before saving, read it back

- [ ] A newcomer could start without asking what done means.
- [ ] Type, level and priority are set independently.
- [ ] Every checkbox is observable and traceable to a source.
- [ ] Proof matches type and level: no screenshot gate on research, no missing screenshot gate on UI.
- [ ] Length matches level; an S fits on one screen with room to spare.
- [ ] No duplicate exists, and it lives in one tracker.

## Examples

**S, docs/config**

```md
**Type:** docs/config · **Level:** S · **Priority:** low
README setup step names Node 20; the repo pins Node 22 in .nvmrc.

## Definition of Done
- [ ] README setup names the Node version from .nvmrc.
- [ ] Existing lint and format checks pass.
```

**M, UI bug**

```md
**Type:** UI · **Level:** M · **Priority:** high
On phones, the sticky footer covers the Save button on the checkout address form below 400px width (support ticket, reproduced on iOS Safari).

Out of scope: the desktop layout and address validation rules.

Edge cases: a long street address; the on-screen keyboard open; a validation error shown above Save.

## Definition of Done
- [ ] At 390px, Save is fully visible and tappable with the keyboard closed and open.
- [ ] A validation error stays visible and doesn't push Save off-screen.
- [ ] The 1280px layout is unchanged.

**Verification:** one browser test of saving an address at a 390px viewport; matching before/after screenshots at 390px and 1280px, inspected.
```

**L, permissions**

```md
**Type:** bug · **Level:** L · **Priority:** urgent
A signed-in member can open another workspace's invoice by changing the ID in the URL. The access policy requires workspace checks at the data layer, not only in the UI.

Scope: invoice read and download endpoints. Out of scope: the admin console, UI redesign.

Invariants:
- A member reads or downloads only invoices of workspaces they belong to.
- Unauthorized requests get the same 404 as a missing record (no existence leak).
- Existing invoices and memberships are unchanged.

## Definition of Done
- [ ] Another workspace's invoice ID returns 404 for read and download.
- [ ] The member's own invoices still read and download.
- [ ] A regression test fails on the old code and passes on the new.
- [ ] The real sign-in → open invoice → download flow is exercised in an isolated environment.
- [ ] An independent reviewer approves the change.
```

**Investigation**

```md
**Type:** investigation · **Level:** M · **Priority:** normal
Large CSV exports time out after 30s for accounts with over 50k rows; we don't know whether a background job is needed or a streaming response is enough.

## Definition of Done
- [ ] Options (streaming response, background job with email link, row limit) compared on cost, limits and effort, with sources.
- [ ] Recommendation recorded in docs/decisions/ with open questions listed.
```
