# Decisions

Durable, engine-internal architecture decisions for LocalMind. Host-side
decisions live with the host; this file records choices that hold regardless
of which host embeds the engine.

## D-LM-0057 — Use patched bundled SQLite with a Rust 1.89 source floor

- **Date**: 2026-11-14
- **Status**: accepted

Rusqlite 0.41.0 and libsqlite3-sys 0.39.1 replace the bundled SQLite affected
by RUSTSEC-2026-0459. Rust 1.89 is the source minimum for the engine and its
standalone CI. Bundled SQLite, statement caching and fallible unsigned
conversions retain the existing storage API and database behavior. The optional
wasm backend is disabled for the supported native hosts.

## D-LM-0056 — One renderer shows a candidate's hindsight and lab results, in words that do not overclaim

- **Date**: 2026-10-02
- **Status**: accepted

A candidate could carry a hindsight draft, lab results, rewrite lineage and a
harmful-result hold, and no review surface showed any of it. Each surface
printing its own version would also let the wording drift, and wording is where
a result gets overclaimed.

**One renderer.** `localmind-review::review_cards` builds a `ReviewCards` value
from a candidate and its review state; `render_text` is its plain-text form.
`ReviewQueueItem::cards` and `render_review_cards` are re-exported from the
store, so the CLI, the web review and an embedding host show the same data in
the same words. The text is complete on its own: every status is a word, and
colour or layout only repeats it. Control characters in text that came from a
model, a log or a tool are replaced, so it cannot recolour a terminal or forge a
line of the card.

**The wording rules.**
- A verdict is shown by its stored name, then explained in one sentence.
- `Supported` is narrow: these tasks, this model, this revision.
- Logic and Replay are described as checks of reasoning and reproducibility.
  Neither is worded as a measure of whether a lesson helps.
- `UnknownCause` and `NoLesson` are safe outcomes. An untested lesson and a
  lesson with no hindsight are stated as ordinary.
- A stale result, a harmful result, a history item and a retained detail that is
  no longer on disk are each said in words.
- The closing line lists what the reviewer can do. It never preselects.

**How a hindsight was produced is recorded.** `CandidateLesson` gains optional
`hindsight_provenance` (`HindsightProvenance`: the outcome the deterministic
check decided, its reasons, model calls, whether a repair was spent, whether the
draft is the no-model fallback, excerpts dropped). It is omitted when absent, so
existing candidates keep their identity. It is an account for the reader:
review automation does not read it, and a test holds that a candidate with and
without it reaches the same trusted and automatic decision. The fallback is
worded as the designed path, not as a judgement of a model.

**A barer copy of the same sentence is a repeat.** The enqueue ladder treats
identical wording over different content as a revision and replaces the pending
row. When the incoming candidate differs only by having no hindsight where the
stored one has it, it is now counted as a repeat: the row keeps its analysis and
its results. Otherwise plain extraction of a sentence that a hindsight pipeline
already offered would discard the analysis and strand the results as stale.

Rejected: letting each surface format the candidate itself. Three renderers are
three places for "Supported" to quietly become "proven".

## D-LM-0055 — A rewrite or a split makes new review items, and only a harmful result may hold a lesson back

- **Date**: 2026-10-02
- **Status**: accepted. Amends D-LM-0048 on one point, stated below.

An `Edit` decision used to mean "accept, with this text instead": the stored
candidate stayed as it was and promotion wrote the replacement. A lab result is
bound to the candidate's identity, so the result stayed attached and read as
current while the lesson that reached memory was text nobody had tested.

**A rewrite never edits an item.** `ReviewQueue::rewrite` closes the original as
history — its text, hindsight and lab results untouched — and inserts a revised
item, accepted in the same step under the reviewer's name. The revised candidate
names the original's content identity in `revises` and carries no results.
`CandidateLesson::revised` applies a `LessonRevision`: the lesson sentence, and
optionally the hindsight's leading cause, its applicability and its
intervention. Correcting the cause keeps the facts it cites; a reviewer changes
the reading of the evidence, not the evidence. A revision that changes nothing
is refused.

**A split is the same with several descendants.** `ReviewQueue::split` inserts
each part as its own **pending** item that revises the original, and closes the
original. Nothing is accepted by splitting.

**Two bookkeeping actions record it.** `ReviewAction::RevisedInto(item)` and
`SplitInto(items)` close the original `Merged`, like `MergeInto`: never promoted,
never mutated. The descendants are durable on the closed row in a new nullable
`review_items.descendants` column (schema v15, a JSON array of item ids), so
lineage reads forward from the original as well as back through `revises`. The
`ReviewDecisionRecorded` audit row carries `descendants`, `revises` and the
replacement text.

**Every existing caller gets this.** `ReviewQueue::decide` turns an `Edit`
decision into a rewrite and returns the revised item, so the CLI, the web review
and embedding hosts cannot take the old path. `promote_review_item` follows a
rewritten original to its revision, so a caller still holding the original id
promotes the rewritten text and can never promote the original's.

**A decided item is history.** Rejected, merged, edited and rewritten items
refuse a rewrite or a split, and `replace_candidate` refuses to give a decided
row different content. Annotating a decided row or recording a result on it
leaves its identity alone and is still allowed. An *accepted* item can be
rewritten — accepting an excerpt and then distilling it is an ordinary order of
work — and if its text had already been promoted, promoting the rewrite retires
that memory the way a supersede does: audited, reversible, never edited in
place.

**The amendment.** D-LM-0048 has every lab result invisible to review
automation: a candidate carrying any verdict reaches the same trusted and
automatic decision as one carrying none. That still holds for every verdict but
one. A candidate with a current `Contradicted` result
(`CandidateLesson::has_harmful_result`) is not auto-accepted or auto-superseded
in any mode; it waits for a person, and its annotation says why. A result can
therefore withhold an automatic acceptance and can never cause one — the
direction D-LM-0048 exists to protect is unchanged. A `Contradicted` result
bound to an earlier version of the lesson is stale and holds nothing.

Rejected: keeping `Edit` in place and marking old results stale. It leaves one
row meaning two lessons, and "which text was tested" answerable only by reading
timestamps.

Rejected: a `rerun` review action. Asking for a rerun is a host concern and
must not let a review decision reach a runner; it stays out of `ReviewAction`.

An older build cannot read a `revised_into` / `split_into` row's meaning: it
loads the row as `Merged` with no merge target, which is the correct
"closed, not promotable" reading. It ignores the `descendants` column.

## D-LM-0054 — A task set a person approved is an assignment source, and says whether a model drafted it

- **Date**: 2026-10-02
- **Status**: accepted

D-LM-0053 named four sources an assignment may come from, all of them things that
existed before the lesson: a recorded trajectory, a fail/fix pair, a ratified
check, a controlled mutation. An uplift run needs a fifth. Its tasks are
questions a model answers with and without the lesson, and nothing in a run's
record or a project's history is such a task.

`AssignmentSource` gains `ApprovedTaskSet { approved_by, drafted_by }`. A model
may draft the tasks from the lesson's hindsight, but a draft is not an oracle and
no host may run one: the approval is what makes it final, and the assignment's
oracle is the approved content by hash, with origin `Human`. `drafted_by` is kept
so the record never presents a reviewed model draft as a hand-written set — the
reviewer, not the origin label, is what stands between a lesson and a test that
merely restates it. `drafted_by` is omitted when absent.

An older build cannot read the new variant: an assignment carrying it fails to
parse there. No release has shipped `AssignmentSource`, and only an uplift
assignment uses the variant.

## D-LM-0053 — An assignment says where it came from and what it tests, and a reason code never breaks a reader

- **Date**: 2026-09-25
- **Status**: accepted

D-LM-0048 fixed what an assignment binds — task, oracle, fixture, verifier — but
not where it came from, what must hold before it starts, or which claim it tests.
Without those a reviewer cannot tell an assignment built from a project's own
history from one built from the lesson's wording, and a result cannot say which
counterfactual it bore on.

`LessonAssignment` gains three optional fields, each omitted from the serialized
form when empty so every assignment written before them keeps its identity:
`source` — an `AssignmentSource` naming a recorded trajectory, a fail/fix commit
pair, a ratified check, or a controlled mutation — `preconditions`, and
`counterfactual`. Set, they are part of what is tested and so part of identity.
`LessonAssignment::validate` checks an assignment is fit to freeze — a frozen
fixture and oracle, an oracle not derived from the lesson, bounded fields — before
any run; whether the oracle discriminates is a run's to establish.

`VerdictReason` gains named codes for why a lesson cannot be tested or an oracle
cannot judge it: `Preference`, `HumanIntent`, `UnverifiableStyle`,
`UnsafeAction`, `NoTrustedSource`, `OracleChangedByFix`. Reading is now tolerant:
a code a build does not know reads as `Other(name)` instead of failing to parse,
so a record carrying a code added later still opens in an older build. No
release has shipped `VerdictReason`, so adding the codes breaks no reader in use.

## D-LM-0052 — Hindsight is distilled over supplied facts by an I/O-free contract, and abstention is decided without the model

- **Date**: 2026-09-25
- **Status**: accepted

D-LM-0045 fixed what a hindsight draft is and D-LM-0047 what a constraint is
worth; nothing yet produced a draft. Closeout extraction has a prompt and a
deterministic fallback but no content-repair pass, and it talks only to
LocalMind's own `ChatEndpoint`. A host that finishes a piece of work usually
holds a model already — often an asynchronous one LocalMind cannot call.

**The distiller does no I/O.** `Distiller` hands out `DistillRequest`s — chat
messages and, when the caller allows it, a flat JSON-schema constraint — and
takes `DistillReply`s, each with its `ConstraintDisposition`. One contract, any
transport, synchronous or not.

**Every reply is validated.** A reply is located with `extract_json_payload`,
parsed, and checked with `HindsightDraft::validate` against the supplied facts,
whatever was asked of the server. The contract version is filled in when the
model omits it; a wrong version is still rejected.

**One repair, shared, and only for content.** A reply that arrived and broke the
contract spends the single `RepairBudget` pass; the repair names every violation.
A reply the transport marks `RefusedByTransport` spends nothing, and the
distiller stops asking for a schema. After the repair, a second failure ends the
distillation.

**Failure keeps the facts and invents nothing.** A model that cannot be reached
yields `NeedsReview`; a reply still broken after the repair yields `Malformed`.
Either way the draft holds only the caller's intended and observed outcome — no
hypothesis, no lesson — and is itself valid. A staged analysis that already
named validated causes keeps them and is marked incomplete.

**Capability adapts without naming models.** `Strategy::OnePass` fills the
contract in one request; `Strategy::Staged` asks what happened, then — only if a
cause was found — what follows from it. `DistillPlan::adaptive` picks staged
below a declared context of 16 384 tokens. That is a proxy, not a measurement,
and it is overridable. The fact listing keeps every label and drops excerpts
from the end once it would pass half the declared context.

**Abstention is a deterministic check.** `decide_outcome` reads the validated
draft and the facts it cites: no hypothesis is `UnknownCause`; no proposed
lesson is `NoLesson`; a proposal opening with "retry"/"try again"/"re-run" or
with "check/verify/make sure" about the environment is `NoLesson`; so is a draft
whose cited failures each happened once and either went away on an identical
retry that was the next thing to succeed, or are blamed on the environment by a
cited correction. The model's `suggested_outcome` is recorded and never
consulted. The check can only remove a lesson, and only on positive evidence: a
failure with no signature is never presumed a one-off.

**A lesson needs a whole record where it looks.** A gap may carry an
`Incompleteness` — the whole run, or one producing source. When a would-be
lesson cites a fact from an incomplete source, or the run itself is incomplete,
the outcome becomes `NeedsReview`: the lesson is kept for a person to judge and
cannot be queued as promotable. A gap that says nothing about completeness, such
as a call no verifier looked at, does not count. Measured live, a lesson built on
a damaged log passed every other check.

**The prompt does not talk the model out of a lesson.** One-offs, retries and
environment checks are the check's to remove, so the prompt asks for a lesson
whenever a change would have avoided the outcome and would apply to similar work,
and for one plain sentence that names no fact ids.

**Facts can say what they observed.** Two `metadata` keys, `observation`
(`failure`/`success`/`correction`) and `signature`, carry what the check needs.
Neither is an identity input, and neither survives promotion.

**What reaches review on an abstention is the project's choice.**
`[review].record_abstentions`, off by default, has a host queue a review-only
record for `UnknownCause`/`NoLesson` results. An abstention is a successful
outcome; a queue full of non-lessons would bury the lessons.

The fixtures for the check are original cases written from the recorded
descriptions of the six cases two local models were measured on. The tests
deliver scripted replies: they prove the contract and control flow, not the
quality of any model.

## D-LM-0051 — A fact may carry a bounded excerpt of what was observed, redacted twice and never promoted

- **Date**: 2026-09-22
- **Status**: accepted

A fact built from a session event — a failed tool call, a verifier verdict, a
correction — was a label and a locator. The label names the fact; it cannot hold
the error message that makes it useful, and a drafting model given only labels
has nothing to reason from but the label's wording. D-LM-0044 left room for a
bounded excerpt field on `EvidenceRef` if one proved necessary. Facts captured
from completed sessions make it necessary.

`EvidenceRef::excerpt` is optional, bounded to `MAX_EXCERPT_CHARS` (500), and cut
on a character boundary with a visible `[truncated]` marker. It is **not** an
identity input: `content_hash` already fingerprints the content the excerpt was
cut from, so a different cut of the same observation is the same fact. It is
omitted from the serialized form when absent, which matters because candidate
identity (D-LM-0046) hashes the serialized candidate — a `"excerpt": null` on
every existing reference would have shifted every stored identity at once.

Excerpts are observed text, which is where secrets turn up. The producer redacts
before it shows an excerpt to anyone, and the review queue redacts every excerpt
again on enqueue, before identity is taken, so the identity a row carries is the
identity of what it stores and an unredacted resubmission reads as a restatement
rather than a revision. Re-redaction can lengthen text, so the result is bounded
again. The only mutable access to a candidate's evidence is
`CandidateLesson::redact_evidence_excerpts`, which can reach excerpts and nothing
that is an identity input. Labels are not re-redacted: they predate this, and
their callers own them — `EvidenceRef::redacted()` sets a flag and does not
itself redact anything.

Excerpts stay review material. The memory Markdown does not write them, so an
excerpt never becomes searchable accepted memory and never reaches a bundle —
the same boundary D-LM-0029 draws for a candidate's carried `evidence_text`. A
promoted fact keeps its id and identity inputs (D-LM-0049) without it.

## D-LM-0050 — Lab output is removed after 30 days, and only from inside the lab's own root

- **Date**: 2026-09-14
- **Status**: accepted

Lab runs produce bulky output — check logs, per-trial output, verifier output —
and machine-generated uplift trials create sessions of their own. All of it may
be removed after `LAB_LOG_RETENTION_DAYS` (30). The user's own sessions never
are; they stay kept as they are today.

The age rule is the easy part. A trial session and a real session are the same
kind of file, so a rule that selects by name, kind, or age alone is one wrong path
away from deleting real history. `plan_lab_sweep` therefore decides eligibility by
**location**: an entry is removable only if it sits strictly inside the staging
root the lab created. Anything outside that root, a sibling that merely shares its
prefix, the root itself, or a path carrying `.`/`..` components is refused and
reported regardless of age; an unusable root refuses everything. It reuses
`plan_retention` for the age split and, like it, plans rather than deletes. The
runner that produced the output acts on the plan and must resolve symlinks and
junctions first, because a lexical plan cannot see where a link points.

Evidence outlives its logs. `ExperimentEvidence` keeps each log's digest and a
bounded summary through `LogRef`, `LogRef::is_expired` reports a log past the
bound, and an expired log never invalidates the verdict that cites it. A capture
time in the future reads as live: expiring something that cannot be dated is the
wrong direction for an irreversible action.

`plan_lab_sweep` has no production caller yet. The runners that produce lab
output land later in the same plan, and the sweep is wired there.

## D-LM-0049 — Evidence identity survives promotion on this machine, and says so

- **Date**: 2026-09-14
- **Status**: accepted
- **Amends**: D-LM-0044

D-LM-0044 recorded that verifiable evidence identity was a review-time guarantee,
because the memory Markdown wrote `{id, kind, label, redacted, uri?}` and dropped
`content_hash` and `metadata`. A promoted fact kept its id and lost the means to
check it.

The Markdown evidence block now also writes `content_hash` and `source` when they
are present, and reads them back. Both are optional, so every file written before
parses exactly as it did. Only those two: `metadata` is an open map, portable
bundles are built from the Markdown, and bundle export re-redacts only free-text
fields it knows about. Carrying the whole map would have sent anything a caller
put there off the machine unredacted. Export now redacts `source` alongside
`label` and `uri`.

The guarantee is stated as **local**. Redaction can change `uri` or `source`, and
both are identity inputs, so a redacted export arrives with its id intact and
without the means to re-verify it. That is the price of redacting identity
inputs, recorded rather than papered over.

## D-LM-0048 — Experiment evidence binds a result to its inputs, and no tier may overclaim

- **Date**: 2026-09-14
- **Status**: accepted

`CandidateLesson.experiments` holds lab results about a candidate: optional,
serde-default, and absent when empty, inside `candidate_json`, so no schema
migration. Each `ExperimentEvidence` separates three things that are easy to
conflate. `LessonAssignment` is what was tested — task, an independent frozen
oracle, fixture, allowed tools, verifier, cleanup, sensitivity — with an identity
fixed before any compared run. `ExperimentInputs` is what the result is bound
to: candidate identity, assignment identity, source revision, model, runtime,
settings, seed, budgets, tool versions, validation profile, verifier.
Everything else — attempts, observations, timings, log references, provenance —
varies between honest reruns and is deliberately not identity, so a rerun is
comparable instead of "different".

Results are excluded from `CandidateLesson::content_identity`, extending
D-LM-0046's exclusions. Were they included, recording a result would change the
identity it is bound to and every result would be stale on arrival. A result
whose candidate changed afterwards is stale; the dedup path keeps it on a
revised row, visibly stale, rather than erasing that the lesson was ever tested,
and a re-submission carrying a new result keeps the result instead of dropping it
as a restatement.

`LabVerdict` splits into two families. `Valid`, `Invalid` and `NotExecutable`
judge an assignment and are all Logic and Replay may emit, because a replayed
trajectory makes the same choices with or without the lesson. `Supported`,
`Contradicted` and `Inconclusive` judge a lesson and only an uplift run can reach
them; `InvalidExperiment` is reachable from any tier. An efficacy verdict needs a
passed injection assertion, and a failed assertion must be `InvalidExperiment`,
never "no effect". An uplift verdict needs its imported receipt, stored as
`ImportedReceipt` — schema, digest, payload — so LocalMind verifies the bytes
without re-declaring a structure its producer owns. The receipt's arm identity
type lives in the eval contract crate shared by that producer and its consumer,
not here.

This is not `localpilot-verify`'s `Verdict{Verified, Unverified, Failed}`. That
answers whether one tool call's postcondition held; these answer whether an
experiment is sound and whether a lesson helped, under tier restrictions that
verdict has no notion of. LocalMind also cannot depend on LocalPilot.

Validation is structural and never judges a conclusion: stale candidate,
assignment or fixture changed after freezing, mutable oracle, oracle derived
from the lesson it judges, verdict not permitted for its tier, missing reason
code, missing injection proof, tampered receipt, and bounds. Review-mode
processing reads none of it: a candidate carrying every verdict, `Supported`
included, reaches the same trusted and automatic decisions as one carrying none,
and that equality is a test with a guard against passing vacuously.

These types have no production caller yet. The lab tiers that produce results
land later in the same plan.

## D-LM-0047 — A constraint is asked for, never trusted, and capability is proven by refusal

- **Date**: 2026-09-11
- **Status**: accepted

`ChatEndpoint` could ask for `json_object` and retried unconstrained on an HTTP
error, but nothing recorded what became of the ask, so a caller could not tell a
constrained reply from an unconstrained one. That matters because a local server
can accept a constraint, ignore it, and answer 200: llama.cpp grammar
enforcement goes silently inactive with thinking enabled, the server fails open
when a schema grammar will not compile, and a schema using `$ref`/`$defs`
quietly falls back to unconstrained JSON.

`ChatConstraint` (`None`/`JsonObject`/`JsonSchema`) is what may be attempted;
`ConstraintDisposition` reports what happened and has **no** `Enforced`
variant, because nothing observable at that layer distinguishes an applied
grammar from an ignored one. `JsonSchemaConstraint::new` refuses a schema
containing `$ref`, `$defs` or `definitions` outright, so a constraint that is
known to fail open cannot be built, let alone sent. `probe_capabilities`
establishes schema support by sending a prompt that *invites* a violation and
reporting support only when the reply conforms anyway — a request that succeeds
is not evidence; a refusal to break the schema is.

The two reasons for a second request are kept apart. A transport that rejects
the constraint is retried without it for free. A reply that arrives and fails
validation spends `RepairBudget`, which is exactly one pass. Collapsing them
would let a server that rejects every constrained request exhaust a budget meant
for malformed content. The capability contract decides whether to *attempt* a
constraint; it never decides whether to validate. Validation runs on every reply
on every path.

## D-LM-0046 — Candidate identity is content-bound, and the queue tells a restatement from a revision

- **Date**: 2026-09-11
- **Status**: accepted
- **Amends**: D-LM-0007

The D-LM-0007 dedup ladder merges a pending duplicate by bumping `seen_count`.
It keyed identity on summary text alone, and `enqueue_candidate` never merged or
replaced `candidate_json`, so a lesson re-derived from a new evidence set, a new
hindsight draft, or a different source revision — which routinely keeps the same
sentence — collapsed into the stale row and the newer record was lost.
`same_proposal` had the same defect from the other direction: it compared a
fixed list of nine fields and silently ignored every field added after it was
written.

`CandidateLesson::content_identity` is a SHA-256 over the serialized candidate,
excluding `revises` (lineage, not content) and `review_annotation` (written by
review after the candidate exists). Derived from the serialization rather than a
hand-listed subset, because a list has to be remembered when a field is added
and that is precisely how the subset rotted. Adding a field shifts every
identity once, which surfaces candidates as revised rather than losing them.

The dedup ladder is unchanged; what follows a match is not. Equal identity is a
restatement and bumps `seen_count` as before. Unequal identity is a revision:
the row is replaced with the newer candidate, `revises` records the identity it
superseded, and `seen_count` still bumps. The queue stays deduplicated — no
second row — and the surviving row is the current one. Identity is derived when
`candidate_json` is read, which it already was, so this needs no schema
migration.

## D-LM-0045 — Hindsight is optional candidate evidence, and its outcome is advisory

- **Date**: 2026-09-11
- **Status**: accepted

`HindsightDraft` is an optional, versioned, serde-default field on
`CandidateLesson`: intended and observed outcome, bounded causal hypotheses that
cite facts by id, missed signals, intervention, counterfactual, applicability,
invalidation, and a concise proposed lesson kept separate from the analysis that
produced it. It carries no facts of its own — the candidate `evidence` list
**is** the supplied fact set — so "a claim may cite only facts it was given" is
checkable with no model and no network, and the shape a model fills in is the
shape that is stored. Every field is bounded, which is how "store no
unrestricted reasoning transcript" is enforced rather than asked for.

`suggested_outcome` is advisory and nothing may be load-bearing on it. Measured
over six frozen cases against two models at different capability levels: both
produced a correct, correctly cited, high-confidence causal hypothesis and then
manufactured a durable rule from a one-off, failing on the same two cases in the
same direction, with zero invented ids and zero uncited claims in either. So an
evidence-integrity check passes every failing draft cleanly, and the stronger
model scored worse. Abstention is therefore a deterministic check applied after
drafting, never a field the drafter fills in beside the lesson it just wrote.

Nothing in review mode reads the field. A candidate carrying a full draft and
one carrying none reach the same `apply_project` decision on the same inputs,
and that equality is a test. The rejected alternative — gating every
evidence-carrying candidate the way a direct agent proposal is gated
(D-LM-0033) — would mean a candidate that auto-accepts today needs human review
the moment evidence is attached, penalising the best-evidenced candidates and
quietly revoking a setting the user chose.

## D-LM-0044 — Evidence identity is content-addressed; a label-derived id is not an identity

- **Date**: 2026-09-11
- **Status**: accepted

`EvidenceRef::new` sets `id: EvidenceId::new(label)` over a bare string newtype,
so two facts sharing a label shared an id. Every staleness and citation
guarantee downstream rested on that, including the rule that a model may select
supplied ids but never mint one — which is worth nothing if two different
observations resolve to the same id.

`stable_evidence_id` is a SHA-256 over the evidence kind, the producing source,
the locator, and the content fingerprint, truncated to 128 bits and prefixed
`ev-`, following the `cgn-`/`cge-` shape the code graph already uses. The parts
are length-framed, so no separator-bearing input can make two different part
lists hash alike. The hash function deliberately differs from the FNV-1a used by
the graph: `stable_node_id` justifies a non-cryptographic hash because the graph
is derived data where a collision costs at worst a missed reindex. An evidence
collision silently merges two facts, so that justification does not transfer.

`EvidenceRef::new` is left alone rather than changed under its 60-plus callers:
a reference a human reads does not need a verifiable identity, and churning
every existing id would buy nothing. `EvidenceRef::identified` is the
constructor for facts whose id carries weight, and it stores the producing
source in metadata so the id can be recomputed from the record —
`identity_is_intact` is what catches a rewritten observation or an id copied
from another fact. `is_canonical_evidence_id` lets a caller that requires
verifiable facts refuse a label-derived one: without it, a fact set mixing the
two satisfies "every cited id was supplied" while remaining collidable.

The identity inputs survive in `candidate_json`, which serializes the whole
`EvidenceRef`. They do **not** survive promotion into accepted memory: the
Markdown serializer writes `{id, kind, label, redacted, uri?}` and drops
`content_hash` and `metadata`. Verifiable identity is therefore a review-time
guarantee today. Carrying it across promotion is an additive on-disk change and
is not made here.

## D-LM-0043 — Review-queue dedup gains a two-level decision: candidate skip/create/none, then existing-item merge/delete

- **Date**: 2026-09-01
- **Status**: accepted

Every accepted-memory near-duplicate — lexical, confident vector, or
borderline vector — routed to the same undifferentiated "similar, review it"
outcome: a confident duplicate sat pending forever (no review mode ever
auto-decided it), indistinguishable in the queue from a genuinely ambiguous
borderline match. The dedup outcome is now an explicit two-level decision.

**Level one, per candidate** (`dedup::CandidateDedupDecision`, a pure
classifier over the two signals `review_modes.rs` already computed —
whether a duplicate was found, and whether it was confident or borderline;
neither existing threshold changes, D-LM-0020/D-LM-0023 hold exactly as
they are):

- `Create` — no duplicate found; unaffected, proceeds through the existing
  accept path.
- `Skip` — a *confident* duplicate (lexical, or vector cosine ≥ 0.86):
  redundant enough that it is not worth creating. Routed to
  `ReviewAction::IgnoreSimilar` — a variant that already existed in the
  wire format but had zero production callers before this decision; wiring
  it, not inventing a new one, is the change. Auto-applies in
  trusted/automatic mode (never manual/assisted, matching every other
  automated decision's gating), closing the item as `Rejected` instead of
  leaving it pending indefinitely. Never silently dropped — it is still a
  reviewable, audited decision, just no longer forced to wait for a human
  to notice it.
- `None` — a *borderline* vector match (`[0.83, 0.86)`): genuinely
  ambiguous. Always stays pending for a human; annotated with a level-two
  suggestion instead of the generic note it carried before.

**Level two, only when level one is `None`** (`dedup::ExistingItemDecision`,
suggested from the same contradiction signal (`is_contradiction`) the
auto-supersede path already computes — reused, not reimplemented — and
never auto-applied in any mode, per D-LM-0016):

- `Merge` — the candidate reads as a restatement, not a correction.
  Suggests `review merge`. A new `ReviewAction::MergeIntoMemory(MemoryEntryId)`
  extends the *existing* `review merge` confirmation path (previously typed
  only for merging into another *pending* review item) to also resolve a
  target that has no retained review-item row — an already-accepted memory,
  which is what a dedup suggestion's target actually is. Bookkeeping only,
  exactly like the existing `MergeInto`: it closes the item `Merged`, is
  never itself promotable, and never mutates the target — no status flip, no
  `MemorySuperseded` row. The target id is recorded in a new
  `review_items.merge_memory_target` column (schema v13) rather than reusing
  `supersede_target`, and surfaces in the audit trail only via the existing
  `ReviewDecisionRecorded` row's `merge_memory_target` field, since a
  bookkeeping-only decision gets no `MemorySuperseded`-shaped event of its
  own. An earlier cut of this decision reused `Supersede`'s exact promotion
  mechanics (retire-and-replace via `supersede_target`); rejected in review
  because it made `review merge`'s effect on an id depend purely on which
  table happened to hold a row for it — a pending item merged as pure
  bookkeeping, an accepted memory merged as a full promote-and-retire — same
  verb, silently different blast radius.
- `Delete` — the candidate contradicts the existing memory. Suggests
  `review delete-existing`, a new `ReviewAction::DeleteExisting(MemoryEntryId)`
  with no existing counterpart: unlike `Supersede`/`MergeIntoMemory`, the
  candidate is **not** promoted as a replacement — if it were worth
  keeping, the reviewer would merge/supersede instead. Deletes immediately
  when decided (calling the existing `delete_memory`, which already
  captures `before_body` per D-LM-0042) rather than deferring to a
  `promote` step, since — unlike a supersede — there is no new memory
  whose creation it needs to stay atomic with. The target is recorded in a
  new `review_items.delete_existing_target` column (schema v14) the
  moment `decide()` closes the item, and again in the
  `ReviewDecisionRecorded` audit row's metadata — both written *before*
  the actual `delete_memory()` call, so a crash or error between closing
  the item and performing the deletion still leaves a durable record of
  which memory the decision named, mirroring `MergeIntoMemory`'s
  `merge_memory_target` above.

Both new `ReviewAction` variants close their item on decide
(`localmind_review::decision_closes_item`/`state_after_decision`
extended); `ReviewModeReport` gains a `skipped` counter distinct from
`accepted`, so an auto-skip is never miscounted as an acceptance.

## D-LM-0042 — An audit event that retires an existing memory's content captures a size-capped before-body snapshot

- **Date**: 2026-09-01
- **Status**: accepted

`MemorySuperseded` and `MemoryDeleted` recorded only ids (the latter's
metadata was `{}`) — a retired memory's own wording had no other durable
record outside its Markdown file, which the machine-wide global store in
particular never puts under git, and `delete_memory` actually removes that
file (and its `memory_index` row) rather than merely flipping a status
column, making its case the sharper one: after a delete, the audit row
becomes the *only* surviving record of the exact wording. Both writes now
read the target's body *before* their respective mutation (the status flip;
the file removal and index delete) and embed it as `before_body` in the
existing freeform `audit_events.metadata_json` column — no schema change;
`MemorySuperseded`'s existing keys are extended, not replaced, and
`MemoryDeleted`'s previously-empty metadata gains its first field.

Scope confirmed empty beyond these two: `ReviewAction::MergeInto`
(D-LM-0038) closes a *review candidate* into another candidate's state — it
writes no `audit_events` row today and never touches an already-accepted
memory's body or `memory_index` row, so there is no second "merge"
content-retiring path to extend alongside them.

The snapshot is bounded at 16,384 characters (ellipsis-truncated beyond
that) — the same order of magnitude as the existing
`PROPOSAL_BODY_MAX_CHARS`/`PROPOSAL_EVIDENCE_MAX_CHARS` size discipline for
text embedded in a review/audit record rather than searchable memory. An
unbounded audit trail is a real growth risk over a long-lived project; a
capped one is not.

This does not relax **D-LM-0037**'s rule that its six ingest-side audit
producers (`SessionImported`, `TranscriptRedacted`, `SummaryCreated`,
`CandidateLessonCreated`, `DistillationCreated`, `ResearchInsightCreated`)
carry provenance metadata only, never generated content — neither
`MemorySuperseded` nor `MemoryDeleted` is one of the six, and **D-LM-0029**
already established that evidence/
content can legitimately survive in a review or audit record when the record
is what makes a retirement recoverable, which is exactly this case.
`before_body` is never promoted into searchable memory itself; it is
readable only by an operator through the existing `audit_records()` query
surface, the CLI `audit` command, and the web UI's audit detail view.

## D-LM-0041 — LocalMind may lease an exact owned embedding server but never control it

- **Date**: 2026-08-29
- **Status**: accepted

The configured embedding endpoint remains a generic OpenAI-compatible endpoint;
LocalMind must not infer that it is LocalBox. When a reachable endpoint has the
machine-global schema-1 ownership record for that normalized loopback socket and
exact live server PID, an embedding-capable CLI command acquires a unique RAII
lease for its complete one-shot or server lifetime. A reachable endpoint with no
valid matching record is user-managed: it is usable, but never leased or claimed.
An unreachable endpoint cannot create state.

The canonical filesystem transaction lives in `localmind-inference`, not either
product CLI. An exclusive file lock covers stale PID pruning, acquisition,
release, and the last-lease transition to `stopping`; that transition closes the
join-versus-shutdown race. Drop only removes the caller's unique lease. The
process owner receives the last-release token and remains solely responsible for
start/stop effects and for confirming teardown. Legacy plain-text ownership is
not enough for LocalMind to join; only the owner may migrate it after verifying
the external runtime PID and endpoint.

The CLI lifetime matrix is explicit: ingest docs, promotion, review-mode,
insights, MCP serve, and UI are best-effort and keep their lexical/no-vector
floor; non-dry backfill acquires only when its plan contains work and fails with
the exact config plus `localbox embed-serve` repair cue. Status, lexical memory
search, dry-run backfill, and other non-embedding commands take no lease.

## D-LM-0040 — The project key is a surfaced sync precondition, not a store location

`[sync] project_key`, the git-remote derivation behind it, and the
directory-name fallback all resolve through `ProjectIdentity`. Nothing called it.
The key was parsed, validated, and then ignored — the same defect LocalHub#87
names for `foreign_env_weight`, in the same `[sync]` section.

`localmind sync status` now reports the resolved key, the source it came from,
and whether that source agrees across machines without the user checking.
`ProjectIdentitySource::is_stable` makes that judgement and is the only place it
is made; a directory-name key is printed with the warning that names the config
key which fixes it. This is the half of the exchange a user can still get wrong
after enrolment succeeds, and it was the half nothing reported.

The surface is deliberately no larger than that. The project key names the
project for the people running the exchange. It does not relocate the project
store, which remains the project directory addressed by path, and it is not
carried inside an op-bundle, so it does not gate or route import. Making the key
routing-relevant would change the wire format and needs its own decision.

Deleting instead was rejected in both available sizes: removing `is_stable`
alone leaves `ProjectIdentity::resolve` unreachable and the defect intact, and
removing the module means withdrawing a documented, user-facing config key that
projects may already have set.

- **Date**: 2026-08-27
- **Status**: accepted

## D-LM-0039 — Successful sync snapshots retain just enough history to emit one review-gated tombstone

The stable per-device sync file remains a full snapshot of present syncable
memory. Alongside it, `export-cursor.json` records the ids and content versions
of the last successfully published snapshot. `SyncCursor::diff` now treats an id
present there but absent from the current syncable set as a deletion: it emits a
payload-free `Tombstone`, removes the id from the advanced cursor, and therefore
does not emit it on the following unchanged run. The cursor advances only after
the encrypted file is published; a failed publish may retry a tombstone rather
than silently lose it.

Import keeps the D-LM-0016 boundary: a tombstone only flags an existing active
memory for review. It never deletes or supersedes the peer's copy. A recreated
memory is a new create after its prior id left the export cursor.

This is a wire-capability change even though `Tombstone` was already declared.
Both the signed op-bundle and encrypted envelope move to format v2. Bumping the
outer envelope is deliberate: a pre-tombstone reader refuses v2 before decrypting
and deserializing the inner enum, while v2 readers remain able to consume v1.
Operators must upgrade all enrolled peers before introducing a v2 producer.

- **Date**: 2026-08-27
- **Status**: accepted

## D-LM-0038 — A merge suggestion becomes an explicit review decision with a durable target

`SuggestedAction::MergeIntoExisting` was live extraction vocabulary, while
`ReviewAction::MergeInto` had only consumers: no reviewer surface constructed
it. The CLI now exposes `review merge`. By default it converts the candidate's
`duplicate_of` annotation into the target `ReviewItemId`; `--target` lets a
reviewer choose another existing item explicitly. The store rejects missing and
self-referential targets.

A merge closes the source item as `ReviewState::Merged` and records both the
stable `"merge"` action label and its target. Schema v12 adds nullable
`review_items.merge_target`; nullable is intentional because historic rows may
already carry `reviewer_action = "merge"` without having stored the target.
Those rows remain readable, while new decisions preserve enough information to
explain where the item went. The review-decision audit metadata carries the same
target without copying candidate content.

- **Date**: 2026-08-27
- **Status**: accepted

## D-LM-0037 — Every declared ingest-side audit kind has a producer; audit metadata carries provenance, never generated content

The six ingest-side `AuditEventKind` variants were durable wire vocabulary but
had no producer. The operations themselves shipped, leaving imports, redaction,
summaries, candidate extraction, and batch insights absent from the history that
is meant to explain how reviewable and accepted memory came to exist.

All six remain in the wire schema and gain producers at the operation that first
makes their subject durable:

| Kind | Producer | Cardinality |
|---|---|---|
| `SessionImported` | successful transcript import after metadata is written | one per imported session |
| `TranscriptRedacted` | successful transcript import after the sanitised transcript is written | one per imported session, including zero-redaction passes |
| `SummaryCreated` | successful session closeout after summary, candidates, and queue writes succeed | one per closeout |
| `CandidateLessonCreated` | successful session closeout | one per extracted candidate |
| `DistillationCreated` | successful distillation batch after its derived record is written | one per stored insight |
| `ResearchInsightCreated` | successful research batch after its derived record is written | one per stored insight |

Subjects are stable session or candidate ids. Metadata may contain source/format,
counts, and batch/session provenance, but never transcript text, summary text,
candidate text, model output, or filesystem paths. Tests execute each operation,
assert its event, and pin that generated content is absent from metadata. No kind
is retired, so historical deserialization needs no fallback or migration.

- **Date**: 2026-08-27
- **Status**: accepted

## D-LM-0036 — Skill-draft refresh remains future work; an inert counter is not a maintenance capability

`SkillDraftStore::refresh_from_memory` looked like the refresh half of skill
maintenance but only counted active records with non-empty source ids. It wrote
nothing, inspected no source memory, changed no staleness state, emitted no
audit event, and had no caller. Keeping that public symbol would preserve a
false capability boundary: a future caller could report successful refreshes
while leaving stale skill evidence active.

The function is removed and the implementation table now describes only the
manual lifecycle that actually ships: source-memory provenance, explicit
retirement, and audited state changes. Automatic skill refresh/staleness remains
the future feature already named in `vision.md`.

A future implementation must make its state transition and trigger explicit —
including what superseded or deleted source memory does to an active skill — and
must prove the mutation with an acceptance test before the status table calls it
implemented. A no-op scan or record count is not a compatible substitute.

There is no compatibility cost: the workspace-internal method had no caller or
serialized/on-disk contract, and this decision does not alter existing skill
records.

- **Date**: 2026-08-27
- **Status**: accepted

## D-LM-0035 — Staleness flagging is symmetric: both directions reach both stores, and clearing is audited

A memory flagged as a staleness candidate is **excluded from the queryless
context primer** — `rank_and_render` skips `stale_candidate` — while remaining
fully visible to keyword search. That asymmetry is deliberate and fine. What was
not fine is that the flag was effectively **one-way**.

`clear_stale_candidate` had no caller in any surface: no CLI, no MCP, no UI, not
even a test. It was also scoped to the project store alone, as was
`flag_for_review`, while the freshness pass reached the global store through a
private connection-scoped path. The net effect: a freshness pass could flag
dozens of global lessons, each one silently dropping out of the primer, and no
public API could flag or unflag a global memory at all.

Both directions now span the project and global stores, matching
`list_stale_candidates`, and clearing writes a `MemoryFlagCleared` audit row.

The audit row is the part worth insisting on. Flagging was already audited;
clearing was not, so a lifted flag left no trace and was indistinguishable from
one never set. A lifecycle that can only be read in one direction cannot be
reviewed.

- **Date**: 2026-08-24
- **Status**: accepted

## D-LM-0034 — `local_only` constrains inference egress, not only storage scope, and it is enforced at the request

`local_only` is LocalMind's assertion that nothing leaves the machine. It
constrained only the *storage* scope: a configuration reading
`local_only = true` was accepted alongside an `embedding_base_url` pointing at
any reachable host, and prompt, document and memory text would be sent there.
A setting whose name overstates its guarantee is itself a defect, so the
setting is **redefined to mean what it says** rather than renamed to match the
narrower behaviour.

An inference endpoint now carries an `EgressPolicy`. The default,
`LoopbackOnly`, permits only literal loopback destinations — `localhost` and
the RFC 6761 `.localhost` TLD, `127.0.0.0/8`, and `::1`. `0.0.0.0` and `[::]`
are refused: they are bind-any *listen* addresses, and as a destination they
route to a real interface.

**No name resolution is performed, deliberately.** A hostname that resolves to
`127.0.0.1` when checked can resolve elsewhere when connected — the check and
the connection are separate lookups, and the interval between them is where DNS
rebinding lives. Only literal forms are accepted, so the guarantee does not
depend on a resolver's cooperation. The cost is that a hostname alias for the
local machine is refused; that is the intended trade, and the refusal names the
host and says what to do instead.

**The check runs at the request, not at configuration load.** Validation that
runs once can be true when it runs and false when the request is made: a file
edited afterwards, a construction path that skips validation, a value threaded
through code that never saw the check. Construction still rejects an unusable
endpoint, but that is a courtesy so the failure names the configuration rather
than a later request — it is not the guarantee.

`EgressPolicy::Unrestricted` exists as a seam and is not reachable from
configuration. It cannot become reachable by accident: `local_only = false` is
rejected outright (`RemoteLearningUnsupported`), so there is no configuration
in which the loopback constraint is off. That cross-crate link is pinned by a
test, because the two halves live in different crates and relaxing the
rejection would otherwise silently widen what the inference layer permits.

**Compatibility.** A configuration pointing inference at another machine — a
model server on the LAN, a hostname alias, a tunnelled remote — stops working
and reports why. That is the point of the change rather than a side effect:
such a configuration was already outside what `local_only` claimed, and it was
silent about it.

- **Date**: 2026-08-24
- **Status**: accepted

## D-LM-0033 — Agents propose lessons directly into the review queue; the source is recorded and nothing auto-accepts

An agent (Claude Code, Codex, or any host) can submit a distilled lesson it
learned *without* a transcript closeout, through `ReviewQueue::propose`
(surfaced as the `localmind propose` CLI and, host-side, a `memory_propose`
tool). The proposal becomes a **pending** review candidate — never an accepted
memory: the D-LM-0016 human-review gate is the only promotion path, and a
proposal is deduplicated against existing pending candidates exactly like an
extraction (a restatement bumps `seen_count`, it does not add a row). The
write-time quality classification (D-LM-0024) is applied and, when it flags the
lesson, attached as a review note; a low-quality proposal is still queued, never
dropped.

The human-only gate is structural: `source = Some(..)` excludes a proposal from
trusted/automatic promotion. Propose-time duplicate probing reuses the same
accepted-memory lexical and optional semantic ladder as review-mode processing;
an accepted-memory match is annotated as `duplicate_of`, never silently merged
or promoted. Exact retries are no-ops (an explicit idempotency key conflicts if
reused with different content), near-pending merges return the survivor's real
candidate id, and store-level length/count bounds apply equally to CLI and MCP.
Schema v11 stores only a SHA-256 proposal id, content fingerprint, and survivor
mapping, so that retry contract also holds when pending dedup merged the first
call into a differently-id'd row; raw idempotency keys and proposal text are not
stored in the receipt.
The MCP surface declares an output schema and returns the same object as both
structured content and JSON text. Its hints are `readOnlyHint=false`,
`destructiveHint=false`, `idempotentHint=true`, and `openWorldHint=false`; a
server process also caps proposals so a looping caller cannot grow the queue
without bound.

The candidate records the proposing agent in a new, optional
`CandidateLesson.source` field (`#[serde(default)]`, so candidate JSON written
before proposals existed still loads; no SQL migration — candidates are stored
as JSON blobs). `source` is a provenance/retrieval cue for the reviewer, not a
trust signal: a proposal from an agent is reviewed exactly as an extracted
candidate is. The proposal's scope (`Project` / `Global`) maps to the candidate
destination; `title` is the reusable one-line lesson (the summary), `body` the
rationale, and `evidence` is reviewer-only context that is never promoted as
memory text. Review list/inspect surfaces show the recorded source.

This is the keystone of the agent knowledge-loop: it is the write path
that lets cloud agents grow the local store, so local models inherit their
knowledge — while the review gate keeps David the sole acceptor.

## D-LM-0032 — The review screen offers an All view that maps to the unfiltered listing and carries no bulk-selection surface

- **Date**: 2026-08-05
- **Status**: accepted

The review state filter (LocalHub#31) lists only the six concrete states, so a
reviewer who does not remember which decision they made cannot answer "what is in
this queue?" in one view — even though `api_review_list` already returns every
state when the `state` query parameter is omitted (LocalHub#54). The fix is
frontend-only: the state selector gains an **All states** entry with an explicit
empty value, and the review request omits `?state=` entirely for that view. There
is no backend, schema, or API change.

`Pending` remains the default landing view. In the All view each row is prefixed
with a chip carrying its own state, and accepted/edited rows keep their existing
`promoted` / `awaiting promotion` chip, because a mixed list is otherwise
unreadable. Per-item actions stay state-gated (accept/reject/defer only on
`Pending`, promote only on accepted/edited awaiting promotion), so they remain
correct in a mixed list.

The All view has **no bulk-selection surface** — no select-all, no count pill, no
bulk action buttons, no per-row checkbox, and the `x` select shortcut is inert
there. `ReviewQueue::decide` is an unguarded update, so a bulk decide over a mixed
selection would flip, for example, a rejected item back to accepted; a whole-queue
view is not a safe place to offer that. The bulk affordances remain exactly as
before in the named-state views.

## D-LM-0031 — The Skills review tab is a distinct surface that reads discovery proposals and delegates every mutation to LocalPilot

- **Date**: 2026-07-24
- **Status**: accepted

Skill-discovery review (LocalHub#41) is a **separate** surface from the memory
review queue — skill recommendations are not memory candidates and must not enter
that queue. A dedicated **Skills** tab reads the review proposals a companion tool
(LocalPilot) writes to `<project>/.localpilot/skill-proposals.toml` from its
read-only discovery lane, groups them by repository, and shows the query, source,
resolved commit, catalog root, ranked skills, primary recommendation,
confidence/rationale, validation state, intended scope, and last-seen.

LocalMind never registers a source or installs a skill itself. Every mutation
delegates to LocalPilot's `skills` CLI (issue #40), inheriting its confirmation,
trust, provenance, and atomicity invariants unchanged. `defer`/`reject` are local
state transitions written back to the same file; `add-source`/`install-one`/
`install-all` shell out to `localpilot skills …`. Installing from an unregistered
source registers-then-installs as one operation and **rolls the fresh registration
back** if the install fails, so nothing partial remains. A repository whose fetched
commit differs from the one recorded at discovery is flagged as drift so the
reviewer re-reviews before trusting the result. The reviewer may retarget an
action's project/global scope before acting.

The read/state-update lives in `localmind-store::SkillProposalStore` (tolerant of
unknown fields so a newer producer never breaks the reader); the delegation lives
in the `localmind-cli` Skills backend behind an injectable command-runner seam so
the flow is testable without the real binary or any network.

## D-LM-0030 — Reviewer identity is asked for, persisted per browser, and required before any decision; it is never pre-filled

- **Date**: 2026-07-24
- **Status**: accepted

The review UI shipped with a hardcoded `reviewer` default (a real maintainer's
name) and never persisted what a reviewer typed, so every page load silently
restored the default and the append-only audit log accumulated decisions
attributed to someone who did not make them (LocalHub#35). An audit log that
cannot answer "who accepted this" on a multi-maintainer project is worse than
no log — it answers wrongly, with confidence, and cannot be corrected without
rewriting a record that is contractually append-only.

Decision:

1. **No pre-filled identity, ever.** The reviewer field ships empty; an
   embedded-asset test asserts the UI carries no hardcoded name.
2. **Identity is per browser origin, not per project** — stored in
   `localStorage` under `localmind.reviewer`. The human is the same across
   projects; the projects differ, the reviewer does not.
3. **First run blocks decisions, not browsing.** With no stored identity, a
   non-dismissable modal asks who is reviewing; accept / reject / defer /
   edit / promote and the bulk actions are disabled and refuse to fire, while
   Memory, Docs, Graph and Audit stay browsable. Editing the header field
   updates the stored identity; clearing it re-opens the modal.
4. **Whitespace never becomes an actor.** The UI trims and rejects
   empty/whitespace-only names; the server trims too and collapses blank
   input to the defensive `ui` fallback, which exists only for direct API
   callers — the UI never relies on it.
5. **Existing misattributed rows stay.** The audit log is append-only;
   retroactively relabelling history would be a second falsehood on top of
   the first. The record is corrected going forward, not rewritten backward.

## D-LM-0029 — A review candidate carries its source evidence separately from its lesson; excerpts need a reviewer's edit before promotion

- **Date**: 2026-07-23
- **Status**: accepted

Hosts that generate candidates from gathered sources (e.g. web research) need
the reviewer to see the complete source, but fusing the source into the
candidate's summary meant promotion wrote the whole dump into searchable
accepted memory — in the field, entire web pages (navigation chrome included)
became "lessons" with the trust and searchability bonuses of curated
knowledge (LocalHub#24). Being provenance-backed and being memory-ready are
different properties.

Decision — three parts:

1. **`CandidateLesson` gains `evidence_text`** (optional, additive): the full
   carried source, rendered by review surfaces under the summary so the
   review experience keeps the complete evidence, while promotion writes
   only the summary (or the reviewer's replacement) into the memory body.
   Evidence and provenance survive in the review item and audit records —
   never in searchable memory text.
2. **`requires_edit_before_promotion`** (optional, additive) marks a summary
   that is a provenance-backed excerpt rather than a standalone reusable
   lesson. Promotion of such an item is refused with a typed, actionable
   error until a reviewer supplies a replacement (`Save edit`); the item
   stays fully visible and editable, and nothing is deleted. Legacy
   fused-body items carry neither field and promote exactly as before.
3. **`Quality` gains `EvidenceDump`**: text dominated by a carried fenced
   evidence block, or long sentence-free web boilerplate (navigation chrome,
   menus), is not a distilled lesson. The one shared classifier labels it at
   write time and — through the existing retroactive freshness pass — flags
   *existing* accepted memories with that shape for manual review
   (flag-only; D-LM-0016's never-auto-delete holds).

## D-LM-0028 — Accepted-memory keyword search is disciplined: match-centred snippets, stopword-stripped queries, and a term-coverage gate

- **Date**: 2026-07-23
- **Status**: accepted

Accepted-memory FTS matched against the entire body but represented every hit
by its first 160 characters, and turned every whitespace-separated query word
into an OR-ed prefix phrase. In the field (LocalHub#27) that combination made
retrieval dishonest at both ends: a genuine match deep inside a large memory
was shown as unrelated boilerplate (navigation chrome, page headers), and one
incidental common token — or a bare stopword — made large unrelated memories
eligible. Every downstream consumer (the MCP tool, context export, the host's
always-on injection and cross-source pack) inherited both defects.

Decision — four parts:

1. **Snippets are match-centred.** A search hit's snippet is an FTS5
   `snippet()` window over the body (32 tokens), so the text shown for a hit
   always contains matched terms, wherever they sit in the body. The snippet
   is a *window*, not a body proxy: merge-time dedup (project-over-global
   precedence) compares full bodies instead.
2. **Queries are normalized.** Terms are trimmed of non-alphanumeric edges,
   stopwords are dropped from a deliberately small, technical-text-safe list,
   and an all-stopword query returns nothing rather than everything.
3. **Prefixes must stay selective.** Terms below four characters match
   exactly; longer terms keep prefix recall. A short common fragment must not
   fan out across unrelated vocabulary.
4. **Multi-term queries need coverage.** With three or more significant
   terms, a body matching fewer than two of them is an incidental hit and is
   dropped. Two-term queries deliberately keep single-term recall — the
   partial hit already ranks below full matches, and model-facing surfaces
   are bounded (the MCP `memory_search` tool now takes a `limit`, default 8).

Unchanged, deliberately: project-over-global precedence, the bounded keyword
candidate floor, and the optional-rerank contract (rerank may reorder eligible
keyword candidates but never introduces new ones and never fails the
no-embedding path). A numeric bm25 score floor was considered and rejected —
bm25 magnitudes are corpus-dependent, so a fixed cut-off would be arbitrary
(the coverage gate is the relevance floor).

## D-LM-0027 — Cross-device sync is encrypted, folder-carried, and review-gated; it reuses the signed-bundle machinery rather than forking it

- **Date**: 2026-07-12
- **Status**: accepted

Memory should follow a user across their machines, but doing so safely rules out
the obvious shapes: a cloud service (a third party holds the knowledge), plaintext
in a synced folder (the transport provider reads it), and last-writer-wins merge
(silent knowledge loss). LocalMind already had the hard parts from the
signed-portable-bundle work (D-LM-0018): an Ed25519 identity, fail-closed
verification against a local trust list, and a review-gated importer, plus the
never-auto-delete/route-to-review invariant (D-LM-0016), embedding dedup
(D-LM-0020), and the write-time quality gate (D-LM-0024). Sync is therefore a thin
layer over that machinery, not a second system.

Decision — five parts:

1. **No networking; a dumb folder is the transport.** LocalMind opens no sockets
   for sync. The user points it at a folder their own tooling already
   replicates (Syncthing, OneDrive, a share, a private git repo). Sync is
   command-driven (`localmind sync run`/`status`), not a daemon.

2. **Per-device identity + out-of-band enrollment.** Each device gains an X25519
   encryption keypair beside its Ed25519 signing key (same `0600` key-store
   hygiene). A device publishes a **card** (its label + both public keys); the
   local trust list doubles as a **device registry** (an added, optional
   encryption key per entry). Enrollment is refused unless the fingerprint the
   user confirms out-of-band matches the card — the card's own JSON deliberately
   omits the fingerprint so it cannot vouch for itself. Revocation drops a device
   as both an encryption target and a trusted signer.

3. **Signed, then sealed, incremental op-bundles.** A payload is a set of
   create/update/supersede/tombstone ops over accepted memory, signed by the
   **same** Ed25519 signer as the portable bundle (the shared logic is extracted,
   so there is one signer, not two) and then sealed to every enrolled device with
   a NaCl sealed box (`crypto_box`: X25519 + XSalsa20Poly1305). **Fail-closed:** a
   bundle that cannot be encrypted to at least one enrolled device is never
   produced, so the folder only ever holds ciphertext. Each exporting device
   owns one stable file named by its Ed25519 signing fingerprint and atomically
   overwrites that full snapshot on every run. Op identity is content-addressed
   and conflicts route to review, so the version stamp is a content fingerprint,
   not a causal counter (a vector clock would be an optimization the
   never-auto-delete posture does not need). The crypto crate is pinned pure-Rust
   within MSRV 1.82; no bespoke crypto.

4. **Review-gated import with fail-closed trust.** On a run, each peer bundle is
   parsed tolerantly (a partial transport write or a foreign file is skipped),
   decrypted with this device's key (skipped if not a recipient), and verified —
   an **unknown signer is rejected fail-closed**. Every accepted op becomes a
   *review candidate* (never straight to active memory), inheriting the existing
   dedup + quality gate at the accept seam. A same-memory divergence routes to
   review under a fresh id so promotion can never overwrite the local memory (no
   last-writer-wins); a proposed deletion flags the memory for review (never
   auto-deletes). A per-peer cursor plus a local-identical check make re-runs
   idempotent and prevent echo loops. Auto-accepting an enrolled device's ops is
   deliberately not done — the safe review-everything posture ships.

5. **Environment scoping; derived state never syncs.** Every memory carries a
   *sync disposition* (`sync`/`machine_local`/`sync_annotated`) over its scope —
   durable `Project`/`GlobalUser` knowledge syncs, `Session`/`Research`/`Skill`
   stay local — and syncable knowledge is stamped with the machine that wrote it.
   A path-independent project identity (the normalized git remote, else an
   explicit key) maps the same repo at different paths to one store. The vector
   index, code graph, and usage counters are never in a payload; an import
   re-embeds locally through the existing promotion hook. Retrieval down-weights —
   never drops — a lesson whose origin machine differs from the one retrieving it,
   so a machine-specific tip does not pollute the wrong box.

Consequences: cross-device memory is confidential to the owner's devices,
tamper-evident, and never merged without a human; the transport is replaceable and
untrusted; and the whole feature is a module behind CLI subcommands that can be
removed without touching the store. Reuses D-LM-0016 (route-to-review /
never-auto-delete), D-LM-0018 (signed bundles, local trust, fail-closed verify),
D-LM-0020 (dedup), and D-LM-0024 (quality gate). Known residual, documented
limits: the ciphertext's size and the recipient count/timing leak even though the
content does not. The stable filename also reveals which pseudonymous enrolled
device wrote a bundle to anyone who can list the folder; conflict reconciliation
is human, not automatic. See
`docs/on-disk-contract.md` for the storage contract.

> **Amended 2026-08-27 — the sync filename is the exporting device's signing
> fingerprint, not a ciphertext content address.** One stable name is part of
> the exchange shape: it lets a device replace its full snapshot atomically and
> lets peers exclude their own bundle without a manifest or reaper. Content
> addressing would create a new artefact whenever ciphertext changes and would
> therefore require retention, supersession, and cleanup semantics that this
> design does not have. The filename exposes the pseudonymous writer identity to
> the folder transport; memory titles, ids, and counts remain absent. The unused
> `EncryptedBundle::content_address` helper is removed so the code cannot imply
> the rejected contract.

> **Amended 2026-08-27 — foreign-environment ranking compares persisted device
> labels at the engine search boundary.** The live search index carries
> `origin_device`, not a second full `EnvFingerprint`, while `ProjectConfig`
> supplies the retrieving device label and `foreign_env_weight`. Consequently,
> `hybrid_memory_search` owns the one comparison used in production: a non-empty
> unequal origin label multiplies the final score by the configured weight, and
> `1.0` restores the unweighted order. The unused
> `EnvFingerprint::is_same_machine` method is removed rather than preserving a
> competing OS/architecture comparison that the ranking path cannot execute.
> An integration test reads both weight values through `ProjectConfig` and
> asserts their final orders, binding configuration to host-consumed retrieval.

> **Amended 2026-08-27 — deletion history is the export snapshot cursor, and
> tombstone-capable wire payloads are v2.** The stable device artefact continues
> to contain a full snapshot of present syncable memory. Its local
> `export-cursor.json` remembers the last successfully published ids so an id
> that disappears produces exactly one tombstone; inbound per-peer cursors keep
> their separate import-idempotence role. D-LM-0039 records the retry posture,
> review-only destination behavior, and the op-bundle plus envelope v2 rollout
> gate.

## D-LM-0026 — The retrieval rerank stage is host-wired, not deleted; the stored-vector entry point is the host seam

- **Date**: 2026-07-07
- **Status**: accepted

`localmind-search` (hybrid memory search, the deterministic rank blend, and
the opt-in embedding rerank stage) plus the `[retrieval] rerank` /
`rerank_window` config keys shipped engine-side with **zero consumers**,
while the reference host ran its own retrieval — the exact
parallel-implementations drift the ecosystem rules exist to prevent. The
owner decision is **wire, not delete**: the capability was built and
extended deliberately (D-LM-0020/0022/0023 all invest in this crate), the
config keys are shipped and documented, and the CPU embedding infrastructure
already exists.

How it is wired:

1. **`rerank_scored`** joins `rerank_hits` as the crate's second rerank entry
   point: it reorders an already-ranked candidate list by *precomputed*
   query-to-hit cosines. A host that has already scored its candidates
   against the stored `vector_index` (the injection path does, for its
   relevance gate) reuses those scores instead of re-embedding hit texts per
   query — no second embedding pass on a latency-sensitive path.
2. **Same contract as `rerank_hits`:** only the top `rerank_window` hits may
   move; the tail keeps blend order; a hit without a stored vector keeps its
   exact slot (unknown relevance never demotes below the deterministic
   blend); fewer than two scored hits, or a sub-2 window, is the identity.
3. **The `[retrieval]` keys govern it end-to-end:** `rerank = false` (the
   default) or no embedding endpoint ⇒ the host path is byte-identical to
   the unranked flow (`ProjectConfig::rerank_active` stays the single gate).
4. The keyword search stays the **candidate floor** (D-LM-0022): rerank
   reorders keyword candidates, it never introduces hits of its own.

The host consumption itself (which host, which call site) is a host decision;
the engine guarantee is that both rerank entry points behave identically with
the stage off. Supersedes the "library-only, wire-or-remove" limbo recorded
by the 2026-07-06 environment review.

> **Amended 2026-08-24 — how the reference host actually resolved it.**
> LocalPilot exercised the "host decision" clause above and did **not** consume
> `rerank_scored`. Its ADR-0163 (refining ADR-0110) fuses the keyword and dense
> rankings with Reciprocal Rank Fusion in its own `fuse.rs`, which ranks on
> *position* rather than reordering a blend by precomputed cosines — a different
> algorithm, not a different call site, so consuming `rerank_scored` was not
> available to it without discarding ADR-0110.
>
> Two things follow, and both are recorded here rather than left implicit:
>
> 1. **`rerank_scored` has no production caller and is disclosed as
>    library-only.** It is not dead code to delete: this decision built it
>    deliberately, the contract holds, and a host that wants windowed
>    cosine-reorder semantics can still consume it. But no host does today, and
>    a reader should not infer one from this decision's text.
> 2. **The `rerank_window` contract above still binds the host**, and LocalPilot
>    now honours it: only the leading `rerank_window` hits may move and the tail
>    keeps keyword order. It had been reading the key and discarding it,
>    reordering the whole candidate list. Removing the key host-side was
>    considered and rejected — this decision ships and documents it, and the
>    engine's own entry points still honour it, so removal would have left one
>    config key meaning two different things at its two ends.

> **Amended 2026-08-26 — the non-rerank memory-search surface is now host-wired.**
> LocalPilot's production `context_hits` path now depends on
> `localmind-search` and calls `hybrid_memory_search`; the host-owned RRF module
> and its duplicate keyword/dense fusion were removed. To preserve LocalPilot
> ADR-0110/0163 rather than replacing one drift with another, the engine entry
> point now owns that exact contract: BM25 is the candidate floor, a kind-scoped
> dense scan supplies cosines, Reciprocal Rank Fusion uses `k = 60`, cosine
> breaks fused ties, and `rerank_window` bounds movement. The same boundary also
> applies `foreign_env_weight`, so D-LM-0027's foreign-machine down-weight is no
> longer stranded outside every host. Language filtering and the evaluation-only
> coverage-gate seam also pass through the engine boundary.
>
> `rerank_scored` remains library-only exactly as recorded in the 2026-08-24
> amendment: it implements cosine-slot reranking, not RRF. The workspace/graph
> search entry points likewise remain reusable engine APIs, but the crate itself
> now has a shipped dependency edge and its accepted-memory fusion path has one
> production implementation. LocalPilot carries a dependency/decision contract
> test that allows exactly its adapter crate to consume `localmind-search`; a
> consumer being added or removed therefore requires this decision to move too.

## D-LM-0025 — OKF (Open Knowledge Format) interop is an import/export profile over the canonical Markdown format, not a storage switch

- **Date**: 2026-07-04
- **Status**: accepted

Google Cloud published the Open Knowledge Format (OKF) v0.1 (2026-06): organizational
knowledge as a directory of Markdown files with YAML front matter, only `type`
required, reserving `title`/`description`/`resource`/`tags`/`timestamp`, with
no-front-matter `index.md` navigation and a markdown-link concept graph. LocalMind
already stores accepted memory as Markdown + front matter with a richer schema — and
adds embeddings, semantic dedup, signed portable bundles, review-gating, and a
quality gate, none of which OKF v0.1 has. The value of OKF is therefore
interoperability, not a better engine.

Decision — a bidirectional OKF **profile** over the canonical `MarkdownMemoryFormat`,
never a second store:

1. **Export** (`OkfFormat::to_okf`) reuses `MarkdownMemoryFormat::serialize` verbatim
   and prepends the OKF reader-facing keys (`type`/`title`/`description`/`resource`/
   `timestamp` + `okf_version`). The native block is still present, so the file is at
   once a conformant OKF concept and a lossless LocalMind memory — losslessness is
   *structural* (the native serialization stays the source of truth), not a separate
   field map that can drift.
2. **Import** (`OkfFormat::from_okf`) delegates to `MarkdownMemoryFormat::parse` for a
   LocalMind-origin file (detected by the native keys — a lossless round-trip) and
   synthesizes a low-trust entry from the reserved fields for a *foreign* concept
   (unknown `type` → `Other`, conservative confidence, `scope = Project`, a
   deterministic `okf-<hash>` id). The foreign reader accepts inline-flow YAML the
   canonical block reader does not, scoped to the OKF module.
3. **Bundle import is review-gated and untrusted.** An OKF bundle is unsigned, so
   every concept enters the review queue flagged untrusted — never auto-accepted
   (D-LM-0016) — is quality-gated (D-LM-0024) at the accept seam, and is embedded at
   promotion (never at import, so the gate is never bypassed). This is the OKF-shaped
   sibling of the signed-bundle import (D-LM-0018): OKF has no provenance, the Ed25519
   bundle does; the two coexist and are not merged.
4. **Export reuses the signed-bundle exporter** for scope selection and
   defence-in-depth secret redaction, then writes concepts into per-`type` directories
   with no-front-matter `index.md` navigation. The concept graph lives in the index
   files and each concept's native `supersedes`/`contradicts`, never injected into a
   concept body (which would break the byte-lossless round-trip).

Scope: OKF is import/export only; the SQLite+Markdown store stays canonical, and
embeddings/signing/dedup/review-gating are unchanged. Pinned to OKF v0.1
(self-described "not a finished standard"): the adapter depends only on `type` + the
reserved set and emits `okf_version` so drift is detectable; later versions are out of
scope. Conformance is proven against Google-`knowledge-catalog`-shaped fixtures. CLI:
`localmind okf import <dir>` / `localmind okf export <dir>`. Reuses D-LM-0016
(never auto-delete / route-to-review), D-LM-0018 (bundle import + trust classes),
D-LM-0024 (quality gate).

## D-LM-0024 — Lesson quality is a write-time gate and a retroactive freshness reason, routed to review, never deleted

- **Date**: 2026-06-30
- **Status**: accepted

A model-pinned benchmark showed accepted learning is net-positive but noisy:
tooling/process artifacts (a working-directory or build-wrapper note) and
over-fit, exercise-specific claims (a concrete method call welded to one
exercise's identifiers) auto-accepted and then mis-injected into unrelated
tasks, regressing them. The accept path had dedup, confidence, and conflict
gates but no **quality** dimension, and tooling/process/debugging lessons
globalize machine-wide, so a bad one spread.

Decision — one deterministic, offline classifier, `classify_quality(category,
summary, body) -> {General, OverFit, ToolingNoise}`, used at three seams (mark,
enforce, retroactive) so they can never diverge:

1. **Marked at extraction** (`annotate_candidate`, both the deterministic and the
   model paths) in `review_annotation.notes`, so the verdict shows in
   `candidates.json` and to an Assisted reviewer.
2. **Enforced at the accept seam** (`review_modes::apply_project`): under
   trusted/automatic mode a non-`General` candidate is **withheld from auto-accept
   and routed to manual review**, treated exactly like a duplicate. Manual and
   Assisted modes are unchanged. Nothing is discarded.
3. **Retroactive** (`freshness::classify`): a `LowQuality` reason — the most
   actionable, **age-independent** — flags an already-stored bad lesson (one that
   predates the gate) for review across the project and global stores, honouring
   the existing per-run cap and dry-run.

The classifier is conservative (route, don't drop): the cost of a wrong label is
bounded to "a human re-judges it", because **nothing here deletes** — the standing
never-auto-delete invariant (D-LM-0016), the same route-to-review path the
freshness pass already uses. An error-code/diagnostic recipe stays `General`
(specific but generalizable), and a path/shell phrase inside a security or
architecture lesson is not read as tooling noise (the category gate). Markers
match whole words/phrases, never bare substrings, so a marker cannot fire inside
an unrelated word. Refines D-LM-0005 (evidence-grounded extraction) with a quality
axis; reuses D-LM-0016.

## D-LM-0023 — The semantic (vector) rung reaches the machine-wide global store

- **Date**: 2026-06-29
- **Status**: accepted

D-LM-0020 made accepted-memory dedup embedding-backed but scoped it explicitly
"to the project vector store … broadening to global vectors is a later step."
That later step was never taken, and the gap was load-bearing: `GlobalUser`-scoped
lessons (cross-project tooling, debugging, process, anti-pattern knowledge —
D-LM-0017) embed their vectors into the **global** `vector_index`, but
`MemoryPersistence::vector_search` queried the **project** index only. So the
semantic dedup rung embedded the candidate, searched an empty project index, found
nothing, and — under automatic mode — auto-accepted near-identical global
paraphrases (a warm run accepted several "PowerShell `&&`" restatements; three
pairs measured cosine 0.881–0.896, well above the 0.86 bar, yet `review_items =
0`). The lexical rung was already global-aware (`search_lang`), so this was an
asymmetry: a primitive that forgot `self.global`. The **same** one-line asymmetry
also blinded global semantic *retrieval* — `localmind-search::hybrid_memory_search`
surfaces a global memory by keyword but, using the same project-only
`vector_search`, never gave it a vector-score contribution.

Decision — three parts, refining D-LM-0020 and reusing D-LM-0010/0017:

1. **`vector_search` is global-aware.** It scans the project **and** the global
   `vector_index`, merging scored candidates with **project precedence** (project
   rows lead; a global row whose `(subject_kind, subject_id)` is already present is
   dropped), then ranks and truncates the combined set — mirroring the
   already-shipped `search`/`search_lang` project+global merge. The fix is made
   once in the shared primitive, so **both** callers (review-mode dedup and
   hybrid retrieval) become global-aware together; no second vector store, no
   forked path.
2. **Duplicate-probe headroom.** `vector_duplicate_of` fetches several nearest
   vectors (mirroring retrieval's `limit.max(20)`) and filters to
   `subject_kind == "memory"` before taking the top, so a higher-ranked
   non-memory subject (e.g. an ingested code chunk) cannot hide a real
   accepted-memory duplicate behind it.
3. **A route-to-review band, not a lowered merge bar.** The confident bar stays
   `VECTOR_DUPLICATE_SIMILARITY = 0.86`; a new `VECTOR_REVIEW_BAND = 0.83` flags a
   *borderline* duplicate for the cosine range `[0.83, 0.86)`. Both tiers route to
   review (the annotation's `duplicate_of` is set and automatic mode holds the item
   for a human); the band only widens what a reviewer sees and **never** auto-merges
   or deletes — the standing **D-LM-0016** invariant. The edges stay test-pinned
   named constants (D-LM-0020's posture), not a learned or TOML-tunable knob; 0.83
   is evidence-derived from the observed paraphrase cluster (0.80–0.95) and sits well
   above the ≲0.6 distinct region.

Safety holds end to end: with embeddings unavailable the semantic rung is skipped
and behaviour is byte-identical to the lexical-only contract (best-effort, D-LM-0020
posture), pinned by a no-regression test. The net effect is *more* candidates
routed to human review and global semantic retrieval restored — never a deletion,
never a silent merge. See `docs/on-disk-contract.md` for the storage contract.

## D-LM-0022 — Ingested chunk knowledge is semantically retrievable: language-tagged, embedded, hybrid-retrieved — lifting the keyword-only-v1 deferral

- **Date**: 2026-06-28
- **Status**: accepted

The ingest chunk store behind a host's `knowledge_search` was keyword-only
(FTS5 + bm25). Chunk embeddings were deferred in the IngestKnowledgeHardening
work — **D009 (2026-06-17): the ingest-embedding gap was abandoned** on YAGNI /
no-evidence grounds (the D005 evidence bar — a fixture
showing keyword-only ranking a semantically-relevant chunk below the budget
cutoff where an embed would surface it — was unmet), with the explicit clause
*"Gap C may be reopened as a fresh plan if recall proves insufficient at scale."*

That reopen clause is now exercised, and the precondition has changed: the
SemanticMemoryEmbeddings work (D-LM-0020) stood up a reusable CPU embedding
server and the full embed/vector/language infrastructure for accepted memory.
So ingested chunk knowledge becomes semantically retrievable by **reusing the
engine's existing primitives**, not by building a second path:

- **Language tag** each chunk by its file extension via `language_for_extension`
  (the same map accepted-memory tagging uses), and filter retrieval to the
  workspace's dominant language (`detect_workspace_language`), `NULL` always
  eligible — mirroring accepted-memory `search_lang`.
- **Embed** each chunk best-effort into a chunk vector index that mirrors the
  `vector_index` shape (D-LM-0003: rebuildable SQLite LE-f32 BLOB, exact cosine
  in Rust), reusing the embedding endpoint and the `InferenceCapability` gate, and
  content-fingerprinted so an unchanged chunk is not re-embedded.
- **Hybrid retrieval**: blend keyword (bm25) and cosine over the stored chunk
  vectors. Keyword stays the **floor** — a keyword hit always outranks a
  vector-only hit; cosine only sub-orders and adds recall. This is the same
  additive-over-deterministic posture as D-LM-0010, applied to the ingest layer.

This **supersedes** the IngestKnowledgeHardening D009 deferral. The guarantees of
the deferred-from state are preserved: embeddings are opt-in (only active when an
embedding model is configured) and best-effort (a down/unconfigured endpoint
writes no vectors and never fails ingest), and with embeddings absent the keyword
contract is byte-identical to before. The chunk store and `knowledge_search` are
host-side (LocalPilot); this decision records the **engine-pattern reuse** that
makes the lift correct — one embedding path, the `vector_index`/cosine pattern,
and the language map shared across accepted memory and ingest.

## D-LM-0021 — Accepted memory has a proactive lifecycle: usage-tracked, freshness-flagged, review-gated, never auto-deleted

- **Date**: 2026-06-28
- **Status**: accepted

The store accumulated and was semantic-deduped and language-tagged, but had no
*proactive* lifecycle: a lesson about a deprecated flag/API lived forever unless
something contradicted it, and the change-aware staleness flag only fires for
memory anchored to a project's code — so the ~140 non-code-anchored global lessons
(language idioms, tooling notes) were never re-checked, and there was no usage
signal to surface dead weight. This adds the missing freshness/relevance half.

Decision — three additive pieces, all routing through the **existing** review gate
(`flag_for_review` → review queue), **never auto-deleting** (precedent D-LM-0016):

- **Usage tracking (schema v8).** `memory_index` gains `hit_count` (default 0) and
  `last_used_at`, bumped when a memory is injected into a turn. The bump is
  best-effort and **post-turn, never on the retrieval read path** — retrieval stays
  read-only and fast. The columns are runtime-accumulated (a reindex resets them to
  zero-usage); pre-v8 rows upgrade as zero-usage.
- **A deterministic, offline freshness pass.** It flags accepted memory for review
  by three independent, conservative heuristics — age, never-retrieved-after-a-grace
  (the grace is essential since every memory starts at zero usage), and a
  version-sensitive keyword/semver heuristic — across the **project and global**
  stores, covering the non-code-anchored lessons the change-aware flag misses. It
  only *flags for review*; it never deletes, never re-ranks, and a per-run cap plus
  a dry-run keep it from flooding the queue. The selection logic is pure and
  fully offline-testable.
- **Optional source re-validation (opt-in, default-off, disclosed).** A sampled
  pass asks the configured model whether version-sensitive lessons are still
  current and routes a "no longer true" verdict to review. It is the deeper,
  network-touching check; the offline freshness pass is the default. Egress is the
  caller's explicit, disclosed choice (a preview contacts nothing). The
  sample→check→flag logic is decoupled from the model by a verdict-source trait, so
  it is offline-testable with a fixture; the live run is opportunistic.

A human (or the existing automatic-review mode) decides every flagged lesson;
retirement is supersede (reversible, D-LM-0008) or an explicit delete. Nothing in
the lifecycle silently loses a lesson, and nothing slows a turn. Operator-invoked
via the host CLI (no background daemon). Acceptance is the deterministic offline
suite; a live re-validation run is opportunistic (egress policy, offline-bar
policy). Refines D-LM-0011 (extends staleness to non-code-anchored lessons) and
reuses D-LM-0016's one route-to-review path.

## D-LM-0020 — Accepted-memory dedup is embedding-backed: lexical pre-filter → vector cosine, opt-in, review-routed

- **Date**: 2026-06-28
- **Status**: accepted

The review-mode dedup of a candidate against **accepted memory** was
lexical-only — an FTS recall plus a token-set overlap ≥ 0.6 (`DUPLICATE_SIMILARITY`).
That misses paraphrases that mean the same thing but share few words ("a failed
edit should rewrite the whole file" vs "replace the entire file when an edit
operation fails" — overlap ~0.33), so near-duplicate lessons both promote and the
warm store accumulates restatements.

Decision: when `review.semantic_dedup` is on **and** an `[inference]` embedding
endpoint is configured (`ProjectConfig::semantic_dedup_active`), the dedup is a
layered ladder rather than lexical-only:

- **Lexical stays the cheap first pass and the no-embeddings fallback.** The FTS
  + token-overlap check runs first; an overlap ≥ 0.6 is a duplicate exactly as
  before, with no embedding call.
- **Vector cosine is the semantic confirmation.** Only when lexical did *not*
  already flag a duplicate, the candidate's summary is embedded and compared by
  cosine to accepted-memory vectors (`vector_index`, via the existing
  `vector_search`). A nearest match at **cosine ≥ 0.86** — a fixed, conservative,
  test-pinned constant, not a learned threshold — flags `duplicate_of`.
- **A flag routes to review, never deletes.** A semantic duplicate takes the same
  path as a lexical one: it sets `duplicate_of` on the review annotation and is
  held for a human (or blocked from auto-accept in trusted/automatic mode). The
  candidate is never silently merged or removed, so the cost of a wrong cut is
  bounded.

Safety and reproducibility hold: with embeddings unavailable the behaviour is
byte-identical to the lexical contract (pinned by a no-regression test), and the
vector path is **best-effort** — a down endpoint, an empty index, or an embed
failure degrades to lexical and never errors the closeout. The threshold is
conservative because normalized embeddings put genuine paraphrases high
(~0.85–0.95) and distinct technical lessons well below (~0.3–0.6).

This refines **D-LM-0007** (which named the accepted-memory duplication path as
the review-mode `duplicate_of` annotation and left embedding dedup as an opt-in
not yet wired) and reuses the same embeddings as **D-LM-0010**'s rerank, so a
single configured local embedding model lifts both dedup and retrieval. Dedup is
scoped to the project vector store (the existing `vector_search` primitive);
broadening to global vectors is a later step.

## D-LM-0019 — Learning is on by default (machine-wide, local-only, review-gated)

- **Date**: 2026-06-27
- **Status**: accepted

`LearningConfig.enabled` now defaults to **`true`** (was `false`), so a project
accumulates reviewed memory out of the box and the machine-wide global store
(D-LM-0017) fills with cross-project lessons — language idioms, tool-use and
shell patterns, build recipes, and their anti-patterns — from ordinary use. The
prior opt-in default left the learning loop dormant for anyone who never wrote a
`.localmind.toml`, which is the common case; the value of accumulated lessons
compounds with use, so on-by-default is the right posture.

Safety is unchanged and load-bearing: the store stays **`local_only`**
(same-machine, never remote), every captured lesson is a **review candidate**
(redacted), never auto-active memory, and a project opts out with
`[learning] enabled = false`. `allowed_scopes` already defaults to
`["project", "global_user"]` (D-LM-0017), so global scope rides the same flip.

**Clean-room measurement caveat (host concern).** A capability measurement that
must read/write *no* accumulated memory has to disable learning explicitly
(`enabled = false`) or isolate the store. The host's clean-room solver path is
expected to stay opt-in to writeback (see the host CHANGELOG / `eval --learn`):
the default flip changes *interactive and agentic* runs, not a measurement that
deliberately turns learning off.

## D-LM-0018 — Portable memory bundles are signed; verify is fail-closed and local-trust; verified author ≠ verified content

- **Date**: 2026-06-27
- **Status**: accepted

LocalMind can now export accepted memory to a portable bundle and import it
elsewhere. Moving knowledge across machines —
and especially *importing from other people* — is unsafe without integrity and
attribution: a pack could be tampered with in transit or forged. But over-trust
is the opposite failure: a valid signature must never be mistaken for "this
content is correct."

Decision — four parts.

1. **Cryptography (vetted, pinned, pure-Rust).** Bundles are signed with
   **Ed25519** (`ed25519-dalek =2.1.1`, pulling the audited `curve25519-dalek
   4.1.3` that closed RUSTSEC-2024-0344) over a **SHA-256** (`sha2 =0.10.8`)
   digest of the bundle's deterministic canonical bytes; the signing-key seed is
   drawn from the OS CSPRNG (`getrandom =0.2.15`). No bespoke crypto. The crates
   are pinned, MSRV-1.82-compatible, and `cargo deny check`-clean (advisories /
   bans / licenses / sources). `#![forbid(unsafe_code)]` holds — unsafe lives only
   inside the vendored crates.

2. **Local trust, no PKI.** Trust is a local keypair plus a manual trust
   list — there is no key-distribution service, registry, or network. The author
   is a *key-bound fingerprint* (`sha256(public_key)[..16]`), so an author cannot
   be spoofed with a different key.

3. **Fail-closed verification with three outcomes.** On import the digest is
   recomputed, the signature verified, and the schema/version validated. Any
   doubt → **`Rejected`** (bad digest, bad signature, malformed key/signature,
   author/key mismatch, or unsupported schema/version). A valid signature by a
   *known* key (your own, or one you added to the trust list) → **`Trusted`**; a
   valid signature by an *unknown* key → **`Untrusted`** (allowed, but flagged for
   heavier review). A `Rejected` bundle never reaches the store.

4. **Verified author ≠ verified content.** A signature attests integrity and
   authorship only. Imported memory is *still* routed through the existing human
   review queue (D-LM-0006/0007) — never auto-promoted. The trust UX must
   say this plainly.

**Key handling.** The signing key is stored with the BYOK pattern (host ADR-0042):
a `0600` owner-only file under the per-user home, beside the machine-wide global
store (`<home>/.localmind/keys/`). Because the engine is host-neutral it cannot
depend on the host's keychain crate, so this `0600`-file tier is the engine floor;
the OS-keychain tier is a documented host enhancement. The private key never
leaves the keystore's audited write call — it is never serialized into a bundle,
logged, or `Debug`-printed (pinned by a test).

**Security review (recorded).** Crypto dependency: standard, audited, pinned,
pure-Rust; `cargo deny`/`machete` clean; the only `cargo audit` finding is the
*pre-existing* `time 0.3.37` RUSTSEC-2026-0009, already documented-ignored in
both `.cargo/audit.toml` (for `cargo audit`) and `deny.toml`'s
`[advisories] ignore` (for `cargo deny check`) — its fix (time ≥ 0.3.47) needs
edition 2024 / Rust 1.88, above MSRV 1.82, and its DoS vector is RFC-2822
parsing, which LocalMind never does (timestamps are
RFC-3339, including in imported bundles). Threat model: a
poisoned/forged/oversized/schema-invalid pack cannot reach active memory —
verification is fail-closed and content is review-gated even when `Trusted`.
Residual: redaction-on-export is best-effort (documented); a human tech-lead
sign-off on this review is mirrored in the plan's manual actions.

## D-LM-0017 — Machine-wide global memory: a separate store, a scope classifier, and project-precedence merged retrieval

- **Date**: 2026-06-27
- **Status**: accepted

The engine modelled a `GlobalUser` scope but never made it real: the memory root
was always `project_root/.localmind/memory` (even the `global/` subdir lived under
the project), `allowed_scopes` defaulted to `["project"]`, and the per-project
SQLite index meant a "global" memory written in one project was invisible to
every other. So "the more you use it the smarter it gets across projects" could
not happen.

Decision — three parts. Global scope is **on by default**: `allowed_scopes`
defaults to `["project", "global_user"]`, so cross-project knowledge accumulates
out of the box. A project that wants project-only memory narrows `allowed_scopes`
to `["project"]`. It stays `local_only` (same-machine, never remote). The three
parts:

1. **A true machine-wide store.** A `GlobalUser` memory resolves to a per-user
   home root (`~/.localmind/memory`, overridable by an absolute
   `global_memory_root`), with its own SQLite index beside it — distinct from any
   project store. The path resolver branches on scope; everything else stays
   project-rooted. The home is resolved cross-platform (Windows `USERPROFILE`,
   Unix `HOME`), so the path is tier-1.
2. **A conservative scope classifier.** `CandidateDestination::default_for_category`
   routes clearly cross-project categories (user preference, tool-use/tooling,
   debugging recipe, process, anti-pattern) to global; everything project-specific
   (conventions, architecture, code patterns, testing/deployment, security, docs,
   skills, and `Other`) stays project. The review-gate promotion honours an
   explicit `GlobalMemory` suggestion or this classifier, but **only** when the
   project opts in — otherwise it falls back to project scope (a safe default,
   never an error).
3. **Merged retrieval with project precedence.** `search` queries the project
   index, then the global index, and merges with project results leading and
   global results that are not already present (deduped by id and body) appended —
   so a project lesson always overrides a global one on conflict while a global
   lesson still surfaces when no project lesson applies. Provenance survives in
   each result's path (a global path lives under the user-home store).

Consequences: cross-project learning is real and on by default, so the engine
gets smarter across a user's projects without configuration. `local_only` still
holds; the global store is on the same machine, never remote. Reuses the existing
scope enums, path resolver, FTS index, review gate, and `delete_memory` (now
scope-aware) rather than a parallel memory system. The global store root is the
per-user home (`~/.localmind/memory`), overridable by an absolute
`global_memory_root` config or the `LOCALMIND_GLOBAL_ROOT` env — the special value
`@project` roots it under each project, which keeps tests/CI hermetic now that
global is default-on (each project's global store is its own; an installed binary
leaves the env unset and uses the home default). Known bound: cross-store
*contradiction* detection and cross-store bm25 score normalisation are not
attempted — precedence is project-leads ordering, not a unified relevance score.
A project that wants the old project-only behaviour sets
`allowed_scopes = ["project"]`.

## D-LM-0016 — One reasoned route-to-review flag for both invalidation and down-weighting

- **Date**: 2026-06-22
- **Status**: accepted

Flagging an accepted memory for review (never deleting it) is the engine's
response both when anchored code changes (change-aware invalidation) and when a
host's learning loop finds a lesson did not improve outcomes (outcome-aware
down-weighting). These are the same mechanism with different reasons, so the
engine exposes one `flag_for_review(memory_id, reason)` that sets the staleness
flag and audits the supplied reason; `mark_stale_candidate` becomes a thin
wrapper passing `"anchored code changed"`. The engine still never auto-deletes —
a human reviewer decides — and it does not itself judge outcomes; it only records
the host's reasoned request. This keeps the down-weighting signal honest in the
audit trail (the review queue shows *why* a memory needs review) without a second
flag column or a parallel review path.

## D-LM-0015 — Memory search results expose the lesson category

- **Date**: 2026-06-22
- **Status**: accepted

`MemorySearchResult` carries the matched memory's `category` (read from the
existing `memory_index.category` column, no schema change). A host injection
layer needs the category to gate or dedup what it injects — for example, to skip
injecting a memory whose category restates guidance the host's rule engine
already enforces — and forcing a second per-hit lookup would be wasteful and
racy. Exposing it at retrieval keeps the engine host-neutral (it states a fact
about the result; it does not decide injection policy) while letting the host
decide. Purely additive to the search contract.

## D-LM-0014 — Loop-outcome lessons reuse the review-gated memory path; rejected outcomes are negative signals

- **Date**: 2026-06-19
- **Status**: accepted

The host (LocalPilot) grows a human-gated developer-process self-improvement loop
(its ADR-0034 is the single source of truth for the loop and its invariant). When
a human approves or rejects a proposed patch, the outcome is written back as a
durable LocalMind lesson so the next run retrieves it and stops repeating a
mistake. This record fixes the engine-side commitment for that writeback; it is a
pointer to the host ADR, not a second loop definition.

The engine's commitment under that loop:

- **Loop-outcome lessons enter through the existing review-gated path, not a new
  store.** An approve/reject outcome becomes a candidate lesson carrying
  `{ trigger, what, why, applies_to, outcome, provenance_ref }` over the existing
  lesson/memory schema; promotion to accepted memory stays a human, review-gated
  step (D-LM-0008/0011). No new durable store, no host-local memory implementation.
- **A rejected outcome is a first-class negative signal**, not absence of a
  lesson: it records *what was proposed and why it was rejected* so retrieval can
  steer the next run away from it. This is the durable-memory realization of a
  debt-ledger → negative-memory feed.
- **Lessons carry provenance and outcome, and a bad lesson is curated, never
  silently trusted** — the supersede/curation path (D-LM-0011) guards against
  lesson-store pollution exactly as it does for any other accepted memory.

Reason: the loop's learning arc is valuable only if it is durable and trustworthy;
reusing the review-gated memory path means loop lessons inherit the same
provenance, epistemic-status (D-LM-0012), and curation guarantees as every other
accepted memory, and the engine stays host-neutral — it learns nothing about the
host's loop beyond the lesson records it already understands.

## D-LM-0013 — LocalMind skills stay advisory/read-only under the host's skill model

- **Date**: 2026-06-17
- **Status**: accepted

The host (LocalPilot) names a stack-wide skill model on two axes — **invocation**
(who reaches an artifact: user-only or discoverable) and **authority** (what reaching
it does: advisory or enforced) — with two artifact types: enforced harness rules and
advisory skills. Model discovery is pull-based (an on-demand skill search, not skill
descriptions pushed into every turn). The single source of truth for that model is the
host ADR (LocalPilot `docs/10-decisions.md`, ADR-0027); this record is the engine-side
pointer, not a copy.

The engine's commitment under that model is unchanged and reaffirmed: a LocalMind
**skill is advisory and read-only** — a reviewable prompt module distilled from
accepted memory, emitted disabled, carrying provenance, and surfaced to a host only as
content to read. The engine **never** executes, enables, disables, or auto-fires a
skill; enabling/retiring is a host-driven, human, review-gated step. Model-invocation
of an advisory skill (when the host opts in) changes only *who may reach* the content,
never the engine's no-side-effect guarantee. This is consistent with D-LM-0004
(distillation/research are review-routed) and the review-gating in D-LM-0008/0011.

Reason: the host owns invocation policy and the command surface; the engine owns
*advisory, review-gated* skill emission. Recording the boundary as a pointer keeps one
authoritative definition (the host ADR) while making the engine's standing obligation
explicit where engine contributors read decisions.

## D-LM-0012 — Memory trust is legible: epistemic status + contradiction flags at retrieval

- **Date**: 2026-06-17
- **Status**: accepted

Every accepted memory carries a deterministic **epistemic status**
(observation / hypothesis / fact / decision / procedure), classified by a total
function of its lesson category (`EpistemicStatus::from_category`) and stored on
`memory_index` (schema v6) plus the Markdown front matter. No model is involved;
the same category always yields the same status, so the agent can say *what kind*
of knowledge it is using.

Contradictions are detected **at promotion**, deterministically: a new memory
that shares a topic (`related_entities`) with an active memory but takes the
opposite recommendation polarity (one prohibits what the other endorses) creates
a `contradicts` relationship — stored both ways in `memory_relationships` and
flagging both rows `contradicted` — so retrieval surfaces the conflict instead of
asserting one side. Consistent with D-LM-0008, a contradiction is a *signal*, not
a deletion: both memories stay active and served, and a human resolves the
conflict (supersede / keep / refresh). A provenance answer (`provenance`) reports
source session, confidence, epistemic status, staleness, and the contradicted
memories for any id — the "why do you think that?" surface.

## D-LM-0011 — Change-aware staleness flags memory for review, never deletes it

- **Date**: 2026-06-17
- **Status**: accepted

When code changes, memories anchored to the changed (or dependent) symbols may
no longer hold. The engine joins the change-impact walk (reverse `Calls`/`Uses`
BFS from the changed spans) to the memory↔code anchor edges and, **above a
conservative anchor-strength threshold** (default 0.6 — admits qualified 0.9 and
plain-name 0.6 anchors, rejects weaker links), flags each affected memory as a
`stale_candidate` (schema v5, additive column on `memory_index`) and enqueues one
review item.

The decision is that this is **flag-for-review, never auto-invalidate**: a flagged
memory stays `status = 'active'` and keeps being retrieved — search marks it
`stale_candidate` so callers can down-rank or surface it, but it is never silently
dropped or auto-superseded. Resolution stays human: a reviewer refreshes
(re-promote clears the flag), supersedes (D-LM-0008), or keeps it. The threshold
is tunable and conservative so a weak/distant link does not flood the review
queue. This is the same reviewed-promotion discipline as extraction (D-LM-0004):
a machine-inferred signal routes through review, it does not change durable memory
on its own.

## D-LM-0010 — Embedding rerank is an opt-in, additive stage over the deterministic blend

- **Date**: 2026-06-17
- **Status**: accepted

Ranked search can optionally rerank the top blended hits by cosine similarity
between the query embedding and each hit's embedding. The decision is that this
stays **strictly additive on top of the deterministic 3-signal blend**, never a
replacement: the blend (`search_workspace`) remains the reproducible, offline
floor, and the rerank stage (`rerank_hits` / `search_workspace_reranked`) only
reorders a bounded top-`window` of the already-ranked list.

It is gated like `review.semantic_dedup` (D-LM-0007): a `[retrieval].rerank`
flag **and** a configured `[inference]` embedding endpoint must both be present
(`ProjectConfig::rerank_active`). With either missing the stage is inert and the
ordering is byte-identical to the no-rerank path — a flag-off determinism test
pins that. The embedder is injected through a `RerankEmbedder` trait, so the
engine takes no new hard dependency on a network client and the path is testable
with a deterministic stub. This keeps retrieval reproducible and local-first by
default while letting a configured local embedding model lift relevance when the
user opts in.

## D-LM-0009 — The repo primer is a deterministic, review-gated, supersedable Project memory

- **Date**: 2026-06-17
- **Status**: accepted

The engine can distil a one-shot **repository primer** — the orientation an
agent needs to start work on an unfamiliar repo without reading files. It is
derived deterministically from the architecture overview (`compute_overview`):
a templated body over the language/package/entry-point/hotspot breakdown, with
**no model in the path**, so it is byte-stable for a fixed overview and ships
independent of any inference configuration.

The primer is an *inference about the repo*, and is honest about it:

- category `ArchitectureRule`, `Confidence < 1.0` — never asserted as parsed
  fact;
- evidence is an `EvidenceKind::CodeParse` ref pinned to `repo@commit` (`uri`)
  with a `content_hash` taken over the overview's shape (not the commit string),
  so the hash changes only when the source-derived structure drifts;
- it is produced as a `CandidateLesson` and routed through the **review queue**
  like any other memory (`remember`/D-LM-0004 discipline) — distillation never
  writes accepted memory directly.

Re-distillation reuses supersession (D-LM-0008): a drifted repo yields a primer
with a distinct content-hash id, which a reviewer accepts as
`ReviewAction::Supersede(prior)`; promotion retires the prior primer and records
`supersedes`. Staleness reuses the host's session-open refresh trigger — a primer
whose stored `content_hash` no longer matches the current overview is stale and
offered for re-distillation. One graph, one store: the primer adds no new
persistent store, only a `Project` memory.

## D-LM-0008 — Supersede is a reviewer-targeted decision that retires the prior memory

- **Date**: 2026-06-17
- **Status**: accepted

A review decision can now retire prior accepted guidance.
`ReviewAction::Supersede(target)` carries the memory id the reviewer — or a
trusted/automatic mode with a clear conflict target above the trusted threshold —
chooses to replace. The target is persisted on the review item (schema v4,
`supersede_target`) and applied at promotion: the new memory records
`supersedes = [target]`, the target's index status flips to `Superseded` in the
same transaction, and a `MemorySuperseded` audit row links both memories and the
reviewer. Retrieval already filters to `status = 'active'`, so the retired memory
stops being served while its Markdown body and index row are kept — supersession
is reversible and provenance survives (mirroring the code-graph supersede).

Superseded vs Stale, supersede vs contradict:

- **Superseded** is used only when there is a clear replacement — a new memory
  takes the old one's place. That is the wired path (`supersedes` + status
  `Superseded`).
- **Stale** stays in the model for a memory that is no longer valid but has no
  replacement (a contradiction with no clear successor). It is *not* auto-applied
  here: a contradiction without a clear target stays human-gated (manual/assisted
  modes, or trusted/automatic when no related memory clears the topic-overlap
  threshold), so a human decides whether to retire it and what replaces it.
- `contradicts` remains a descriptive annotation the extractor sets on a
  candidate; promotion does not auto-write `MemoryEntry.contradicts`. Only a
  chosen replacement (`supersedes`) justifies removing guidance from retrieval.

Auto-supersede is gated on the trusted threshold in **both** trusted and
automatic modes — a higher bar than a plain auto-accept — because retiring a
human's prior memory is higher-risk than adding a new one.

## D-LM-0007 — Review candidates are deduplicated at enqueue with a layered ladder

- **Date**: 2026-06-17
- **Status**: accepted

The review queue grew unbounded with restatements of the same lesson. Schema
v3 adds `canonical_hash` and `seen_count` to `review_items`, and
`enqueue_candidates` runs a deterministic dedup ladder against existing
*pending* candidates: an exact normalized-canonical-hash match (lowercased,
whitespace-collapsed, trailing punctuation stripped) or a lexical
near-duplicate (token-set overlap ≥ 0.7) is **merged** into the survivor —
bumping `seen_count` rather than inserting a new row — while distinct lessons
are kept.

Embedding-based dedup is opt-in (`review.semantic_dedup`) and only active when
an inference embedding endpoint is configured; otherwise the deterministic
lexical contract is the whole story, so the queue stays clean and testable with
no network access. Dedup is scoped to pending candidates; duplication against
*accepted* memory remains the review-mode annotation path (`duplicate_of` →
`IgnoreSimilar`). A one-time `purge_pending` clears an un-reviewed backlog,
leaving decided items and accepted-memory tables untouched.

## D-LM-0006 — Candidates pass a prose-admission gate; batch insights are strict-JSON

- **Date**: 2026-06-15
- **Status**: accepted

Refines D-LM-0005. Every deterministic-extractor candidate must pass a single
prose-admission gate before it can enter the review queue: it must read like a
human-written lesson, not a bare file path, a code/markup line, or a
punctuation/sub-token fragment. Author-declared markers (`Lesson:`) take a
lighter gate than the weaker heuristics (skill/workflow proposals require an
explicit intent phrase and are capped; failure→resolution requires a genuine
failure *report* on both sides). This is what stops dumped file content from
flooding the review queue.

Batch distillation and research return a strict-JSON envelope, not free text. A
non-JSON or wrong-shape reply is rejected outright and nothing is stored;
individually malformed insights are dropped. Distilled insights meet the same
admission bar as extracted lessons.

Both keep extraction/distillation review-routed and noise-resistant; quality is
measured by the golden-session evaluation rather than assumed.

## D-LM-0005 — Summaries and extraction candidates are evidence-grounded

- **Date**: 2026-06-14
- **Status**: accepted

LocalMind session summaries use shared digest sections for progress,
decisions, next steps, relevant command/failure outcomes, risks, and stale or
superseded facts. Candidate lessons must carry evidence before they can enter
the review queue. Candidate quality is represented as confidence, validation
status, and review annotation signals such as conflict notes.

Model-backed extraction remains optional and strict-schema. If inference is not
configured or the model output is malformed, LocalMind falls back to the
deterministic extractor. Extracted candidates are review items; they do not
write accepted memory directly.

## D-LM-0001 — Code-structure graph is built natively on tree-sitter

- **Date**: 2026-06-11
- **Status**: accepted

The code-structure side of the graph knowledge layer (vision §5) is produced
by a native ingester crate in this workspace using tree-sitter and the
official language grammars (Rust first), persisting into the existing SQLite
store and queried through the existing search and MCP surfaces.

LocalMind does not consume code graphs from external tools, over MCP or
otherwise: extraction must stay offline, deterministic, and attributable, and
an external tool's output shape would couple the store to a foreign schema.
The tree-sitter C-grammar build was verified on Windows, Linux, and macOS
under the workspace's minimum supported Rust version before this decision was
accepted.

## D-LM-0002 — Inference uses a local OpenAI-compatible endpoint

- **Date**: 2026-06-12
- **Status**: accepted

LocalMind's model-backed features use an optional `[inference]` section in
`.localmind.toml`. The endpoint shape is OpenAI-compatible chat completions
and embeddings, but the endpoint is user-configured and local-first. LocalMind
does not depend on LocalBox, LocalPilot, or a remote service.

When `[inference]` is absent, the deterministic extractor, review queue,
search, skills, and batch jobs remain usable without network access. Inference
audit rows store feature, endpoint kind, model id, and token counts when the
server returns them; they never store raw content.

## D-LM-0003 — Vector storage is a rebuildable SQLite BLOB table

- **Date**: 2026-06-12
- **Status**: accepted

Semantic retrieval stores f32 vectors as little-endian BLOBs in
`vector_index` inside `.localmind/localmind.sqlite`. Similarity is exact
cosine in Rust. The vector index is never the source of truth: accepted
Markdown memory and graph rows can rebuild it, and delete-healing removes
memory vector rows with the rest of a memory delete.

This rejects sqlite extension dependencies and sidecar vector files for now:
the expected corpus size is small, workspace policy forbids unsafe extension
registration, and keeping one schema-versioned artifact makes repair easier.

## D-LM-0004 — Distillation and research are review-routed batch jobs

- **Date**: 2026-06-12
- **Status**: accepted

Distillation and research are explicit batch operations over accepted memory
and graph context. They are inert without configured chat inference. When run,
they produce review candidates and then apply the configured review mode; they
do not write accepted memory directly outside the review-mode rules.
