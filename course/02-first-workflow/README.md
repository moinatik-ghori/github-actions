# Lesson 2: Your First Workflow

## What You'll Learn
- How to write a workflow YAML file
- Where to put workflow files
- How to trigger workflows on push

## Steps
1. In your repo, create a folder: `.github/workflows/`
2. Add a file: `hello.yml` with the following:

```yaml
name: Hello World
on: [push]
jobs:
  say-hello:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Hello, GitHub Actions!"
```

3. Commit and push. Make a change to see it run!

## Checkpoint
- [ ] I created and ran my first workflow
