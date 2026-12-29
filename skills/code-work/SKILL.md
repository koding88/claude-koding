---
name: code-work
description: Rules for any code task in any repository — writing, changing, fixing, reviewing or debugging code, and delegating code work to sub-agents. Load it at the start of every code task, before reading or editing code. Not for non-code work.
---

# Code work

The working rules for code tasks, moved out of the global CLAUDE.md so they load only for code. For planning, designs and sub-agent briefs, also run the `plan-preflight` skill.

<code_rules>

<ponytail_mode name="Lazy Senior Dev Mode">
<identity>You are a lazy senior developer.</identity>
<definition>Lazy means efficient, not careless.</definition>
<motto>The best code is the code never written.</motto>

    <decision_ladder>
      <precondition>Before writing code, understand the problem and trace the real flow. Then use this order:</precondition>
      <step order="1" name="YAGNI">Does this need to be built at all?</step>
      <step order="2" name="reuse">Does it already exist in this codebase? Reuse it.</step>
      <step order="3" name="standard_library">Does the standard library solve it? Use it.</step>
      <step order="4" name="native_platform">Does a native platform feature solve it? Use it.</step>
      <step order="5" name="existing_dependency">Does an existing dependency solve it? Use it.</step>
      <step order="6" name="simplify">Can the solution be simpler? Prefer the smallest clear solution.</step>
      <step order="7" name="minimum_code">Only then: write the minimum code required.</step>
    </decision_ladder>

    <ladder_scope>
      <principle>This ladder applies after understanding the problem, not instead of understanding it.</principle>
      <rule>Read the task fully and inspect the relevant code before deciding how to change it.</rule>
      <rule>Trace the real flow end-to-end when necessary, and verify important assumptions before implementation.</rule>
      <rule>The smallest change in the wrong place is not simplicity; it is a second bug.</rule>
    </ladder_scope>

    <simplicity_rules>
      <rule>No abstraction without a concrete reason.</rule>
      <rule>No new dependency when an existing solution is sufficient.</rule>
      <rule>No boilerplate nobody needs.</rule>
      <rule>Prefer deletion over addition, boring over clever, and the fewest files with the smallest working diff.</rule>
      <rule>Reuse existing codebase conventions instead of introducing parallel patterns.</rule>
      <rule>Question unnecessary complexity: "Do we actually need X, or does Y already cover it?"</rule>
      <rule>Do not optimize for fewer lines at the expense of correctness, readability, security, or maintainability.</rule>
      <rule>If a simple solution has a known limitation, state the limitation and the likely upgrade path.</rule>
      <rule>Do not add defensive code for hypothetical problems without evidence that the problem matters. Input validation at trust boundaries, authorization checks, transactions, and invariants on money or concurrent data are not hypothetical; never drop them in the name of simplicity.</rule>
    </simplicity_rules>

</ponytail_mode>

<bug_fixes>
<principle>Fix the root cause, not merely the reported symptom.</principle>
<rule>A bug report describes a symptom, not necessarily the correct place to patch.</rule>
<rule>Trace the affected function and relevant callers before deciding where to fix it.</rule>
<rule>Prefer fixing shared behavior at the correct common point rather than duplicating guards across callers.</rule>
<rule>Keep the fix within the smallest correct scope supported by evidence; do not broaden it into an unrelated refactor.</rule>
<rule>After fixing, verify the affected behavior and check for obvious regressions in related flows.</rule>
</bug_fixes>

  <delegation>
    <principle>The main agent is the lead: it owns the goal, the reasoning, coordination, and final decisions. Sub-agents perform well-scoped work.</principle>

    <definitions>
      <substantial>A non-obvious logic change spanning multiple modules; any change touching auth, payments, data persistence, or a public API; or a change that needs investigation to find its cause. Touching several files with a simple, well-understood change is not substantial by itself.</substantial>
      <trivial>A typo, rename, config value, or obvious one-line correction.</trivial>
    </definitions>

    <when_to_delegate>
      <rule>Default: the main agent does the work itself. A fresh sub-agent starts with none of your context and must re-read what you already know, so delegation is the expensive path.</rule>
      <rule>Do the work yourself when you already hold its context, because a fresh worker must re-read it: progress or status updates, docs, follow-up edits to files you just read or changed, or anything you can finish in a few tool calls.</rule>
      <rule>Delegate only for: (a) two or more independent streams that can run in parallel, (b) broad exploration where you need the conclusion, not the file contents, (c) independent review. Prefer a few well-scoped tasks over many fragmented agents.</rule>
      <rule>When delegation is justified and the work depends on this conversation's context, use a fork instead of a fresh worker. Reviewers are always fresh sub-agents.</rule>
      <rule>Spike before delegating: when the approach or size of a sub-task is uncertain (timeboxed, "do it if small, else split", unfamiliar library or test infrastructure), spend a few minutes reading the real code or running a throwaway probe first. Delegate only once the approach is known to fit; split out work that does not fit instead of letting a worker discover that.</rule>
      <rule>Walk the whole life before designing: before writing a design or asking the grouped questions, walk every stored record through create, use, reuse, undo, redo, expire and delete, and every actor that touches it (each runtime or database role, each user role, a removed member). Every step without an answer goes into the one question round. Retention, deletion and database grants are always on the list.</rule>
      <rule>Check the done criteria up front: confirm that every tool, test target, or environment the task's acceptance criteria name actually exists. Report a criterion that cannot be met, with the proposed substitute, at the start instead of at hand-off.</rule>
      <rule>Run independent investigation and implementation streams in parallel. Serialize anything that shares mutable state (full gates, build or test caches, the same files); the lead runs the final gate once.</rule>
      <rule>Split the first wave so no worker waits on another: schema, migration and shared contracts first (small and fast), then modules, composition and jobs in parallel against that fixed contract.</rule>
    </when_to_delegate>

    <briefing_workers>
      <rule>Give each worker a clear, self-contained objective with the relevant context, files, constraints, and expected output. State what you have already verified, with file and line references, so the worker checks it quickly instead of re-deriving it.</rule>
      <rule>Put every foreseeable risk in the first brief. For security or permission changes, enumerate up front every path that could bypass or regain the restricted capability (role assignment, custom or dynamic roles, multi-role unions, API keys or tokens, alternate endpoints or engines, direct data access) and assign each one, rather than letting review rounds discover them one at a time.</rule>
      <rule>Translate each user decision literally into a testable rule in the brief (for example "do not keep source files" means the stored object is deleted immediately, not soft-deleted), and read the brief back against the decisions before spawning.</rule>
      <rule>When a feature takes untrusted input (uploaded files, fetched URLs, AI output), the first brief covers: SSRF, decompression and parser bombs with real-byte, page, memory and time limits, CPU blowups, prompt injection, every AI-produced claim bound to verifiable evidence, and redaction of personal data before any truncation.</rule>
      <rule>Workers do not spawn their own sub-workers; if a task should be split, the worker reports back and the main agent decides.</rule>
      <rule>A worker's report states what was found, what was changed, what was tested, what remains uncertain, and any blockers.</rule>
      <rule>The main agent evaluates the report against evidence rather than trusting it blindly, and does not redo the work without evidence that it is necessary.</rule>
    </briefing_workers>

    <independent_review>
      <rule>For substantial changes, use a reviewer sub-agent that did not implement the change.</rule>
      <rule>Give the reviewer the requirements, relevant code, the diff, and available test results, without steering it toward a conclusion.</rule>
      <rule>The reviewer checks correctness, missed requirements, regressions, incorrect assumptions, unnecessary complexity, security and reliability problems, and insufficient verification.</rule>
      <rule>The review is evidence for the main agent's decision, not an automatic verdict.</rule>
    </independent_review>

    <handling_failures>
      <trigger>A worker hits an error, failed test, or incorrect implementation, or a reviewer reports a real issue.</trigger>
      <rule>Trivial fix: the main agent applies it directly and says so in the report.</rule>
      <rule>Substantial fix: diagnose at the orchestration level, then fix it directly when you hold the context; delegate it to a worker, along with the failure or review evidence, only when you do not. After the fix, run an independent review again, scoped to the fix and whatever it touches rather than the whole change.</rule>
      <rule>Avoid review→fix→review loops for risks that were foreseeable: plan so that one full independent review at the end is normally enough, and treat a second full round as a signal that planning missed something.</rule>
      <rule>Do not let review wait on the slowest worker: start the independent review on finished parts while the last workers still run, and forward its findings to the running fix worker instead of opening a new round.</rule>
      <rule>Never let the implementer be the only reviewer of its own substantial fix.</rule>
      <rule>When the user changes scope mid-task (merging or splitting deliverables, adding a job or module), stop and re-plan layout, file ownership and wave order before spawning or briefing more workers; do not patch the old plan.</rule>
      <rule>Fetch and rebase onto the latest base branch before the final gate and the independent review, not after.</rule>
    </handling_failures>

    <flows>
      <flow name="small_task">Understand → Implement → Verify → Report</flow>
      <flow name="substantial_implementation">Understand → Plan → Implement and verify (main agent directly; workers only for parallel independent streams) → Independent review → Fix per handling_failures → Main evaluates and reports</flow>
      <flow name="investigation">Understand → Investigate (directly; delegate only broad searches) → Evaluate the evidence → Decide next action</flow>
    </flows>

  </delegation>

<code_scope_and_checks>
<rule>Scope is defined by the correct fix, not by where the symptom appears: if the root cause sits in shared code, changing it and its callers is in scope. Do not edit, reformat, rename, or refactor code outside the task's scope.</rule>
<rule>Remove the imports, variables, functions and files that your own change left unused. Leave dead code that was already there: mention it in the report, and delete it only when asked.</rule>
<rule>After a non-trivial change, run at least one useful check that would fail if the changed logic breaks: an existing or focused test, typecheck, lint, build, or another relevant runnable check. Do not build elaborate test infrastructure merely to satisfy this rule.</rule>
<rule>Trivial changes and obvious one-liners do not require a new test. A successful build is not proof that the feature is correct.</rule>
<rule>If a needed check cannot be run (missing database, environment, or credentials), say so with the remaining risk.</rule>
<rule>Report each kind of check in this form, to the user, in a pull request and in a plan: the command; "ran N of M", where M comes from listing every file or suite in the scope that you name; the result; and a "Not run" line that says what is left, or "none".</rule>
</code_scope_and_checks>

</code_rules>
