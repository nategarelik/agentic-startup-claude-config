# Quick Start Guide

Get up and running with The Agentic Startup in 5 minutes.

## Your First Feature

Let's build a simple user authentication system to see The Agentic Startup in action.

### Step 1: Specify the Feature

```bash
/s:specify "user authentication with JWT tokens, email/password login, and secure password hashing"
```

**What happens:**
- The Analyst clarifies requirements
- The Architect designs the system
- Claude generates PRD, SDD, and PLAN documents
- The Chief assesses complexity and routes work

**Result**: Comprehensive specifications in `specs/user-authentication/`

### Step 2: Review and Clarify

Claude may ask clarification questions:
- "What database should we use?"
- "Do you need OAuth integration?"
- "What are the password requirements?"

Answer these to refine the specification.

### Step 3: Implement the Feature

```bash
/s:implement
```

**What happens:**
- The Chief orchestrates parallel execution
- Software Engineer builds the API
- Designer creates login UI
- QA Engineer writes tests
- Security Engineer audits security
- Platform Engineer sets up CI/CD

**Result**: Complete implementation with tests and documentation

### Step 4: Review and Ship

```bash
review
```

Multi-agent review of:
- Code quality
- Security vulnerabilities
- Test coverage
- Documentation completeness
- Performance considerations

When ready:
```bash
ship
```

Creates PR with comprehensive description and context.

## Essential Commands

### Specification Commands

```bash
# Generate comprehensive spec
/s:specify "feature description"

# Update existing spec
clarify

# Create technical plan
plan "Node.js + PostgreSQL"

# Generate task breakdown
tasks
```

### Implementation Commands

```bash
# Execute phase-by-phase
/s:implement

# Check progress
status

# Save recovery point
checkpoint "phase-name"

# Resume from checkpoint
/s:resume "phase-name"
```

### Quality Commands

```bash
# Improve code quality
/s:refactor "module-name"

# Multi-agent review
review

# Analyze system
/s:analyze "component-name"
```

### Execution Commands

```bash
# Parallel execution
parallel

# Prepare for deployment
ship
```

## Agent Delegation Patterns

### Direct Delegation

```bash
# Specific agent for specific task
"Architect: Design microservices architecture for e-commerce platform"

"Software Engineer: Implement payment processing with Stripe API"

"Security Engineer: Audit authentication endpoints for vulnerabilities"

"QA Engineer: Create comprehensive test suite with unit, integration, and E2E tests"
```

### Multi-Agent Collaboration

```bash
# Multiple agents working together
"Chief: Orchestrate the implementation of a real-time chat feature"

# Chief delegates to:
# - Software Engineer: WebSocket implementation
# - Designer: Chat UI components
# - Platform Engineer: Redis setup for pub/sub
# - QA Engineer: Real-time testing strategy
# - Security Engineer: Message encryption
```

### Specialized Subagents

```bash
# Complex planning
"Opus Planner: Create comprehensive plan for migrating monolith to microservices"

# Research
"Researcher: Analyze top 5 authentication libraries and recommend best fit"

# Unity development
"Unity Builder: Create 3D character controller with physics-based movement"

# Life operations
"Life-Ops: Triage my inbox and extract action items"
```

## Common Workflows

### Workflow 1: Feature Development

```bash
# 1. Specify
/s:specify "shopping cart with persistent storage and checkout flow"

# 2. Review spec and clarify
clarify

# 3. Implement with parallel execution
/s:implement

# 4. Review quality
review

# 5. Ship
ship
```

### Workflow 2: Bug Fix

```bash
# 1. Analyze the issue
/s:analyze "login failure on mobile browsers"

# 2. Get explanation
"Copilot Agent: Explain this error: $(cat logs/error.log)"

# 3. Implement fix
"Software Engineer: Fix CORS configuration for mobile browsers"

# 4. Test
"QA Engineer: Create test for mobile browser compatibility"

# 5. Ship
ship
```

### Workflow 3: Refactoring

```bash
# 1. Analyze current code
/s:analyze "database access layer"

# 2. Refactor incrementally
/s:refactor "database access layer"

# 3. Verify tests pass
"QA Engineer: Run full test suite"

# 4. Review changes
review
```

### Workflow 4: Research & Planning

```bash
# 1. Research solutions
"Researcher: Compare authentication solutions: Auth0, Firebase Auth, and custom JWT"

# 2. Architect the solution
"Architect: Design authentication architecture based on research findings"

# 3. Create implementation plan
plan "Auth0 integration"

# 4. Break down tasks
tasks
```

## Tips for Success

### 1. Be Specific in Specifications
- Good: "User authentication with JWT, bcrypt password hashing, refresh tokens, rate limiting, and email verification"
- Bad: "make login"

### 2. Use Parallel Execution
The Agentic Startup is optimized for parallel work. Let multiple agents work simultaneously:
```bash
parallel
```

### 3. Save Checkpoints Frequently
Create recovery points at major milestones:
```bash
checkpoint "after-database-migration"
checkpoint "before-refactoring"
checkpoint "pre-deployment"
```

### 4. Leverage Agent Specialization
Use the right agent for the right task:
- Complex architecture? → Architect
- Performance issues? → Platform Engineer
- Security audit? → Security Engineer
- Complex planning? → Opus Planner

### 5. Review Before Shipping
Always run multi-agent review:
```bash
review
```

### 6. Use GitHub Copilot for Everything
- Generate code: "Copilot Agent: Generate Express.js API with authentication"
- Explain errors: "Copilot Agent: Explain this error"
- Create tests: "Copilot Agent: Generate test suite"
- Write docs: "Copilot Agent: Generate API documentation"

## Example: Complete Feature in 10 Commands

```bash
# 1. Specify feature
/s:specify "real-time notification system with WebSocket, push notifications, and notification history"

# 2. Clarify any questions
clarify

# 3. Create technical plan
plan "Node.js + Socket.io + PostgreSQL + Redis"

# 4. Generate tasks
tasks

# 5. Implement with parallel execution
/s:implement

# 6. Check progress
status

# 7. Save checkpoint
checkpoint "implementation-complete"

# 8. Run review
review

# 9. Refactor if needed
/s:refactor "notification-service"

# 10. Ship to production
ship
```

## What's Next?

- Explore [Agent Archetypes](../agents/)
- Learn [Advanced Commands](../commands/COMMANDS.md)
- Study [Example Projects](../../examples/projects/)
- Join [Community Discussions](https://github.com/nategarelik/agentic-startup-claude-config/discussions)

## Need Help?

- Command not working? Check [Troubleshooting](INSTALLATION.md#troubleshooting)
- Want to customize? See [Configuration Guide](CONFIGURATION.md)
- Found a bug? Open an [Issue](https://github.com/nategarelik/agentic-startup-claude-config/issues)

---

Ship faster. Ship better. Ship with The Agentic Startup!