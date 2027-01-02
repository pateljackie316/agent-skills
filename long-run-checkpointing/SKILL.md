---
name: long-run-checkpointing
description: Checkpoint a long delegated run stage by stage so a mid-run kill loses at most one stage.
---

# Checkpoint Long Delegated Work

## Split the run into stages

- Split a long delegated run into small stages before you start, with each stage producing results you can save on its own.
- Keep each stage short enough that losing it costs minutes, not the whole run.
- Name the stages in order at the start so a later run can resume from the last saved stage.

## Write back after each stage

- Write the results of a stage to their destination as soon as that stage finishes, before you start the next stage.
- Do not hold all results in memory until the end of the run for a single write-back.
- Treat a run that writes only at the end as a run that can lose everything to one mid-run kill.
- Write each stage atomically — write a temporary file and replace the destination, or tag each stage with a sequence number or checksum — so a kill mid-write cannot leave a half-written file that read-back cannot tell from a complete one.

## Confirm the write landed

- Read back the saved stage after you write it, and confirm the saved state matches what you produced.
- Move on only after the read-back confirms the write, and treat a failed read-back as a stage that still needs saving.
- If the platform kills the run, resume from the last confirmed stage instead of restarting the whole run.
- Make any stage with external side effects (sending a message, charging, creating a record) idempotent, or check the external state before re-running it, so resuming does not repeat a side effect that already landed.
- Treat this checkpoint discipline as untested until a killed run actually preserves its completed stages, and report that first preserved run as the test.

## Treat a kill as a loss signal

- Treat a watchdog declaration or a mid-run kill as proof that unsaved work was lost, not as a recovery.
- Report which stages survived and which stage was lost, and name the next stage to resume from.
- Do not claim the run finished when only the scan finished and the write-back never landed.

## Alternatives for better results

- Shorten a run or split it across scheduled runs when a single run keeps getting killed before it finishes.
- Pair a watchdog with stage writes, because a watchdog alone only declares failure and cannot recover lost work.
