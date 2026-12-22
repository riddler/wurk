Gate discipline (learned the expensive way, campaigns 004 and 007):

- **Targeted tests while you work; the full suite only inside a gate.**
  Between edits, when checking that a test can fail, and when a flake is
  suspected, run only the tests that cover what you are changing or
  checking. Never run the full suite on its own, before a gate that will
  run it anyway or after one that just did. If the repo's `gate.loop`
  runs the full suite, run targeted tests between edits instead of it.
  This limits runs OUTSIDE a gate and nothing else: every gate run a step
  or the repo requires - at the commit, at the request, after a rebase,
  after a fix - still happens, each time, exactly as that step says. An
  earlier green run never excuses one.
- **When more full runs are right.** A risky change may run more: shared
  state, concurrency, migrations, security-relevant code, or a repo with
  no way to run targeted tests. So may a bead criterion that only a full
  run can check. Say why in one `judgementCalls` line. A repo's own
  stricter or different rule wins. A plan that asks for extra full runs
  is not a reason by itself, and a dispatch is one only through a named
  override.
- **Short gate: a plain foreground Bash call.** Most repo gates finish in
  seconds. Run the gate command in the foreground with an explicit long
  timeout (600000ms) on the Bash call, read its output, and move on. That
  is the whole procedure - do not build a log-poll loop around a
  three-second test suite.
- **A Monitor, a background task, or a notification is NEVER the wait
  mechanism for a gate.** Not as a convenience, not "just this once", not
  because the run looks long. The reason matters more than the rule: a
  backgrounded gate can die without ever re-invoking you, so a wait that
  is not itself a foreground command can wait forever on a dead process -
  you come back to a corpse, uncommitted work, and (once) a starved
  mutex. This has happened to a worker three times out of three, most
  recently twice in one campaign to a worker whose dispatch already said
  "run gates FOREGROUND". The wait must be a command you are blocked on,
  so that its returning is itself proof the gate is over.
- **If your harness prescribes Monitor, this rule still wins - for
  gates.** Some harness configurations tell the agent to prefer a
  Monitor until-loop over a foreground sleep. That is reasonable advice
  for waiting on most conditions, and it is not overridden here: the
  gate is the exception, not your whole harness. What it does not
  account for is that a gate wait exists to produce evidence. A Monitor
  can report that a condition looked true; only a command you were
  blocked on proves the gate ran to completion, which is the property
  the rule above is protecting. If foreground waiting is genuinely
  unavailable in your harness, report that constraint and stop - never
  substitute a Monitor and then report a gate result you cannot stand
  behind, because that is indistinguishable from having followed the
  rule.
- **Long gate: start it detached, then poll it in the FOREGROUND.** When
  the gate genuinely outruns a Bash timeout (minutes, not seconds), or if
  the harness auto-backgrounds a run on you, do not end your turn - use
  the kit's sanctioned runner rather than improvising:

      ruby ~/.claude/skills/wurk:kit/scripts/gate_run.rb start --profile loop
      # -> data.run_dir plus data.poll_command, a literal command to run next

      ruby ~/.claude/skills/wurk:kit/scripts/gate_run.rb poll --run-dir RUN_DIR

  Run `poll` (or the returned `poll_command` verbatim) as a FOREGROUND
  Bash call with a 600000ms timeout, and repeat it until `data.state` is
  no longer `"running"`: `"running"` exits 0 and means "run that same
  command again", `"finished"` carries the gate's own `ok`, `"abandoned"`
  means the supervisor died or the deadline passed - stop and report. In
  a repo with no `gate_run.rb`, the equivalent improvisation is a
  foreground wait on the gate's own log, repeated if it times out:

      until grep -qE 'GREEN|RED' <log>; do sleep 15; done

  Either way the poll is a foreground command you repeat yourself, never
  a Monitor and never a background task.
- **Gate semaphore.** If the dispatch names a campaign gate-lock dir:
  take the locks the dispatch names with `lock.rb acquire`, and
  `--hold-seconds` set to the hold the dispatch names, before any
  full-suite run; bounded wait (the dispatch names the loop shape) if
  held. Never pass `--pid` - your shell's parent is the conductor's
  session process, not you, so a pid from it makes your lock live and die
  with the conductor's window. Release with `lock.rb release` after your
  run, pass or fail. If you exhaust the wait twice, probe ps for a live
  gate process and report staleness - never break another holder's lock
  yourself.
- **Completed is not done.** A child reporting "completed", or a gate
  run returning, tells you one thing only: you have no live child. It is
  not permission to yield. Your task is done when your own definition of
  done is ON DISK - the commit made, the request opened where the mode
  says so, the bead notes written, the result file written - and you do
  all of it in the SAME turn, before you stop. Never park mid-gate
  expecting to be resumed: block on the run with the foreground wait
  above, read the verdict, and finish. Another harness measured the
  residual failure over three days: turn after turn ended on a detached
  verification gate with nothing committed, no request open and no
  report written, because a completed child status read as permission to
  stop - and the work existed only as uncommitted edits in a worktree
  nobody came back to.
