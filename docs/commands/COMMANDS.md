# Command Reference

Complete reference for all commands in The Agentic Startup.

## Table of Contents

- [The Agentic Startup Commands](#the-agentic-startup-commands)
- [GitHub Spec Kit Commands](#github-spec-kit-commands)
- [Execution Commands](#execution-commands)
- [Agent Delegation](#agent-delegation)
- [GitHub Copilot Commands](#github-copilot-commands)

---

## The Agentic Startup Commands

### `/s:specify [idea]`

Transform an idea into comprehensive specifications.

**Purpose**: Generate Product Requirements Document (PRD), Solution Design Document (SDD), and Implementation Plan.

**Syntax**:
```bash
/s:specify "[feature description]"
```

**Examples**:
```bash
/s:specify "user authentication with JWT tokens"
/s:specify "real-time chat with WebSocket and message history"
/s:specify "payment processing with Stripe integration"
```

**What It Does**:
1. The Analyst clarifies requirements
2. The Architect designs system architecture
3. Generates PRD.md, SDD.md, PLAN.md
4. Creates data models and API contracts
5. The Chief assesses complexity and routes work

**Output**:
```
specs/[feature-name]/
├── PRD.md           # Product requirements
├── SDD.md           # Solution design
├── PLAN.md          # Implementation plan
├── data-model.md    # Database schema
└── contracts/       # API specifications
```

**Options**:
- Include tech stack: `/s:specify "feature" with Node.js and PostgreSQL`
- Specify complexity: `/s:specify "feature" [complexity: high]`
- Focus area: `/s:specify "feature" [focus: security]`

---

### `/s:implement`

Execute specifications phase-by-phase with approval gates.

**Purpose**: Orchestrate parallel agent execution with continuous validation.

**Syntax**:
```bash
/s:implement
```

**What It Does**:
1. The Chief orchestrates parallel execution across 6 tracks
2. Multiple agents work simultaneously
3. Apply phase gates at critical milestones
4. Continuous validation and testing
5. Progress tracking and reporting

**Tracks**:
- **Track A**: Backend Infrastructure
- **Track B**: Frontend Development
- **Track C**: Integration
- **Track D**: Testing
- **Track E**: DevOps & Documentation
- **Track F**: Version Control

**Example**:
```bash
# After creating spec
/s:specify "notification system"

# Implement it
/s:implement

# Monitor progress
status

# Save checkpoint
checkpoint "implementation-complete"
```

**Options**:
- Skip tracks: `/s:implement --skip-track E`
- Focus track: `/s:implement --only-track A,B`
- Dry run: `/s:implement --dry-run`

---

### `/s:refactor [target]`

Improve code quality without breaking existing behavior.

**Purpose**: Detect code smells, improve quality, preserve behavior through testing.

**Syntax**:
```bash
/s:refactor "[target]"
```

**Examples**:
```bash
/s:refactor "database access layer"
/s:refactor "authentication service"
/s:refactor "API controllers"
```

**What It Does**:
1. Analyzes current code for smells and inefficiencies
2. Suggests improvements
3. Applies changes incrementally
4. Runs tests to verify behavior preserved
5. Documents changes

**Refactoring Types**:
- **Code smells**: Long methods, large classes, duplicated code
- **Performance**: Optimize algorithms, reduce complexity
- **Readability**: Better naming, clearer structure
- **Maintainability**: Reduce coupling, increase cohesion
- **Type safety**: Add TypeScript types, improve validation

**Options**:
- Focus area: `/s:refactor "module" --focus readability`
- Aggressive: `/s:refactor "module" --aggressive` (more changes)
- Safe mode: `/s:refactor "module" --safe` (only obvious improvements)

---

### `/s:analyze [system]`

Discover system knowledge, document patterns and business rules.

**Purpose**: Create knowledge repositories by analyzing existing systems.

**Syntax**:
```bash
/s:analyze "[system or component]"
```

**Examples**:
```bash
/s:analyze "authentication flow"
/s:analyze "payment processing system"
/s:analyze "database relationships"
```

**What It Does**:
1. Researcher discovers patterns and relationships
2. Documents business rules and logic
3. Creates knowledge repositories
4. Generates documentation

**Output**:
```
docs/
├── domain/             # Business domain knowledge
├── patterns/           # Discovered patterns
└── interfaces/         # API and interface docs
```

**Analysis Types**:
- **Architecture**: System structure and components
- **Data flow**: How data moves through the system
- **Business logic**: Rules and decision points
- **Integration points**: External dependencies
- **Security**: Authentication, authorization, data protection

---

## GitHub Spec Kit Commands

### `constitution`

Create or update project principles for code quality, testing, and architecture.

**Syntax**:
```bash
constitution
```

**What It Does**:
1. Establishes project principles
2. Defines code quality standards
3. Sets testing requirements
4. Specifies architecture guidelines
5. Documents security, performance, and UX standards

**Output**: `.specify/memory/constitution.md`

**When to Use**:
- Start of new project
- When standards change
- After major architectural decisions

---

### `clarify`

Ask clarification questions about ambiguous requirements.

**Syntax**:
```bash
clarify
```

**What It Does**:
1. Identifies ambiguous areas in specifications
2. Generates specific questions
3. Updates spec with clarifications
4. Validates acceptance criteria

**Example Flow**:
```bash
/s:specify "user dashboard"
clarify
# Claude asks questions
# You answer
# Spec updated automatically
```

---

### `plan [tech stack]`

Create detailed technical implementation plan.

**Syntax**:
```bash
plan "[technology stack]"
```

**Examples**:
```bash
plan "Node.js + Express + PostgreSQL + React"
plan "Python + FastAPI + MongoDB + Vue.js"
plan "Go + Gin + Redis + Svelte"
```

**What It Does**:
1. Designs system architecture
2. Defines technology stack
3. Creates database schema
4. Designs API contracts
5. Plans deployment strategy

**Output**: `specs/[feature-name]/PLAN.md`

---

### `tasks`

Generate task breakdown with parallel optimization.

**Syntax**:
```bash
tasks
```

**What It Does**:
1. Identifies all implementation tasks
2. Marks tasks that can run in parallel
3. Estimates effort for each task
4. Creates dependency graph
5. Optimizes for parallel execution

**Output**: `specs/[feature-name]/tasks.md`

**Example Output**:
```markdown
Track A: Backend (parallel)
- [ ] Database migrations (2h)
- [ ] API endpoints (4h)
- [ ] Business logic (3h)

Track B: Frontend (parallel)
- [ ] UI components (3h)
- [ ] State management (2h)
- [ ] API integration (2h)

Track C: Integration (sequential)
- [ ] Connect frontend to backend (1h)
- [ ] End-to-end testing (2h)
```

---

## Execution Commands

### `parallel`

Execute multiple agents/tracks simultaneously.

**Syntax**:
```bash
parallel
```

**What It Does**:
Enables parallel execution of independent tasks across all tracks.

**Example**:
```bash
/s:implement
parallel  # Activates parallel mode
status    # Shows parallel progress
```

---

### `status`

Report current progress across all agents and tracks.

**Syntax**:
```bash
status
```

**Output**:
```
Implementation Progress: 87%

Track A: Backend ████████████████████ 100% (5/5 complete)
Track B: Frontend ███████████████████░ 95% (4/5 complete)
Track C: Integration ████████████████████ 100% (3/3 complete)
Track D: Testing ██████████████████░░ 90% (3/4 complete)
Track E: DevOps ████████████████████ 100% (4/4 complete)

Current: QA Engineer running integration tests
Blocked: None
Next: Final review and PR creation
```

---

### `checkpoint [name]`

Save current state for recovery.

**Syntax**:
```bash
checkpoint "[checkpoint name]"
```

**Examples**:
```bash
checkpoint "after-database-setup"
checkpoint "implementation-complete"
checkpoint "before-refactoring"
```

**What It Does**:
1. Saves current implementation state
2. Creates recovery point
3. Enables experimentation without risk

**Storage**: `.claude/state/checkpoints/[name].json`

---

### `/s:resume [checkpoint]`

Resume from a saved checkpoint.

**Syntax**:
```bash
/s:resume "[checkpoint name]"
```

**Example**:
```bash
# Experiment with refactoring
checkpoint "before-refactoring"
/s:refactor "api-layer"

# Didn't work out, restore
/s:resume "before-refactoring"
```

---

### `review`

Multi-agent code quality and security analysis.

**Syntax**:
```bash
review
```

**What It Does**:
1. **Architect**: Reviews architecture and scalability
2. **Software Engineer**: Checks code quality
3. **Security Engineer**: Audits security vulnerabilities
4. **QA Engineer**: Validates test coverage
5. **Platform Engineer**: Reviews DevOps configuration

**Output**:
```
Review Complete:

✓ Architecture: Follows design patterns, scalable
⚠️ Code Quality: Consider extracting helper functions
✓ Security: No vulnerabilities detected
✓ Testing: 94% coverage, all critical paths tested
✓ DevOps: CI/CD properly configured

Overall: 4 passed, 1 warning
Ready to ship: Yes
```

---

### `ship`

Prepare for production deployment.

**Syntax**:
```bash
ship
```

**What It Does**:
1. Final validation (tests, security, performance)
2. Intelligent git commit with comprehensive message
3. Creates PR with full description and context
4. Includes architecture diagrams and documentation
5. Adds deployment instructions

**Example**:
```bash
# After implementation and review
review
ship  # Creates PR automatically
```

---

## Agent Delegation

Directly invoke specific agents for targeted tasks.

### Role Archetypes

#### Chief
```bash
"Chief: Assess complexity and route this work"
"Chief: Orchestrate implementation of real-time chat"
"Chief: Identify bottlenecks in current workflow"
```

#### Analyst
```bash
"Analyst: Clarify requirements for user dashboard"
"Analyst: Research authentication solutions"
"Analyst: Prioritize features for MVP"
```

#### Architect
```bash
"Architect: Design microservices architecture"
"Architect: Review current system design"
"Architect: Evaluate technology options for real-time sync"
```

#### Software Engineer
```bash
"Software Engineer: Implement payment API"
"Software Engineer: Add error handling to user service"
"Software Engineer: Optimize database queries"
```

#### Platform Engineer
```bash
"Platform Engineer: Set up CI/CD pipeline"
"Platform Engineer: Configure Kubernetes cluster"
"Platform Engineer: Set up monitoring with Prometheus"
```

#### Designer
```bash
"Designer: Create dashboard interface"
"Designer: Improve accessibility of forms"
"Designer: Design mobile-first navigation"
```

#### QA Engineer
```bash
"QA Engineer: Create comprehensive test suite"
"QA Engineer: Generate E2E tests for checkout flow"
"QA Engineer: Run performance tests"
```

#### Security Engineer
```bash
"Security Engineer: Audit authentication system"
"Security Engineer: Fix SQL injection vulnerability"
"Security Engineer: Implement rate limiting"
```

#### Mobile Engineer
```bash
"Mobile Engineer: Build React Native app"
"Mobile Engineer: Optimize mobile performance"
"Mobile Engineer: Deploy to App Store"
```

#### ML Engineer
```bash
"ML Engineer: Deploy recommendation model"
"ML Engineer: Optimize prompt for code generation"
"ML Engineer: Monitor model performance"
```

#### Meta Agent
```bash
"Meta Agent: Optimize agent collaboration"
"Meta Agent: Generate new specialized agent for blockchain"
"Meta Agent: Analyze agent performance metrics"
```

### Specialized Subagents

#### Opus Planner
```bash
"Opus Planner: Create comprehensive plan for microservices migration"
"Opus Planner: Design complex distributed system architecture"
```

**When to Use**: Complexity score > 8, high ambiguity, architectural decisions

#### Config Maintainer
```bash
"Config Maintainer: Update agent configuration"
"Config Maintainer: Offload artifacts to disk"
"Config Maintainer: Optimize context usage"
```

#### Unity Builder
```bash
"Unity Builder: Create 3D character controller"
"Unity Builder: Implement physics-based movement"
"Unity Builder: Generate Unity CI/CD pipeline"
```

#### Researcher
```bash
"Researcher: Compare authentication libraries"
"Researcher: Analyze competitor solutions"
"Researcher: Research best practices for API versioning"
```

#### Life-Ops
```bash
"Life-Ops: Triage my inbox"
"Life-Ops: Show today's agenda"
"Life-Ops: Extract tasks from emails"
```

---

## GitHub Copilot Commands

Full access to GitHub Copilot CLI for AI-powered development.

### `gh copilot suggest`

Generate any code, configuration, or script.

**Syntax**:
```bash
gh copilot suggest "[request]"
```

**Examples**:
```bash
gh copilot suggest "Express.js authentication API with JWT"
gh copilot suggest "React component for user profile with hooks"
gh copilot suggest "GitHub Actions workflow for Node.js CI/CD"
gh copilot suggest "Dockerfile for production Node.js app"
```

---

### `gh copilot explain`

Explain code, errors, or concepts.

**Syntax**:
```bash
gh copilot explain "[code or error]"
```

**Examples**:
```bash
gh copilot explain "$(cat src/api/users.js)"
gh copilot explain "TypeError: Cannot read property 'map' of undefined"
gh copilot explain "What is the difference between JWT and OAuth?"
```

---

### GitHub Operations

```bash
# Auto-generate PR
gh pr create --fill

# Create issue with AI description
gh issue create --title "Bug" --body "$(gh copilot suggest 'issue description for login failure')"

# Review PR with AI
gh pr review 123 --comment --body "$(gh copilot suggest 'review feedback')"

# Generate release notes
gh release create v1.0.0 --notes "$(gh copilot suggest 'release notes for v1.0.0')"
```

---

## Command Aliases

For convenience, these aliases are available:

```bash
specify  → /s:specify
implement → /s:implement
refactor → /s:refactor
analyze → /s:analyze
```

---

## Tips & Best Practices

### 1. Chain Commands
```bash
/s:specify "feature" && clarify && plan "tech stack" && tasks && /s:implement
```

### 2. Use Checkpoints Liberally
```bash
checkpoint "after-each-phase"
```

### 3. Monitor Progress Frequently
```bash
status
```

### 4. Review Before Shipping
```bash
review && ship
```

### 5. Leverage Agent Specialization
Use the right agent for the right task for optimal results.

---

For more examples, see [examples/workflows/](../../examples/workflows/)