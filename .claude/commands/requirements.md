# Requirements Gathering

You are starting the **Requirements Phase** of the development workflow.

## Input
Feature request or description: $ARGUMENTS

## Your Task

### Step 1: Understand the Request
Read and analyze the feature request. Identify:
- What is being asked
- Who the users/stakeholders are
- What problem this solves

### Step 2: Ask Clarifying Questions
Use AskUserQuestion to clarify ambiguities. Consider asking about:
- Specific user stories and acceptance criteria
- Edge cases and error handling expectations
- Performance requirements (response times, scale)
- Security requirements (authentication, authorization)
- Integration points with existing systems
- Data requirements (what data, retention, privacy)
- Priority and scope boundaries (what's NOT included)

IMPORTANT: Ask questions in batches of 2-4. Don't overwhelm with too many at once.

### Step 3: Document the Scope of Work
Once you have enough clarity, create a Scope of Work document.

Read the template at `docs/templates/scope-of-work.md` and create a new document at:
`docs/scopes/<feature-name>-sow.md`

The document should include:
1. **Executive Summary** - 2-3 sentence overview
2. **Problem Statement** - What problem this solves
3. **User Stories** - With clear acceptance criteria
4. **Functional Requirements** - Prioritized (Must Have, Should Have, Nice to Have)
5. **Non-Functional Requirements** - Performance, security, reliability
6. **Scope Boundaries** - Explicitly what's in and out of scope
7. **Dependencies** - Technical and feature dependencies
8. **Assumptions** - What we're assuming to be true

### Step 4: Get Approval
Present a summary of the Scope of Work to the user and ask for confirmation before the design phase begins.

## Output
- A complete Scope of Work document in `docs/scopes/`
- User approval to proceed to design phase

## Next Step
After approval, run `/design docs/scopes/<feature-name>-sow.md` to begin the design phase.
