# Q5: GitHub Actions Workflow with Status Badge

## 📋 Question
Create a GitHub Actions workflow and add a status badge to your README.md.

## 🧠 Concepts Covered
- **Status Badges**: Visual indicators of CI/CD pipeline health
- **README.md**: Repository documentation
- **GitHub Actions Workflows**: Automated testing/deployment

## 🔧 How We Solved It

### Step 1: Create a workflow
`.github/workflows/ci.yml`:
```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: echo "Tests passed!"
```

### Step 2: Add badge to README.md
```markdown
![CI](https://github.com/YOUR_USERNAME/YOUR_REPO/actions/workflows/ci.yml/badge.svg)
```

### Step 3: Trigger the workflow and ensure it passes (green check)

## 📚 Key Takeaways
- Badge URL format: `https://github.com/USER/REPO/actions/workflows/FILENAME/badge.svg`
- The workflow must pass successfully (green) for the badge to show a passing status
- You can find the badge markdown by going to Actions → your workflow → ••• → Create status badge
