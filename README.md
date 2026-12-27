# Finance Agent Logbook

A log of what AI did in finance work: what it was asked, what it gave back, who checked it and what they decided.

![Screenshot of the logbook](docs/screenshot.jpg)

**All sample data is synthetic.** The runs, people, companies and numbers are made up. No employer data is used anywhere.

## Problem

Finance teams are starting to use AI for comments, queries, forecasts and checks. A month later, someone asks where a number came from. If the prompt and the review were never written down, nobody can answer.

## Why I built it

I'm a Senior Financial Analyst. Finance needs proof of what AI did and who approved it. A chat window doesn't give you that.

I wanted a record that works like the controls finance already uses. The person who prepared the work can't approve it. A rejection needs a reason. A decision can be changed, but the first one stays on record.

## Live demo

[Open the app](https://finance-agent-logbook.netlify.app)

## What it does

- **Logs each run.** Task, prompt, model, inputs, output and who prepared it. You can't edit a run after you log it.
- **Needs a second person.** The reviewer approves, approves with edits, or rejects. The name can't match the person who prepared the run.
- **Shows what changed.** When a reviewer edits the output, you see the AI version and the final version.
- **Keeps an audit trail.** Every step is added as a new event with its own seal, and each seal depends on the one before it. If someone changes an old event in the saved data, the app shows where the trail breaks.
- **Estimates time saved.** Time by hand minus time with AI. A rejected run counts as time lost, because the work still has to be done.
- **Searches, filters and exports.** One CSV for the runs you see, and one for the full audit trail.

You type or paste each run in. The app doesn't connect to an AI model.

## How to run

Download the folder and open `index.html` in a browser. There is nothing to install.

The log is saved in your browser. "Start over with sample data" brings back the nine sample runs.

## Limits

- This is a demo, not a system of record. Names are typed in, not checked with a login.
- The seals catch a changed event. They can't stop someone who rebuilds the whole trail or deletes the latest events. A real version would store the log on a server that users can't edit.
- The log stays in one browser and isn't encrypted, so don't put confidential data in it.
- Time saved is an estimate, only as good as the minutes people enter.

## What I learned

- "Approved" is not enough detail. Knowing that a reviewer had to fix the output, and why, tells you much more about where AI can be trusted.
- Time saved looks better than it is if you leave out rejected runs. In the sample, counting them cuts the total from 87 minutes to 47.
- It's easier to keep an honest history when you can only add to it. Once old records can be edited, you have to trust everyone who can edit them.
