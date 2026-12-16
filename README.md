# Task Scheduler: G-Research Cambridge Coding Challenge

Python scheduler for assigning tasks to processors in a multi-processor system, written in a timed atmosphere for the G-Research Cambridge Coding Challenge at the University of Cambridge (October 2024).

## Approach
- Scores every task-processor pairing by its expected reward.
- Prioritises tasks that are close to losing their deadline bonus.
- Assigns tasks greedily from the highest-scoring pairing down.

## Result
Placed 4th of 40–50 teams.

## Team
Two-person entry with Ghazi Kanaan. I wrote the scheduler code in this repository.

## Run
python scheduler.py
