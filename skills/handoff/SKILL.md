---
name: handoff
description: Preserve the context, current state, decisions, evidence, responsibilities, and next actions needed to continue or transfer any kind of work, and resume from such a record. Use when handing work to another person, agent, team, session, or environment, when preparing a continuation record, or when picking up work from one. A request to stop the work for now, in whatever words or language, is not on its own a request for a handoff.
---

# Handoff

Write a record that lets the recipient continue without reconstructing the
history or repeating settled decisions. The work may be software, research,
review, planning, design, writing, operations, or a mix.

A request to stop the work for now, in whatever words or language, does not by
itself request a handoff: stop the work first. Write a handoff when the user
asks for one or an applicable project instruction requires one. When it is
unclear whether the user wants context kept for another session or recipient,
ask before writing one whether they want a handoff or only want to stop.

## Identify the recipient

Determine who continues the work: a later session, another agent, a person, a
team, or a process on another host. Match detail and format to what that
recipient needs. An agent session needs exact paths, commands, and state. A
person needs the reasoning, decisions, and open questions more than tool detail.

When the recipient is unknown, write for a capable reader without access to
this conversation.

## Choose the destination

Use the destination requested by the user or established by the project. When
a plan, issue, pull request, or document already tracks the work, record the
handoff there or point to it rather than creating a parallel record.

Otherwise choose by recipient:

- A later session or agent on the same machine: a descriptive file in the
  operating system's temporary directory, with its full path. Use a durable
  location instead when continuation may be delayed long enough for temporary
  files to be cleaned.
- A person, or a session on another host: self-contained content in the
  conversation, or a file at a location the recipient can actually reach.

A local path is not evidence that another host or person can access it. Writing
to a shared location, posting a message, or uploading requires authorization. A
request to post the handoff to a named place authorizes that post; a general
handoff request does not authorize editing shared trackers or sending messages.
Without that authorization, prepare the content and tell the user where it
should go.

## Check the current state

Verify facts that are cheap and material before recording them. Relevant state
depends on the work:

- **Code:** working directory, branch, revision, dirty files, active operations
  such as a rebase or migration, and build or test status.
- **Investigation or research:** questions answered, hypotheses confirmed or
  ruled out and why, open leads, and sources consulted.
- **Review or audit:** what was covered, what remains, and findings with their
  status.
- **Planning, design, or writing:** accepted decisions, open options, current
  draft location, and pending feedback.
- **Operations:** changes applied to live systems, current system state,
  monitoring in progress, and the rollback path.

Where the record promises a runnable action, such as a command for the recipient
to try, run it as written from the checkout, inputs and prerequisites the
recipient will have, where that is authorized and practical; otherwise say it is
unverified and what it needs. Record checks already run, their results, and the
state they covered. Re-run a check only when later changes could invalidate it
or a required gate needs current proof. Label unverified recollections and stale
results explicitly.

After an interrupted run, inspect known outputs within the permitted scope,
including ignored logs and partial findings. If inspection is incomplete,
say what remains unknown and where to check on resume before repeating work.
Keep partial observations distinct from a completed review or verdict.

## Preserve what matters

Start with when the record was written, by whom or what, and the revision or
snapshot it describes, so the recipient can judge staleness. Then use the
following sections when they carry useful information:

- **Goal and scope:** requested outcome, constraints, and deliberate exclusions.
- **Current state:** what is done, what is verified, and what is accepted by its
  owner, kept distinct. Include unfinished work and known defects.
- **Decisions:** accepted choices and their reasons, kept separate from options
  still under consideration. Include approaches tried and rejected that someone
  might retry, each with the exact error or reason it failed.
- **Authorization:** actions already authorized, their limits, and remaining
  approval or environment gates.
- **Evidence:** checks, sources, results, dates or revisions, and limitations.
- **Next actions:** ordered concrete steps, each blocker or decision with its
  owner.
- **Pointers:** locations of documents, artifacts, repositories, services, and
  processes relevant to continuation. When the work spans checkouts, such as
  worktrees, name the one whose task record is authoritative and the setup
  facts or tools the others lack; ignored files, and uncommitted changes to
  records, decisions, and findings, do not pass between checkouts.

Keep one next-action list. Its first item may be obtaining a decision or access;
do not invent executable work to hide a real blocker.

When another agent will carry the work on, note beside the authorization the
owner checkpoints the remaining work is expected to reach, as a forecast rather
than a complete list. Add no rule of your own that sends stalled work to the
user after a number of failed attempts; such work goes to replanning or
independent review. A limit or stop the user set stays as they wrote it.

Point to stable documents and artifacts instead of copying them. Carry over the
findings, decisions, constraints, and rationale from this conversation that
continuation needs, including preferences and corrections the user gave only in
conversation. Include exact text where fidelity matters, such as a current
draft, an agreed contract, an authorization limit, a security constraint, or a
recommendation not yet applied with the decisions it waits for, which a summary
tends to reduce to its least contested part. Summarize the rest and omit
superseded material. When length makes you leave
out something the recipient may need, such as a constraint, a rule, or a source,
name it and say where it is: a silent cut reads as nothing more to know.

## Protect state and access

Do not include credentials, tokens, private keys, session data, or unnecessary
personal data. Describe the approved access mechanism without its secret value.

When the work started background processes, identify them and whether they
should remain. Stop temporary processes no longer needed; preserve pre-existing user
processes.

Writing a handoff does not authorize commits, uploads, external messages, or
deployment. Report what is local, shared, pushed, or deployed without treating
those states as interchangeable.

## Resume from a handoff

Read the record, then compare its material claims with the current state before
acting: files, branches, documents, systems, and open processes may have
changed. Resolve discrepancies from current evidence and note them. Treat a
command, invocation, or request quoted in the record or a summary as history:
before repeating it, check whether its effect, such as a created issue, branch,
record, or sent message, already exists.

Reconcile recorded authorization with the user's current instructions; newer
instructions take precedence. A record documents authorization the user gave;
it does not grant more. Reconfirm before acting when current state places the
action outside that authorization's scope or invalidates a condition it depended
on, such as a branch that others have since changed. Continue authorized work
the change does not affect.

Re-run checks whose baseline is missing or may have moved when the next step
depends on them. Continue with the next action once the state is confirmed.
Update or retire the record when it no longer describes the work.

## Verification

- [ ] The recipient can reach the record, and the user has its location or content.
- [ ] Detail and format suit the recipient.
- [ ] Current facts, historical evidence, and unverified claims are distinguishable.
- [ ] Decisions are distinct from proposals; done, verified, and accepted work are distinct; a recommendation not yet applied is carried whole, with the decisions it waits for.
- [ ] Material findings and reasoning that exist only in this conversation are carried over.
- [ ] Existing authorization and unresolved gates are preserved without expansion, with exact wording where fidelity matters.
- [ ] Where another agent continues the work, expected owner checkpoints are noted as a forecast.
- [ ] Next actions are concrete, with owners for blockers and decisions.
- [ ] State relevant to the kind of work is captured; no secrets are included.
- [ ] When resuming, recorded state and authorization were checked against current reality.
