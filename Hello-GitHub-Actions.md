# Hello GitHub Actions

A simple introduction workflow to get started with GitHub Actions. This workflow demonstrates basic GitHub Actions concepts and shows how to access GitHub context variables.

## 📋 Overview

This workflow is perfect for:
- Learning GitHub Actions basics
- Testing GitHub Actions setup
- Understanding GitHub context variables
- Demonstrating workflow triggers

## 🎯 What This Workflow Does

1. Checks out the repository code
2. Displays a greeting message
3. Shows the current branch name
4. Displays the current date and time
5. Lists repository files
6. Shows GitHub context information (repository, actor, workflow name)

## ⚡ Triggers

This workflow runs on:
- **Push** to the `main` branch
- **Pull requests** to any branch

```yaml
on:
  push:
    branches:
    - main
  pull_request:
```

### Customization

To change when the workflow runs:

**Run on different branches:**
```yaml
on:
  push:
    branches:
    - main
    - develop
    - 'release/**'
```

**Run only on pull requests:**
```yaml
on:
  pull_request:
```

**Run on schedule (cron):**
```yaml
on:
  schedule:
    - cron: '0 0 * * *'  # Daily at midnight UTC
```

## 🔐 Permissions

This workflow requires minimal permissions:
- `contents: read` - To read repository contents

No additional secrets or permissions are required.

## 📝 Step-by-Step Explanation

### Step 1: Checkout Repository
```yaml
- name: 📥 Checkout repository
  uses: actions/checkout@v4
```
- **Purpose**: Downloads the repository code to the runner
- **Action**: `actions/checkout@v4` (official GitHub action)
- **No customization needed** - Works for all repositories

### Step 2: Say Hello
```yaml
- name: 👋 Say hello
  run: echo "Hi from GitHub Actions! 🚀"
```
- **Purpose**: Demonstrates basic shell command execution
- **Customization**: Change the message to anything you want

### Step 3: Show Branch Name
```yaml
- name: 🌿 Show branch name
  run: echo "Current branch => ${{ github.ref_name }}"
```
- **Purpose**: Shows how to access GitHub context variables
- **Variable**: `github.ref_name` contains the branch or tag name
- **Other useful variables**:
  - `github.ref` - Full ref (e.g., `refs/heads/main`)
  - `github.sha` - Commit SHA
  - `github.event_name` - Event that triggered the workflow

### Step 4: Show Date & Time
```yaml
- name: 🕒 Show current date & time
  run: date
```
- **Purpose**: Shows system command execution
- **Note**: Time is in UTC by default

### Step 5: List Repository Files
```yaml
- name: 📂 List repo files
  run: ls -R
```
- **Purpose**: Lists all files in the repository recursively
- **Customization**: 
  - `ls -la` - Detailed listing
  - `find . -type f` - Find all files
  - `tree` - Tree structure (if installed)

### Step 6: Show GitHub Context
```yaml
- name: 🔎 Show GitHub context (summary)
  run: |
    echo "Repository: ${{ github.repository }}"
    echo "Actor: ${{ github.actor }}"
    echo "Workflow: ${{ github.workflow }}"
```
- **Purpose**: Demonstrates multiple GitHub context variables
- **Variables used**:
  - `github.repository` - Repository name (owner/repo)
  - `github.actor` - Username that triggered the workflow
  - `github.workflow` - Workflow name

## 🛠️ Customization Guide

### Minimal Changes Required
**None!** This workflow works out of the box for any repository.

### Optional Enhancements

**Add more context information:**
```yaml
- name: 🔎 Show extended GitHub context
  run: |
    echo "Repository: ${{ github.repository }}"
    echo "Actor: ${{ github.actor }}"
    echo "Workflow: ${{ github.workflow }}"
    echo "Event: ${{ github.event_name }}"
    echo "Commit SHA: ${{ github.sha }}"
    echo "Commit Message: ${{ github.event.head_commit.message }}"
```

**Add conditional steps:**
```yaml
- name: 🌿 Show branch name
  if: github.event_name == 'push'
  run: echo "Current branch => ${{ github.ref_name }}"
```

**Add job outputs:**
```yaml
jobs:
  basic-checks:
    runs-on: ubuntu-latest
    outputs:
      branch: ${{ steps.branch.outputs.name }}
    steps:
      - name: 🌿 Get branch name
        id: branch
        run: echo "name=${{ github.ref_name }}" >> $GITHUB_OUTPUT
```

## 🧪 Testing

1. **Copy the workflow** to `.github/workflows/hello-gh-actions.yml`
2. **Commit and push** to the `main` branch
3. **Check the Actions tab** to see the workflow run
4. **Click on the workflow run** to see the output of each step

## 📊 Expected Output

When you run this workflow, you should see:
- A greeting message
- The branch name (e.g., `main`)
- Current date and time
- List of all repository files
- Repository, actor, and workflow information

## 🔍 Troubleshooting

### Workflow doesn't run
- **Check**: Is the workflow file in `.github/workflows/`?
- **Check**: Is the file extension `.yml` or `.yaml`?
- **Check**: Is the YAML syntax valid?

### No output visible
- **Check**: Click on the workflow run in the Actions tab
- **Check**: Expand each step to see its output
- **Check**: Look for any error messages

### Wrong branch name
- **Verify**: The branch you pushed to matches the trigger
- **Note**: `github.ref_name` shows the branch that triggered the workflow

## 📚 Related Resources

- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [GitHub Context Variables](https://docs.github.com/en/actions/learn-github-actions/contexts#github-context)
- [Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)

## 🎓 Learning Points

This workflow teaches you:
- ✅ Basic workflow structure
- ✅ How to use GitHub Actions
- ✅ Accessing GitHub context variables
- ✅ Running shell commands
- ✅ Workflow triggers

---

**Next Steps**: Try modifying this workflow to experiment with different GitHub context variables and commands!

---
