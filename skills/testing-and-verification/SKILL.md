---
name: testing-and-verification
description: Choose and maintain tests that protect consequential behavior with proportionate verification. Use when assessing coverage, adding or repairing tests, selecting evidence for a change, or applying a test-first workflow.
---

# Testing and Verification

Choose checks that establish the required behavior at a reasonable maintenance
cost. Test count and coverage percentages are diagnostics, not completion goals.
Follow explicit user and project test requirements, including a required
test-first method. Explain a material trade-off rather than silently omitting it.

## Decide whether a test is needed

Read the affected contract, implementation, and existing coverage first. Identify
what can go wrong, how it can occur, and why the consequence matters. Judge the
consequence against how the software is used, as the repository or the request
shows: who uses it, at what scale, for how long, and what a failure costs.
Where nothing shows it, state the use you assumed.

Before adding a test, name the consequential failure existing checks would miss.
If you cannot name it, do not add the test. Prefer running, extending, or
correcting an existing case over overlapping coverage.

Add protection for a likely regression, important business rule, public
contract, security boundary, data invariant, or realistic concurrency failure.
Configuration-driven behavior may warrant a test when its consequences matter.

For low-risk prose, static content, or mechanical changes, inspection, a build,
or a focused manual check may be sufficient. Record the evidence needed to
support the result; do not create test infrastructure to demonstrate effort.

## Discover how checks run

Inspect project commands, checked-in wrappers, neighboring tests, and CI
configuration. Identify the cheapest relevant checks and required gates.
Do not assume a package manager, runner, or full-suite command.

Confirm that the runner discovers the intended cases and that assertions execute.
For a claim about each item of a collection, such as a replay or a cohort,
confirm that at least one relevant item reached the assertion; an empty
collection is the right input only where emptiness is the behavior tested.
A substitute for the project's own command, such as a compiler run at the root
of a project that builds from references, shows only what it reached: confirm
it reaches the intended files or stages, or use the project's command. When you
change how a costly check starts, such as its environment, mounts, or server,
first exercise the stage you changed, in the environment the check will use,
through readiness or its first intended case, against its startup limits;
stages the change does not touch need not run again. Before starting a costly
check, confirm its required inputs are available and usable where it will run,
such as an environment variable another checkout's ignored files supply, a
service, or data, keeping any absence the check is meant to exercise. Supply a
missing one within scope, or report the check as unrun.

Before setup or a check can overwrite state, consume a single-use approval or
produce costly acceptance evidence, verify the effective target and runtime
mode against the governing requirement. Check any child that resolves its own
configuration. If switching fails or the target or mode is uncertain or wrong,
stop before the dependent operation. Where practical, make the launcher refuse
to proceed so a failed switch cannot leave it using the previous target.

Zero tests, unexpected skips, missing services, and incomplete runs do not
establish success. Read a case's status from a structured result, such as a
JUnit or JSON report, with a parser for its format, finding the exact case; if
it cannot be parsed, leave that status unverified. When output passes through a pipe or filter, such as `tail`
or a pager, record the check's own exit status. In Bash and other POSIX shells a
pipeline reports its last command's status by default, and an option that fails
the pipeline on any stage does not say which stage failed; other shells report
a native command's status in their own way. Capture a run's whole output, not
only a filtered tail, and keep a failing run's before summarizing or rerunning
it: a later pass does not recover what failed.

## Select the right level

Use the lowest-cost layer that reliably observes the contract.

- Test pure behavior directly when external wiring is irrelevant.
- Use integration or runtime checks when the risk concerns persistence,
  serialization, permissions, browser behavior, or service compatibility.
- Cover materially different risks at different layers. Do not repeat the same
  permutations across layers without distinct protection.
- Use representative cases instead of large parameter combinations that exercise
  the same behavior.

Run a check where the behavior runs in production. When a check fails only on a
platform or configuration the behavior never runs on there, question the check
before repairing its harness again. Prefer an environment created for each run
and discarded afterwards over proving a long-lived one unchanged. When building
or repairing an instrument costs more than the change it checks, revisit the
evidence method first.

A component that tests construct by hand skips how it is loaded and how its
dependencies are found, however complete their coverage. Where loading,
registration, or wiring could fail, start it at least once through the entry
point it ships with, such as the real launcher, loader, or installed package,
and continue to the first operation a consumer calls: a check that stops once
startup succeeds has not reached that operation.

After a change, determine which earlier conclusions it could affect and rerun
those. A change to what observes or judges results, such as an observer, oracle,
classifier, or fixture, can affect them even when the product is unchanged: a fix
to a shared false-pass condition affects every result it judged, while a change
to a branch only one case uses affects that case. Say why each reused result
still stands. By default, run an expensive matrix, such as every supported
platform and version, once on the final change and develop against one
representative configuration. Check a configuration earlier where it differs
materially, the change is compatibility-sensitive, the project sets a cadence,
or an earlier result could change the design or catch a costly regression.

When a change alters a shape that other code reads, such as markup, identifiers,
emitted configuration, or a payload, find every consumer of it across the
repository, test tools and harnesses included, not only the files next to the
change. Before an expensive assembled run, match each acceptance observation,
those originally required as well as any added, to the assertion or manual
observation that will show it, and run the affected parts focused first. At an
integration boundary, feed the check what the producer actually emits: a fixture
that supplies or rewrites those values can pass while the real pair fails, so
state any transformation it makes.

When a check needs human participation, give the smallest necessary action,
what it reads or changes, the expected observation and what to report on
success or failure. Where practical, test the instructions as delivered,
including any copy or paste step. Say whether a retry is safe or
which effects to check first. Respect any limit on attempts.

A disposable copy does not by itself isolate processes or external resources;
check what the execution environment isolates. When a check can change shared
resources, isolate them or keep its effects within existing authorization.
Distinguish the project's normal setup, such as installing declared
dependencies, from repairs: if a pass requires changing the candidate or a
relevant condition outside that setup, report the changed state and what
remains unverified for the original.

Test observable outcomes and stable contracts. Exact text, call counts, database
state, or snapshots can be appropriate when that is the contract at risk.
Avoid freezing private structure merely because it is convenient to assert.

For a consequential outcome, identify a plausible wrong result that would
look successful. Check the relationship that distinguishes it, such as whether
a comparison shows the exact offers selected earlier, in order if required.
For a correction, identify the guarantee the change could displace and check
the nearest case that must still behave differently, such as a missing record
versus a failed read. Reuse existing evidence where it distinguishes them.

## Apply test-first work where useful

When a new or extended test is justified and the defect can be reproduced:

1. Express the relevant behavior and expected result.
2. Run the case against the unfixed behavior where practical.
3. Confirm that it fails for the predicted reason, not a broken fixture or import.
4. Implement the coherent fix and run the focused check.
5. Run other affected checks and required gates.

A test that passes immediately may cover existing behavior. Investigate whether
it adds needed protection; do not modify it merely to force a failure.

For tests added after implementation, establish sensitivity against a known-bad
version or one bounded mutation in a scratch copy when practical and worthwhile.
Never discard user work to manufacture a failing run. If sensitivity remains
unproven, say so when that limits the conclusion.

When a comparison turns on which version ran, such as a known-bad version, a
baseline, or a released counterpart, confirm what executed: the path a module
loaded from, child processes included, or a counterpart's files against their
tag. A checkout, directory, or version label names what was meant, while an
installed or linked package, a path setting, or a copied file can run other
code. Keep that identity with the result.

When a test claims a particular guard or behavior, keep the inputs it does not
test valid, and confirm which condition decided the result: a refusal from
another check, or the test's own conditional, can pass a case the guard never
reached. A case meant to show a behavior must fail for a run that never
performs it, such as one that refuses, returns empty data, or serializes what
should run at once. A pass shows present behavior; sensitivity to a regression
is a separate showing.

Use the test-first sequence as a method, not as a reason to delete valid work,
block diagnosis, or require a new test for every edit.

## Keep tests useful

Derive expectations independently from the production logic. Use a hand-checked
example, a specification, or an independent oracle rather than invoking the same
helper on both sides of the assertion.

Keep related assertions together when they establish one outcome, including
absence of side effects on failure. Split cases when that improves diagnosis of
distinct risks, not because the name contains a conjunction.

Prefer real components when they are affordable and deterministic. Use fakes,
stubs, or mocks at meaningful boundaries when they isolate the risk honestly.
Internal substitution can be justified for expensive or uncontrollable behavior;
it does not by itself establish an architectural defect.

Assert interactions when the interaction is the observable contract, such as
one external submission with the required payload. Do not present mocked
transport evidence as proof of a live integration.

Keep fixtures and helpers no more elaborate than the behavior requires. Prefer
readable setup; consolidate directly affected redundancy when protection remains
clear. Do not expand into unrelated suite cleanup.

For async behavior, flakes, negative cases, snapshots, and test discovery, read
[references/test-quality.md](references/test-quality.md).

## Evaluate failures and coverage

Determine whether a failure comes from the change, an existing defect, the test,
or the environment. Update expectations only for an intentional contract change
or a demonstrated defect in the check, preserving valid protection.

Do not hide failures, loosen valid assertions, or disable checks to reach green.
Use mutation or coverage results to investigate meaningful gaps rather than
requiring protection for every branch or constant.

When a result rests on a figure or class built from another tool's output, by
joining, classifying, or totalling it, check it against that tool before you
rely on it: the join matches the cardinality it intends and keeps each source's
identity, totals reconcile over the population you state, and real examples try
to falsify each materially different class. Name the cases left ambiguous or
unmatched. A configured limit, such as a call ceiling, is not the usage it
allowed.

If a conclusion depends on a breakdown, independently group the source records
and compare each consequential category with the figures in the final report.
Moving a row between categories leaves the grand total unchanged. If you lack
the source, identify the breakdown as unverified and limit the claim.

Run focused checks first. Expand for demonstrated risk or project requirements.
When deciding which checks a change affects, count untracked and uncommitted
files as changed, not only committed ones.
Repeat after edits that could invalidate evidence, not simply for reassurance.

## Verification

- [ ] Each added test protects a named consequential risk absent from existing coverage.
- [ ] The selected layer and environment exercise the behavior being claimed, where it runs; where loading or wiring could fail, a check reaches a consumer's first operation through the shipped entry point.
- [ ] The reported result identifies the candidate and relevant environment, and where a comparison turns on version, the code that executed; it distinguishes setup from repairs and accounts for shared resources the check could change.
- [ ] Expectations are independent, claimed guards decided the result, and checks distinguish plausible wrong outcomes and protect affected guarantees.
- [ ] Before risking an overwrite, spending a single-use approval or running costly acceptance checks, the effective target and mode were verified, including independently configured children.
- [ ] A costly check ran only after its required inputs were confirmed usable where it ran, or it is reported unrun.
- [ ] Cases execute, handle async work, and clean up owned resources.
- [ ] Relevant final-state checks and required gates ran, or gaps are explicit.
- [ ] Derived figures and classes were checked against the source, including join cardinality, totals, real examples challenging each class and unmatched cases. Decisive breakdowns match an independent grouping or are identified as unverified.
- [ ] Reruns followed the conclusions a change could affect, including through what observes or judges, and reuse was justified.
- [ ] For a changed shape, consumers were traced across the repository; before an expensive assembled run, original and added acceptance observations were mapped to planned assertions or manual observations, and completed proof and remaining gaps are explicit.
- [ ] The report distinguishes passing, failing, skipped, and unexecuted checks.
