# GitHub Actions Workflows Documentation

Welcome to the GitHub Actions Workflows documentation! This wiki provides detailed explanations for each workflow template, helping you understand what each workflow does and how to customize it for your project.

## 📚 Available Workflows

### Getting Started
- **[Hello GitHub Actions](Hello-GitHub-Actions)** - A simple introduction workflow to get started with GitHub Actions

### Java Workflows

#### Continuous Integration (CI)
- **[Java CI Build & Test](Java-CI-Build-Test)** - Build and test Java applications using Gradle
- **[Java CI Coverage](Java-CI-Coverage)** - Generate and upload code coverage reports using JaCoCo

#### Continuous Deployment (CD)
- **[Java CD Build Artifact](Java-CD-Build-Artifact)** - Build Java applications and upload JAR artifacts

### Angular Workflows

#### Continuous Integration (CI)
- **[Angular CI Build & Test](Angular-CI-Build-Test)** - Build and test Angular applications
- **[Angular CI Lint & Format](Angular-CI-Lint-Format)** - Run linting and format checks for Angular projects

#### Continuous Deployment (CD)
- **[Angular CD Deploy to GitHub Pages](Angular-CD-Deploy-GitHub-Pages)** - Deploy Angular applications to GitHub Pages

## 🚀 Quick Start

1. **Choose a workflow** that matches your project type
2. **Copy the workflow file** to your `.github/workflows/` directory
3. **Read the documentation** for that workflow to understand required customizations
4. **Modify the workflow** according to your project structure
5. **Set up required secrets** (if any)
6. **Commit and push** to trigger the workflow

## 📋 Workflow Categories

### CI Workflows
These workflows run on every push and pull request to ensure code quality:
- Build verification
- Test execution
- Code coverage
- Linting and formatting

### CD Workflows
These workflows handle deployment and artifact creation:
- Artifact building
- Deployment to hosting platforms
- Release management

## 🔧 Common Customizations

Most workflows will require you to modify:

1. **Working Directory** - Update `working-directory` paths to match your project structure
2. **Build Commands** - Adjust build/test commands to match your project's scripts
3. **Branch Names** - Change branch names from `main` to your default branch
4. **Node/Java Versions** - Update version numbers to match your requirements
5. **Secrets** - Add required secrets in repository settings

## 📖 Documentation Structure

Each workflow documentation page includes:
- **Overview** - What the workflow does
- **Triggers** - When the workflow runs
- **Prerequisites** - Required setup and secrets
- **Step-by-Step Explanation** - Detailed breakdown of each step
- **Customization Guide** - What to change for your project
- **Troubleshooting** - Common issues and solutions

## 🆘 Need Help?

If you encounter issues:
1. Check the workflow's documentation page for troubleshooting tips
2. Review the workflow logs in the Actions tab
3. Ensure all prerequisites are met
4. Verify secrets and permissions are configured correctly

**Note:** All workflows follow GitHub Actions best practices including:
- Minimal required permissions
- Proper caching strategies
- Clear step naming
- Error handling

---

## 🧑‍💻 Maintained By

**Kapil Garg** – Java Full Stack Developer

Dedicated to writing clean, readable code and empowering other developers through shared learning.

📎 [Portfolio](https://kappilgarg.dev/) • [GitHub](https://github.com/kappil-garg) • [LinkedIn](https://www.linkedin.com/in/kappil-garg/)

---