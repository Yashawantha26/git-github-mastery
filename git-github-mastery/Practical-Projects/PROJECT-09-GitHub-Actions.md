# Project 09: Automate a Project with GitHub Actions

[Home](../README.md) · [All projects](README.md) · [Next project →](PROJECT-10-GitHub-Pages.md)

## Objective
Run tests automatically on every push and PR.

## Requirements
- Node.js installed
- A GitHub repository cloned locally

## Step-by-step instructions and commands

### Step 1: Write code

`sum.js`:

```js
export const sum = (a, b) => a + b;
```

`package.json`:

```json
{ "type": "module" }
```

### Step 2: Write a test

`sum.test.js`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { sum } from './sum.js';

test('adds two numbers', () => {
  assert.equal(sum(2, 3), 5);
});
```

```bash
node --test
```

### Step 3: Add the workflow

`.github/workflows/test.yml`:

```yaml
name: Test
on:
  push:
    branches: [main]
  pull_request:
permissions:
  contents: read
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24
      - run: node --test
```

### Step 4: Push

```bash
git add .
git commit -m "ci: run tests"
git push
```

### Step 5: Break it on purpose

Change `+` to `-`, push on a branch, open a PR, see the failure, then fix it.

## Expected results
- The **Actions** tab shows a green run; the broken PR shows a red check.

## Troubleshooting

| Problem | Solution |
|---|---|
| No run appears | Check the path and that Actions is enabled |
| YAML error | Indent with spaces, not tabs |
| Push refused for a workflow file | A classic token needs the `workflow` scope; a fine-grained token needs Workflows write |
