# Lesson 3: Workflow Triggers

## What You'll Learn
- Different event triggers (push, pull_request, schedule)
- How to customize when workflows run

## Exercise
- Try changing your workflow to run on `pull_request` or on a schedule:

```yaml
on:
  pull_request:
  schedule:
    - cron: '0 0 * * *'
```

- Commit and observe when it runs.
