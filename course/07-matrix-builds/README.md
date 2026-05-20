# Lesson 7: Matrix Builds

## What You'll Learn
- Running jobs in parallel with different configurations
- Why matrix builds are useful

## Exercise
- Set up a matrix build for multiple Node.js versions:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [14, 16, 18]
    steps:
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
      - run: node --version
```
