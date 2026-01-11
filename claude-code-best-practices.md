# Claude Code Best Practices

A comprehensive guide combining official Anthropic guidance with expert techniques from Boris Cherny (Anthropic engineer and core Claude Code developer).

*Boris's personal metrics: 259 pull requests shipped in 30 days, every line written with Claude Code + Opus 4.5, with 46 out of 47 consecutive active days.*

---

## Table of Contents

1. [Customize Your Setup](#1-customize-your-setup)
2. [Model Selection](#2-model-selection)
3. [Expand Claude's Capabilities](#3-expand-claudes-capabilities)
4. [Effective Workflows](#4-effective-workflows)
5. [Optimize Your Workflow](#5-optimize-your-workflow)
6. [Multi-Claude Workflows](#6-multi-claude-workflows)
7. [Headless Mode for Automation](#7-headless-mode-for-automation)
8. [Feedback Loops](#8-feedback-loops-most-important)

---

## 1. Customize Your Setup

### CLAUDE.md Files

Create special configuration files that Claude automatically loads. Use them to document:

- Common bash commands and their purposes
- Core files and utility functions
- Code style guidelines and conventions
- Testing instructions and workflows
- Repository etiquette (branching, merging preferences)
- Developer environment setup details
- Project-specific quirks or warnings

**File locations (in order of precedence):**

| Location | Purpose |
|----------|---------|
| Root of repo | Main project config (check into git) |
| Parent directories | Shared config for monorepos |
| Child directories | Loaded on-demand when working in subdirs |
| `~/.claude/CLAUDE.md` | Personal config for all sessions |

> "Your CLAUDE.md files become part of Claude's prompts, so they should be refined like any frequently used prompt."

**Team Knowledge Base:** Whenever Claude produces incorrect output, document the situation and correct approach in CLAUDE.md. This creates a flywheel effect where errors get recorded and future output quality improves.

**Advanced:** Use the GitHub action to tag `@.claude` during code reviews to automatically update CLAUDE.md with reviewer insights.

### Tune Your Configuration

- Press `#` during sessions to have Claude automatically incorporate updates to CLAUDE.md
- Run CLAUDE.md content through a prompt improver
- Add emphasis keywords like `IMPORTANT` or `YOU MUST` to improve adherence
- Iterate on effectiveness through experimentation

### Manage Tool Permissions

Control what Claude can execute using multiple methods:

| Method | Use Case |
|--------|----------|
| "Always allow" prompt | Quick one-time approval |
| `/permissions` command | Add/remove tools interactively |
| `.claude/settings.json` | Project-specific settings (share with team) |
| `~/.claude.json` | Global personal settings |
| `--allowedTools` flag | Session-specific access |

**Best practice:** Use `/permissions` to pre-authorize safe commands rather than `dangerously-skip-permissions`. The former is a whitelist; the latter bypasses all security checks.

### Install Supporting Tools

Install the `gh` CLI to enable GitHub interactions (creating issues, pull requests, reading comments).

---

## 2. Model Selection

Boris consistently uses **Opus 4.5 with thinking mode enabled** for all tasks.

> "I use Opus 4.5 with thinking for everything. It's the best coding model."

**Rationale:**
- While Opus responds slower than Sonnet, it requires less human guidance
- Total time-to-completion decreases with the more capable model
- A faster model may require multiple correction cycles
- A premium model often delivers correct output on the first attempt
- Reduced cognitive overhead outweighs raw compute costs

---

## 3. Expand Claude's Capabilities

### Bash Tools

Claude inherits your shell environment. Teach it about custom tools by:

- Providing tool names with usage examples in CLAUDE.md
- Instructing Claude to run `--help` for documentation
- Documenting frequently-used tools and their purposes

### MCP (Model Context Protocol)

Connect Claude to external services like Slack, BigQuery, Sentry, and more.

**Configuration options:**

| Config Type | Location | Sharing |
|-------------|----------|---------|
| Project-specific | `.mcp.json` in current directory | Team (check into git) |
| Global | `~/.claude/` | Personal only |

**Troubleshooting:** Use `--mcp-debug` flag when launching to debug configuration issues.

**Value:** When Claude can access error monitoring (Sentry), query databases (BigQuery), and send notifications (Slack), it evolves from a code generation tool into a development collaborator.

### Custom Slash Commands

Store prompt templates as Markdown files for recurring workflows.

| Location | Scope |
|----------|-------|
| `.claude/commands/` | Project-specific |
| `~/.claude/commands/` | Available across all sessions |

**Features:**
- Support dynamic parameters using `$ARGUMENTS` keyword
- Both humans and Claude can invoke these commands
- Ensures consistent workflow execution

**Example:** Package component creation with unit tests as `/new-component`.

### Sub-Agents

Use sub-agents for automating common procedures, but design them correctly.

**Effective design (task-focused):**
```
"Execute database migration and generate changelog."
```

**Ineffective design (persona-based):**
```
"You are a database expert. Analyze this problem from an expert perspective."
```

Sub-agents should be task-execution tools, not characters with personalities. Over-specified role definitions cause responses to drift from requirements.

### PostToolUse Hooks

Automate cleanup tasks and handle the "last 10%" of project work:

- Code formatting (Prettier, ESLint)
- Automatic TypeScript type generation
- Changelog updates

Attaching these to hooks ensures consistent code quality after every tool execution.

---

## 4. Effective Workflows

### Explore, Plan, Code, Commit

**Step 1 - Explore:** Have Claude read relevant files, images, or URLs without writing code initially. Use subagents for complex problems to preserve context.

**Step 2 - Plan:** Request a detailed plan using thinking trigger words:

| Trigger | Computation Level |
|---------|-------------------|
| "think" | Basic extended thinking |
| "think hard" | More computation |
| "think harder" | Extended computation |
| "ultrathink" | Maximum computation |

Start sessions in **Plan mode** by pressing `Shift+Tab` twice. Create a document or issue with the plan as a checkpoint.

> "A good plan is really important" for one-shot success. 10 minutes of planning saves an hour of debugging.

**Step 3 - Code:** Ask Claude to implement the solution. Switch to auto-accept edits mode once the plan is validated. Explicitly verify solution reasonableness during implementation.

**Step 4 - Commit:** Have Claude commit changes and create pull requests, updating documentation as needed.

### Test-Driven Development

Claude performs best when it has a clear target to iterate against.

1. Write tests based on input/output pairs (explicitly state you're using TDD)
2. Confirm tests fail without implementation code
3. Commit the tests
4. Have Claude write passing code without modifying tests
5. Use subagents to verify implementation doesn't overfit tests
6. Commit the final code

### Visual Iteration

1. Provide screenshot capability (Puppeteer MCP, iOS simulator MCP, or manual screenshots)
2. Supply design mocks via copy/paste or file paths
3. Ask Claude to implement designs and take screenshots
4. Iterate until output matches the mock
5. Commit when satisfied

### Codebase Q&A

Ask natural questions as if pair-programming:
- "How does logging work?"
- "Why was this API designed this way?"

Claude will agentively explore to find answers. No special prompting needed—this became Anthropic's core onboarding workflow.

### Git Operations

Claude effectively handles:
- Searching git history to answer design questions
- Writing contextual commit messages
- Complex operations (reverting files, resolving rebases, grafting patches)

### GitHub Integration

Claude can manage:
- Creating pull requests (understands "pr" shorthand)
- Implementing code review comments
- Fixing failing builds and linter warnings
- Triaging and categorizing issues

### Jupyter Notebooks

Open Claude Code and `.ipynb` files side-by-side in VS Code. Claude interprets outputs and images for data exploration. Request "aesthetically pleasing" formatting before sharing.

---

## 5. Optimize Your Workflow

### Be Specific in Instructions

Provide clear, detailed directions upfront.

| Quality | Example |
|---------|---------|
| Poor | "add tests for foo.py" |
| Good | "write new test case for foo.py covering edge case where user is logged out; avoid mocks" |

### Use Visual Media

- Paste screenshots (macOS: `cmd+ctrl+shift+4`, then `ctrl+v`)
- Drag and drop images
- Provide file paths to images

Useful for design mocks, UI development, and visual debugging.

### Reference Files and Folders

Use tab-completion to quickly reference repository resources, helping Claude locate correct files.

### Provide URLs

Paste URLs for Claude to fetch and read. Use `/permissions` to allowlist domains and avoid repeated permission prompts.

### Course Correct Early

Stay actively engaged rather than using fully autonomous mode:

| Action | Effect |
|--------|--------|
| Ask Claude to plan first | Prevents wasted implementation effort |
| Press `Escape` | Interrupt any phase while preserving context |
| Double-tap `Escape` | Jump back in history, explore alternatives |
| Request undo | Try different approaches |

> "Though Claude Code occasionally solves problems perfectly on the first attempt, using these correction tools generally produces better solutions faster."

### Use /clear Between Tasks

Reset context windows during long sessions to remove irrelevant conversation and improve focus.

### Create Checklists for Complex Tasks

For large migrations or exhaustive fixes, have Claude use Markdown files as working scratchpads:

1. Run lint commands, write errors to checklist file
2. Address each issue sequentially
3. Check off items as completed

### Multiple Data Input Methods

- Copy and paste directly (most common)
- Pipe into Claude: `cat foo.txt | claude`
- Have Claude pull data via bash/MCP/custom commands
- Request Claude read files or fetch URLs

---

## 6. Multi-Claude Workflows

### Run Multiple Instances in Parallel

Run 5 Claude instances in terminal + 5-10 web sessions concurrently.

- Use system notifications to track which instance needs input
- Use the `&` operator and `--teleport` flag for seamless switching
- Local instances: file system operations and complex builds
- Web interface: quick queries and brainstorming

**Key insight:** Eliminate wait time. While one instance generates code, another drafts documentation.

### Parallel Code Review

Have one Claude write code while another reviews it. Separate Claude instances with different contexts often yield better results than single-instance handling.

### Multiple Repository Checkouts

Create 3-4 separate folder checkouts in different terminal tabs:
1. Start Claude in each with different tasks
2. Cycle through to approve/deny permissions
3. Check progress across instances

### Git Worktrees

Lighter-weight alternative to multiple checkouts:

```bash
git worktree add ../project-feature-a feature-a
cd ../project-feature-a && claude
```

**Benefits:**
- Multiple Claudes work simultaneously on independent tasks
- No merge conflicts between parallel work
- Isolated directories for each branch

**Tips:**
- Use consistent naming conventions
- Maintain one terminal tab per worktree
- Setup iTerm2 notifications (Mac) for attention requests
- Use separate IDE windows per worktree
- Clean up: `git worktree remove ../project-feature-a`

---

## 7. Headless Mode for Automation

Use `-p` flag with prompts for non-interactive contexts (CI, pre-commit hooks, automation).

```bash
claude -p "<your prompt>" --output-format stream-json
```

**Note:** Headless mode doesn't persist between sessions—trigger each time.

### Issue Triage

Automate GitHub events (new issues) to assign labels and categorize incoming problems.

### Subjective Code Review

Claude provides reviews beyond traditional linting, identifying typos, stale comments, misleading names, and other human-focused issues.

### Fanning Out (Large Migrations)

1. Have Claude generate task list (e.g., 2k files needing migration)
2. Loop through tasks calling Claude with specific task and allowed tools
3. Refine prompts iteratively based on results

### Pipelining (Existing Workflows)

```bash
claude -p "<your prompt>" --json | your_command
```

Integrate Claude into data processing pipelines with optional JSON output.

Use `--verbose` flag for debugging; disable in production.

### Automating Extended Tasks

Use plugins like `ralph-wiggum` to keep Claude running in a loop until long-running tasks complete, reducing manual intervention.

---

## 8. Feedback Loops (Most Important)

> Boris ranks this as the **most critical technique**: provide Claude with methods to validate its own work.

**Impact:** Feedback loops improve output quality by **2-3x**.

**Implementation:**
- Enable Claude to execute its generated code
- Run tests automatically
- Let Claude examine error messages
- Allow self-correction based on results

**The closed loop:**
```
Write code → Run tests → Identify issues → Fix → Retest
```

This mirrors human developer workflows and represents the core direction of AI coding tools evolution.

---

## Summary: Core Principles

1. **Setup matters** - Invest in CLAUDE.md configuration and refine it like any frequently-used prompt

2. **Parallel processing multiplies efficiency** - Run multiple instances to convert waiting time into productive time

3. **Knowledge accumulation requires structure** - Document AI tool learnings systematically in CLAUDE.md, not just individual experience

4. **Plan before coding** - 10 minutes of planning saves an hour of debugging

5. **Be specific** - Detailed instructions upfront dramatically improve success rates

6. **Stay engaged** - Course correct early rather than hoping for autonomous perfection

7. **Feedback loops guarantee quality** - Verification mechanisms are essential regardless of tool capability

---

## Quick Reference

| Category | Technique | Key Action |
|----------|-----------|------------|
| Setup | CLAUDE.md | Document conventions, check into git |
| Setup | Permissions | Use `/permissions` whitelist approach |
| Model | Selection | Opus 4.5 with thinking enabled |
| Tools | MCP | Configure in `.mcp.json` |
| Tools | Slash commands | Store in `.claude/commands/` |
| Tools | Sub-agents | Task-focused, not persona-based |
| Tools | Hooks | PostToolUse for cleanup automation |
| Workflow | Planning | `Shift+Tab` twice for Plan mode |
| Workflow | Thinking | Use "think hard" / "ultrathink" triggers |
| Workflow | TDD | Write failing tests first |
| Workflow | Visual | Provide mocks, iterate with screenshots |
| Optimize | Specificity | Detailed instructions upfront |
| Optimize | Correction | `Escape` to interrupt, double-tap to rewind |
| Optimize | Context | `/clear` between unrelated tasks |
| Parallel | Instances | 5 terminal + 5-10 web sessions |
| Parallel | Worktrees | `git worktree add` for isolation |
| Automation | Headless | `-p` flag with `--output-format stream-json` |
| Quality | Feedback | Enable code execution and test running |

---

*Sources:*
- *[Anthropic Engineering: Claude Code Best Practices](https://www.anthropic.com/engineering/claude-code-best-practices)*
- *Boris Cherny's expert techniques (Anthropic engineer, Claude Code core developer)*
