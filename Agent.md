NOT BUILT YET

# Future direction: an agent architecture.

## Purpose
In this project I tested whether FGA improves on Gleason alone.
There is more to test, such as specific genes and expression. The agent would help me test them faster, using the same method each time.

## What it would do
1. Read the results of past experiments.
2. Suggest one new experiment and explain why it is worth trying.
3. Wait for my approval.
4. Run it through the same `evaluate` function used in this project.
5. Record the result, including ideas that didn't work.
6. Explain the result for me to check.

## Rules
- It never sees the final test patients.
- It can't change the evaluation function or the decision rule.
- It only uses information available at the time of prediction.

## Main risk
If it tries 100 ideas, some will look good by luck. Recording every attempt shows how many were tried. Testing the final model on separate patients shows whether the improvement is real.

## What it needs first
- Gene data for these patients.
- A separate group of patients for the final test.
- A results file, as `evaluate` doesn't save its scores yet.

## How I would judge it
Does the best idea it found still beat Gleason alone on the separate patients?
