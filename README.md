# 🤖 AI-Powered Pull Request Code Review Workflow

An automated code review pipeline that uses AI to analyze pull request diffs and post intelligent review comments directly on GitHub. Built as an n8n workflow, it triggers on every PR event, extracts code changes, sends them to an AI agent for review, and publishes the feedback as a PR comment — with an optional label to track reviewed PRs.

---

## Workflow Overview

![Workflow Diagram](github.png)

---

## How It Works

When a pull request is opened or updated on a connected GitHub repository, this workflow automatically kicks in. It fetches the changed files, constructs a structured prompt from the diffs, passes it to an AI-powered code review agent, and posts the review as a comment on the PR. The entire process runs without any manual intervention.

---

## Workflow Nodes — Step by Step

### 1. PR Trigger (GitHub Trigger)

The **PR Trigger** node is the entry point of the entire workflow. It listens for pull request events on a specified GitHub repository (in this case, `Deep234-web/PowerBI-Proj...`). Whenever a pull request is opened, synchronized (new commits pushed), or reopened, this node fires and passes the event payload downstream.

The payload includes critical metadata such as the repository owner, repository name, pull request number, branch details, and the author of the PR. This information is used by subsequent nodes to dynamically fetch the correct data from GitHub's API.

**Key details:**
- Event type: Pull Request
- Triggers on: open, synchronize, reopen
- Output: Full GitHub webhook payload (`$json.body`)

---

### 2. Get File's Diffs from PR (HTTP Request)

Once the trigger fires, the **HTTP Request** node reaches out to the GitHub REST API to retrieve the list of changed files and their diffs for that specific pull request. It constructs the API URL dynamically using values from the trigger payload:

```
https://api.github.com/repos/{{$json.body.sender.login}}/{{$json.body.repository.name}}/pulls/{{$json.body.number}}/files
```

This endpoint returns an array of file objects, each containing the filename, status (added, modified, removed), and the patch — a unified diff showing exactly what lines were added or removed. This raw diff data forms the foundation for the AI review.

**Key details:**
- Method: GET
- Authentication: GitHub token (configured in n8n credentials)
- Output: Array of file objects with `filename`, `status`, and `patch` fields

---

### 3. Create Target Prompt from PR Diffs (Code Node)

The **Code** node is where the raw diff data gets transformed into a clear, actionable prompt for the AI agent. It runs a JavaScript snippet that:

1. **Parses the file diffs** returned by the previous HTTP Request node.
2. **Formats each diff** with its corresponding file name so the AI knows which file each change belongs to.
3. **Builds a structured natural language prompt** that provides context and instructions to the AI agent.

The final output is a well-formed instruction like:

> *"You are a senior iOS developer. Please review the following code changes in these files..."*

This prompt engineering step is crucial — it frames the AI's role, sets expectations for the review quality, and presents the diffs in a readable format. The specificity of the role (e.g., "senior iOS developer") can be customized to match the project's tech stack.

**Key details:**
- Language: JavaScript
- Input: File array from the HTTP Request node
- Output: A single string prompt ready for the AI agent

---

### 4. Code Review Agent (AI Agent)

The **Code Review Agent** is the brain of the workflow. It receives the structured prompt from the previous step and performs an in-depth code review. This node is configured as an AI agent with access to:

- **Chat Model** — An OpenAI Chat Model (e.g., GPT-4) that powers the actual reasoning and review generation. The model analyzes the diffs for bugs, code smells, style issues, security vulnerabilities, performance concerns, and best practice violations.
- **Memory** — Allows the agent to maintain context within the review session, which is useful when reviewing large PRs with many interconnected file changes.
- **Tool** — The agent can optionally use external tools during its review process.

Additionally, the agent references a **Google Sheet Best Practices** knowledge base. This is a Google Sheet (or any other database/document) that contains the team's coding guidelines, conventions, and standards. By grounding the AI in your team's specific rules, the reviews become far more accurate and opinionated — catching not just generic issues but deviations from your team's agreed-upon patterns.

**Key details:**
- Model: OpenAI Chat Model (configurable — GPT-4, GPT-4o, etc.)
- Knowledge source: Google Sheets with team coding guidelines
- Output: A detailed, structured code review in natural language

---

### 5. GitHub Robot — Post Review Comment (GitHub Node)

Once the AI agent produces its review, the **GitHub Robot** node takes that output and posts it as a comment on the pull request using the GitHub API. The comment appears in the PR's conversation tab, making it immediately visible to the PR author and all reviewers.

The review is posted under the credentials of the configured GitHub bot account, so it's clearly distinguishable from human comments. The comment typically includes file-by-file feedback, severity indicators, and actionable suggestions.

**Key details:**
- Operation: Create Review / Create Comment
- Target: The same PR that triggered the workflow
- Content: The AI-generated code review

---

### 6. Add Label to PR (GitHub Node — Optional)

The final node is an optional step that adds a label like **`ReviewedByAI`** to the pull request after the AI comment has been posted. This provides a quick visual indicator in the GitHub UI that the PR has already been through an automated review pass.

This is particularly useful for teams that use labels to track PR status. At a glance, maintainers can see which PRs have received AI feedback and which are still pending.

**Key details:**
- Operation: Edit Issue (PRs are issues in GitHub's API)
- Label added: `ReviewedByAI` (customizable)
- Timing: Runs after the review comment is successfully posted

---

## Architecture Summary

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  PR Trigger  │────▶│  Get PR Diffs    │────▶│  Build AI Prompt    │
│  (Webhook)   │     │  (GitHub API)    │     │  (Code Node)        │
└─────────────┘     └──────────────────┘     └─────────┬───────────┘
                                                        │
                                                        ▼
┌─────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│ Add Label   │◀────│  Post Comment    │◀────│  Code Review Agent  │
│ (Optional)  │     │  (GitHub API)    │     │  (AI + Guidelines)  │
└─────────────┘     └──────────────────┘     └─────────────────────┘
```

---
