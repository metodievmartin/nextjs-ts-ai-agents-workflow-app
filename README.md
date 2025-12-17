# FocusBoard

A simple task management application built to demonstrate AI-powered development workflows using Claude Code and Cursor.

## 🎯 Overview

This repository contains the complete **AI Engineering Reliability Stack**:

1. **Context Architecture** - AGENTS.md files that serve as AI memory
2. **Plan → Act → Reflect Loop** - Structured development rhythm
3. **Four Agent Roles** - Planner, Coder, Tester, Reviewer specialization
4. **Bounded Scope** - Small, testable, reviewable changes
5. **Cross-Tool Sync** - Consistent behavior between Claude Code and Cursor

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- Docker and Docker Compose
- Claude Code or Cursor IDE

### Setup

```bash
# Clone and install dependencies
npm install

# Start PostgreSQL database and MCP (make sure Docker is running)
npm run database:up

# Verify project setup
npm run verify

# Start development server
npm run dev
```

## 🏗️ Architecture

### Technology Stack

- **Frontend**: Next.js 16 + TypeScript + TailwindCSS
- **Backend**: Next.js API routes + TypeORM
- **Database**: PostgreSQL (Docker)
- **UI**: shadcn/ui components
- **Testing**: Jest + React Testing Library

### Layer Structure

```
├── core/domain/          # Pure business logic + entities
├── core/services/        # Business logic services
├── app/api/             # REST API endpoints
├── components/          # React UI components
└── database/            # TypeORM configuration
```

## 🤖 AI Context System

### Root Context (`AGENTS.md`)

Global project rules, build commands, coding standards

### Nested Context

- `core/AGENTS.md` - Domain layer constraints
- `app/api/AGENTS.md` - API patterns and validation
- `components/AGENTS.md` - UI standards and accessibility

## 🤖 Agentic Workflow

This project implements a structured AI development workflow using four specialized agents that follow the **Plan → Act → Reflect** loop.

### The Plan → Act → Reflect Loop

```
        PLAN ──────────────────► ACT
        Surface AI reasoning     Execute scoped changes
        steps based on context   with review/approval
              ▲                       │
              │                       │
              │                       ▼
              └─────── REFLECT ───────┘
                      Validate results and
                      request explanations
                      before finalizing
```

This loop runs implicitly in AI tools. This workflow makes it explicit and enforceable.

### The Four Agents

| Agent        | Role                                                      | Ownership                                    | Tool Mode  |
| ------------ | --------------------------------------------------------- | -------------------------------------------- | ---------- |
| **Planner**  | Breaks tasks into steps using repo context and guardrails | AI-led, human verifies intent                | Plan mode  |
| **Coder**    | Implements scoped changes following the plan              | AI-led, human approves diff                  | Apply diff |
| **Tester**   | Validates behavior with tests and type checks             | Shared - AI assists, human decides pass/fail | Test runs  |
| **Reviewer** | Evaluates clarity, architecture, and safety before merge  | Human-led, AI assists with summaries         | PR review  |

**Key insight**: These roles are mental boundaries, not separate tools. The same AI can act as any of these. Guardrail files and context make the handoffs enforceable.

### Agent Responsibilities

**Planner** (`.claude/agents/planner.md`)

- Analyzes business problems from feature cards
- Discovers existing codebase patterns
- Creates `{feature}.tasks.md` with actionable task breakdown
- Output: Task file with business context, patterns found, and implementation steps

**Coder** (`.claude/agents/coder.md`)

- Executes tasks from the task file sequentially
- Follows discovered patterns with explicit design principles (YAGNI, DRY, SRP, SoC)
- Updates task file with implementation evidence
- Output: Working code + updated task file with completion status

**Tester** (`.claude/agents/tester.md`)

- Validates business value through user-centric tests
- Follows Testing Library principles: test user behavior, not implementation
- Runs quality checks (`npm run verify`)
- Output: Test files + validation summary appended to task file

**Reviewer** (`.claude/agents/reviewer.md`)

- Reviews security (OWASP Top 10), performance, and code quality
- Provides specific file:line references with working fixes
- Produces structured review report with verdict
- Output: Review report with actionable items and merge decision

### Creating Custom Agents

To create more agents, you could use the template at `.claude/agents/TEMPLATE.md`. It implements the **5-part Structured Instructions framework**:

1. **Context** - Agent's role and operational reality
2. **Objective** - Single, measurable outcome
3. **Constraints** - Guardrails, boundaries, and anti-patterns
4. **Checks** - Validation criteria before handoff
5. **Output** - Exact deliverable format

The template includes emergency procedures, context management strategies, and concrete examples.

### The Shared Task File

All agents work with a single `{feature}.tasks.md` file that accumulates information through the workflow:

```
feature-card.md              # Input: business requirements
    ↓
feature-card.tasks.md        # Planner creates task breakdown
    ↓
feature-card.tasks.md        # Coder adds implementation evidence
    ↓
feature-card.tasks.md        # Tester appends validation summary
    ↓
Review Report                # Reviewer produces final assessment
```

This file serves as the handoff mechanism between agents, preserving context and enabling traceability.

### Invoking Agents

**Via slash commands:**

```bash
/plan backlog/micro/01-task-sorting.md         # Planner: feature card → creates .tasks.md
/code backlog/micro/01-task-sorting.tasks.md   # Coder: task file with completed plan
/test backlog/micro/01-task-sorting.tasks.md   # Tester: task file with completed implementation
/review backlog/micro/01-task-sorting.tasks.md # Reviewer: task file with completed tests
```

**Via agent syntax:**

```bash
@agent-planner backlog/micro/01-task-sorting.md         # Planner: feature card → creates .tasks.md
@agent-coder backlog/micro/01-task-sorting.tasks.md     # Coder: task file with completed plan
@agent-tester backlog/micro/01-task-sorting.tasks.md    # Tester: task file with completed implementation
@agent-reviewer backlog/micro/01-task-sorting.tasks.md  # Reviewer: task file with completed tests
```

**Full workflow** for micro tasks (≤20 min):

```bash
/flow backlog/micro/01-task-sorting.md     # Runs all 4 agents in sequence
```

### IMPORTANT - Token Usage Considerations

This workflow generates substantial context through task files, implementation evidence, and review reports. Each agent reads and appends to the shared `.tasks.md` file, accumulating:

- Business context and pattern references (Planner)
- Implementation evidence per task (Coder)
- Test validation summaries (Tester)
- Full review reports (Reviewer)

**To reduce token usage:**

- Use `/flow` only for micro tasks (≤20 min scope)
- Run agents individually for larger features
- Trim verbose sections from `.tasks.md` between phases if needed
- Adjust the output of each agent as necessary
- Consider skipping Tester/Reviewer for trivial changes

### Workflow Example

1. **Start**: Feature card in `backlog/micro/01-task-sorting.md`
2. **Planner**: Reads card → discovers patterns → creates `01-task-sorting.tasks.md`
3. **Coder**: Reads tasks → implements each → marks tasks complete with evidence
4. **Tester**: Reads implementation → writes tests → appends validation summary
5. **Reviewer**: Reviews diff → produces report → approves or requests changes

Each phase builds on the previous, with the task file serving as the persistent context.

## 🎮 Feature Cards

An example backlog with different in size task to experiment with

### Micro Tasks (`backlog/micro/`)

10 small, focused tasks perfect for 15-20 minute sessions:

- Input validation for task creation
- Fix task sorting order
- Add accessibility labels
- Search and filter functionality
- Priority indicators

### Main Tasks (`backlog/main/`)

10 medium features requiring multiple steps:

- Task status filtering
- Project switcher functionality
- Task notes documentation
- Task relationships and grouping

### Audits (`backlog/audits/`)

Larger exploratory tasks that don't follow the typical feature card format:

- Codebase research and documentation
- Documentation debt cleanup
- Security vulnerability assessment

These tasks may require different agents than the Planner→Coder→Tester→Reviewer workflow. Consider creating specialized agents (using `.claude/agents/TEMPLATE.md`) for research, documentation, or security-focused work.

## 📊 Commands Reference

### Development

```bash
npm run dev           # Start development server
npm run build         # Production build
npm run test          # Run all tests
npm run test:watch    # Watch mode testing
npm run lint          # Check code style
npm run tsc:check     # TypeScript validation
```

### Database

```bash
npm run database:up    # Start PostgreSQL
npm run database:down  # Stop PostgreSQL
npm run database:logs  # View DB logs
```

### Tools

```bash
npm run verify        # Verify workshop setup
npm run setup         # Initial project setup
```

## 📚 Key Files

- `AGENTS.md` - Root project context and standards
- `CLAUDE.md` - Claude Code specific configuration
- `[feature-name].tasks.md` - Task-specific plans (shared between AI tools)
- `backlog/` - Progressive difficulty challenges (micro/main/capstone)
- `.claude/agents/` - Specialized role prompts (planner/coder/tester/reviewer)
- `core/AGENTS.md` - Domain layer rules
- `app/api/AGENTS.md` - API layer rules
- `components/AGENTS.md` - UI component rules

## 🔧 Troubleshooting

### Database Issues

```bash
npm run database:down && npm run database:up
```

### Context Sync Issues

Verify nested AGENTS.md files are properly referenced in CLAUDE.md

### Test Failures

```bash
npm run verify  # Full project health check
```
