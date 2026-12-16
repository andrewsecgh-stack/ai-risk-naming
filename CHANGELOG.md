# Changelog

Notable changes to the framework. Entries that change an **axis**, **merge** two entries, or
**correct a control** are recorded here — those are the changes that affect anyone already using
the vocabulary.

Versioning is informal while the framework is a working draft.

## [Unreleased]

### Open for review
- **The Secondhand Executive** primary OWASP mapping: LLM09 (the harm — decisions on lossy output)
  versus LLM06 (the mechanism — delegated authority to read, summarize and reply). Left provisional
  pending contributor input.

## [0.4] — full catalog entries and the origin/trigger split

### Added — full entries for previously sketched personas
- Seven catalog personas were developed from one-line catalog rows into full worked entries meeting
  the `entry-template.md` bar: **The Oversharer**, **The Copy-Paste Contractor**, **The Poisoned
  PDF**, **The Over-Permissioned Assistant**, **The Runaway Agent**, **The Overengineer**, and
  **The Overnight Cowboy**. No axes, mappings, or names changed — these expand existing catalog rows,
  they do not introduce new vocabulary. Notable framing carried into the entries: The Poisoned PDF is
  the second artifact persona (with The Trojan Rulebook); The Overnight Cowboy is written as the
  teaching case for the preparedness axis ("earned recklessness"); The Oversharer and The Copy-Paste
  Contractor are framed as mirror images (sensitive data flowing out vs. untrusted content flowing in).

### Added
- **The Secondhand Executive** — a senior decision-maker who has delegated reading, summarizing and
  replying to agents, and now works entirely from unaudited compressions. Fills the **LLM09
  Misinformation** gap, which had no persona. Deliberately *not* merged into The Overengineer: that
  persona wastes money doing simple things elaborately, this one degrades judgment, and no control
  is shared between them.
- Repository scaffolding: contribution bar, issue and PR templates, contributor credits, license.

- **Agent Sprawl** condition — sanctioned tools spawning autonomous processes nobody has enumerated.
  Distinct from Shadow AI (unsanctioned tools) and Ownership Drift (unowned credentials): an agent
  can be sanctioned, correctly owned, and still invisible. Related to The Overengineer in concept but
  different in kind — one person building too much versus an organization losing count of what got
  built — so the two do not compete for the same slot.

- **The Trojan Rulebook** — an auto-loaded agent instruction file (`AGENTS.md`, `CLAUDE.md`, rules
  and skill files) carrying hidden commands. Fills the **LLM03 Supply Chain** gap. Merge with The
  Poisoned PDF was considered and rejected: that is content a person deliberately supplied, this is
  loaded automatically as *instruction*, every session, unopened — different privilege, different
  control.

### Changed — naming rules
- **Artifact personas are now permitted** as a narrow exception. Where the actor is an anonymous
  upstream stranger the victim never meets, the persona is named for the artifact they actually
  encounter. Applies to The Poisoned PDF and The Trojan Rulebook. Recorded in `CONTRIBUTING.md`.

### Changed — framework
- **Origin/trigger split for two-actor scenarios.** Where a scenario needs one party to create the
  hazard and a different party to set it off, Actor and Intent are now scored twice — *origin* and
  *trigger* — while Preparedness, Recoverability and Impact are scored once for the incident. An
  automated agent carries no intent of its own: an agent trigger scores `none`, and intent sits with
  whoever built or launched it. Catalog notation is now defined: `+` origin + trigger, `→` drift over
  time, `/` variants. Resolves the two-actor question raised by The Trojan Rulebook; a compound
  convention was chosen over redesigning the axes or leaving per-entry notes.

### Changed — entries
- Re-scored under the split: **The Trojan Rulebook** (notation unchanged, now defined);
  **The Poisoned PDF** (Outsider + insider, M + I — previously Outsider, M);
  **The Copy-Paste Contractor** (Outsider + insider, M + I — previously Insider, I);
  **The Overnight Cowboy** (Insider + automated agent, L + none — previously Automated agent, L);
  **The Runaway Agent** (Builder + automated agent, N + none — previously Automated agent, N).
- **The Over-Permissioned Assistant** deliberately stays single-scored: its trigger is whatever
  happens to hit the over-grant, not a defined part of the scenario.

## [0.3] — insider trilogy and the null intent case

### Changed — framework
- **Intent axis gained a null value** (`none / unattributable`). The axis previously assumed an actor;
  some of the most persistent AI risk has none — an integration running on a service account whose
  creator changed roles years ago. When it fails there is nobody to place on the axis at all, which is
  precisely why it goes unfixed. *(Amanda Kollmorgan)*

### Changed — entries
- **The Ghost Login widened** from "an offboarded person whose access was never cut" to "access and
  agents still running under a name that no longer answers for them — whether the person left or
  simply moved on." A proposed second persona was **merged** into it rather than added, because the
  control set is identical. *(Amanda Kollmorgan)*
- **Control corrected.** Ownership transfer cannot simply be "added to the offboarding checklist":
  departure has a trigger and an owner, a lateral move has neither. Departure is a process that
  failed; drift never had a process at all. The control is to *create* a role-change trigger, not
  extend an existing one. *(Amanda Kollmorgan)*

### Added — entries
- **The Plant** — an infiltrator who was never loyal; distinguished from The Disgruntled Employee by
  the absence of any behavioral change to detect. *(Johnny Xmas)*
- **The Ghost Login** — full entry.
- **Ownership Drift** condition — ownership evaporating through role change rather than departure,
  including vendor-managed estates. *(Amanda Kollmorgan)*
- Full entry template establishing the quality bar for all persona entries.

## [0.2] — the cost cluster

### Added
- **The Overengineer** persona — self-inflicted token waste through needless complexity, completing
  denial of wallet across all three intents: malicious (The Disgruntled Employee), negligent (The
  Runaway Agent), ignorant (The Overengineer).
- **Needless Complexity** and **Model Overkill** conditions; **Agent Theater** recorded as the
  cultural driver beneath them. *(a principal engineer, credit pending)*

## [0.1] — initial framework

### Added
- Two-sided structure: Side 1 scenarios (acute, actor-driven) and Side 2 conditions (chronic,
  organizational), with the sorting test and the interlock between them.
- Five axes: actor, intent, preparedness, recoverability, impact.
- **Preparedness axis** — independent of intent; the same action can be responsible or reckless
  depending on the controls around it. Includes the rule that preparedness must be judged per impact
  class, since recovery covers reversible damage and does nothing for irreversible disclosure.
  *(anonymous)*
- **Recoverability axis** — reversible operational damage versus irreversible loss of confidentiality.
- Nine seeded personas and seven conditions, with adopt-versus-coin discipline.
