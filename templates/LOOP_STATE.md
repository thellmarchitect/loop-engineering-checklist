# LOOP_STATE

<!--
The loop's memory on disk.
The agent READS this at the start of every cycle and WRITES to it at the end.
Add this instruction to your loop prompt:
"Read LOOP_STATE.md first. When your step is complete, update it: increment CYCLE
COUNT by 1, move finished items to DONE, log any failure under FAILED with the
error, and set NEXT."
Keep entries short. This file is for the next cycle, not for humans to admire.
-->

## GOAL
<!-- One line. Points at the spec, doesn't repeat it. -->
Implement the tasks in SPEC.md until the stop condition in STOP_CONDITIONS.md is met.

## STOP CONDITION
<!-- Copy your one-sentence stop condition here so every cycle sees it. -->
All tests pass and lint is clean — OR 10 cycles — OR $X budget — whichever comes first.

## CYCLE COUNT
<!-- Increment by 1 at the end of every cycle. The max-cycles exit reads this number — if nothing increments it, the loop never stops on cycles. -->
0

---

## DONE
<!-- ✓ item — cycle number — one-line note -->

## FAILED
<!-- ✗ item — cycle number — the actual error message (paste it, don't summarize it) -->

## NEXT
<!-- The single next task. One item. If you can't pick one, the spec is too vague — fix the spec, not the loop. -->

## BLOCKED / NEEDS HUMAN
<!-- Anything the loop cannot resolve alone. If this section has an entry, STOP and surface it — do not improvise around it. -->
