# Lesson 57: Connecting Issues, Pull Requests & Projects

## 1. Introduction

GitHub Issues, Pull Requests, and Projects are important collaboration features.

They work together to help development teams plan tasks, implement changes, review code, and track progress.

## 2. Learning Objectives

After completing this lesson, you should be able to:

- Explain the purpose of Issues, Pull Requests, and Projects.
- Understand how these features work together.
- Connect a Pull Request to an Issue.
- Add Issues and Pull Requests to a Project.
- Understand how merging a Pull Request can close an Issue.

## 3. Understanding the Three Features

### GitHub Issues

Issues describe tasks, bugs, or improvements that need attention.

Example: `Fix the website login button`.

### Pull Requests

Pull Requests propose code changes and allow contributors to review those changes before merging them.

Example: `Fix login button functionality`.

### GitHub Projects

Projects organize and track work using views, fields, and statuses.

Example: Tracking the login button task from Todo to Done.

## 4. How They Work Together

A typical development workflow is:

1. Create an Issue describing the task.
2. Add the Issue to a GitHub Project.
3. Create a branch to work on the task.
4. Make changes and commit them.
5. Push the branch to GitHub.
6. Create a Pull Request.
7. Connect the Pull Request to the Issue.
8. Review and merge the Pull Request.
9. Update the Project status.

## 5. Connecting Pull Requests to Issues

GitHub supports special keywords that connect Pull Requests to Issues.

Examples:

- `Closes #12`
- `Fixes #12`
- `Resolves #12`

The number identifies the Issue.

When the Pull Request is merged into the repository's default branch under the supported conditions, GitHub automatically closes the referenced Issue.
## 6. Adding Issues and Pull Requests to Projects

GitHub Projects can contain existing Issues and Pull Requests.

This allows teams to:

- Organize tasks in one workspace.
- Track implementation progress.
- Monitor code reviews.
- Manage priorities and responsibilities.
- View project progress.

## 7. Practical Example

Imagine a team needs to fix a website login button.

### Step 1: Create an Issue

Title: `Fix the website login button`.

### Step 2: Add It to a Project

Add the Issue to the Website Development Project and set its status to Todo.

### Step 3: Create a Branch

```bash
git switch -c fix-login-button
```

### Step 4: Make Changes and Commit

```bash
git add .
git commit -m "Fix login button functionality"
```

### Step 5: Push the Branch

```bash
git push -u origin fix-login-button
```

### Step 6: Create a Pull Request

Create a Pull Request on GitHub.

Include the following in its description:

```text
Fixes #12

Fixed the login button functionality.
```

Replace 12 with the actual Issue number.

### Step 7: Review and Merge

Review the code changes and merge the Pull Request when it is ready.

### Step 8: Track Completion

Check whether the Issue has closed automatically and update its Project status to Done if necessary.

## 8. Key Takeaways

- Issues describe tasks and problems.
- Pull Requests propose and review code changes.
- Projects organize and track work.
- Pull Requests can be connected to Issues using closing keywords.
- Merging a connected Pull Request can automatically close its Issue.
- Issues and Pull Requests can both be added to Projects.

## 9. Conclusion

Connecting Issues, Pull Requests, and Projects creates a more organized development workflow.

Teams can plan work, implement changes, review code, and monitor progress using GitHub's collaboration tools.

