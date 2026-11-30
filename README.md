# Viam Sim Jam

Submissions for the Viam Sim Jam, a one-day robot simulation hackathon at Viam HQ in New York on Friday, December 11, 2026.

## Submit your entry

One entry per team, before 4:30 PM on the day.

1. Open a new issue with the **Sim Jam submission** form: [submit an entry](../../issues/new?template=submission.yml).
2. Fill in your team name, your public repository, and the link to the machine in the event org that runs your entry.
3. Keep that machine online until 5:50 PM.

You can edit your issue until 4:30 PM. After that we record the latest commit in your repository and run your entry.

## What your entry needs

Your machine runs a generic service named `simjam-test` with two commands:

- `reset` puts the scene back to its starting state.
- `run` does your task once and returns `passed` (true or false), a one-line `summary`, and `metrics` such as run time.

Both starters include a working `simjam-test` for the starter task. Change `run` to test your own task.

## Test runs

From 2:30 PM, each submission gets one test run, and the result is posted as a comment on your issue. Test runs do not count. If yours fails, fix it and comment on your issue to ask for another.

## Do not post secrets

Issues in this repository are public. Never paste an API key, API key ID, or password into an issue or commit one to your repository. Judges reach your machine through the event org, so they do not need your keys.
