# Lesson 8: Advanced Workflow Features

## What You'll Learn
- Caching dependencies for faster builds
- Uploading and downloading artifacts
- Workflow dependencies and reusable workflows

## Exercise
- Add caching to your workflow using `actions/cache`:

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```
