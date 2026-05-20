# Lesson 6: Environment Variables and Secrets

## What You'll Learn
- Setting and using environment variables
- Storing and referencing secrets securely

## Exercise
- Add an environment variable to your workflow:

```yaml
steps:
  - run: echo "Hello $MY_NAME"
    env:
      MY_NAME: World
```

- Add a secret in your repo settings and use it in a workflow.
