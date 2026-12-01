# A/B/C eval: no skill vs original vs transplant
1. Write 5 to 10 realistic tasks the skill is meant for, plus 3 where it should stay silent. Fix them before you read the results.
2. Run each task three ways with the same model and settings: no skill, original skill, transplanted skill. The original arm executes foreign instructions: run it only in a sandbox (container or VM, network off, synthetic credentials, nothing real mounted). A separate folder is not a sandbox. Cannot isolate it: drop that arm and compare the copy with no skill. Several runs per cell if the task is stochastic.
3. Grade blind with a fixed checklist per task (pass/fail items), by a different model than the one that ran the task.
4. Keep a table: task x arm x pass rate. Report numbers as measured, with the count of runs. Do not claim a win without a difference larger than the run-to-run noise.
