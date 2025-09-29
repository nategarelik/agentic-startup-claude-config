# Example: Feature Development Workflow

Complete example of building a new feature using The Agentic Startup.

## Scenario

Build a real-time notification system with:
- WebSocket connections
- Push notifications
- Notification history
- Read/unread status
- Multiple notification types

## Workflow

### Phase 1: Specification (5-10 minutes)

#### Step 1: Initial Specification

```bash
/s:specify "real-time notification system with WebSocket connections, push notifications, notification history with pagination, read/unread status tracking, and support for multiple notification types (info, warning, error, success)"
```

**Claude activates:**
- **The Analyst**: Clarifies requirements
- **The Architect**: Designs system architecture
- **Generates**: PRD, SDD, PLAN documents

**Output:**
```
specs/notification-system/
├── PRD.md                 # Product requirements
├── SDD.md                 # Solution design
├── PLAN.md                # Implementation plan
├── data-model.md          # Database schema
└── contracts/
    └── api-spec.yaml      # API contracts
```

#### Step 2: Clarification

**Claude asks:**
1. "What database should we use for notification storage?"
2. "Do you need email notifications as well?"
3. "What's the expected notification volume per user?"
4. "Should notifications be persisted after being read?"

**You answer:**
```
1. Use PostgreSQL for persistence, Redis for real-time pub/sub
2. Yes, add email notifications for critical types
3. Expect ~50 notifications per user per day
4. Yes, keep for 30 days then archive
```

**Claude updates specs with clarifications**

#### Step 3: Review Specifications

```bash
# Review generated specs
cat specs/notification-system/PRD.md
cat specs/notification-system/PLAN.md
```

### Phase 2: Planning (2-5 minutes)

#### Step 4: Technical Stack Selection

```bash
plan "Node.js + Express + Socket.io + PostgreSQL + Redis + React + TypeScript"
```

**Claude updates:**
- Technology choices
- Architecture decisions
- Integration points
- Deployment strategy

#### Step 5: Task Breakdown

```bash
tasks
```

**Claude generates:**
```
specs/notification-system/tasks.md

Track A: Backend (parallel)
- [ ] Database schema and migrations
- [ ] Notification service API
- [ ] WebSocket server setup
- [ ] Redis pub/sub integration
- [ ] Email notification service

Track B: Frontend (parallel)
- [ ] Notification UI components
- [ ] WebSocket client connection
- [ ] Notification list with pagination
- [ ] Toast notifications
- [ ] Settings page

Track C: Integration (sequential)
- [ ] Connect frontend to WebSocket
- [ ] Implement notification polling fallback
- [ ] Add email trigger events

Track D: Testing (parallel)
- [ ] Unit tests for notification service
- [ ] Integration tests for WebSocket
- [ ] E2E tests for notification flow
- [ ] Load testing for scalability

Track E: DevOps (parallel)
- [ ] Docker compose for local dev
- [ ] CI/CD pipeline
- [ ] Monitoring and alerting
- [ ] Documentation
```

### Phase 3: Implementation (30-60 minutes)

#### Step 6: Execute with Parallel Agents

```bash
/s:implement
```

**Claude orchestrates:**

**Track A: Backend (Software Engineer)**
```
✓ Creating database schema...
✓ Implementing notification service...
✓ Setting up WebSocket server...
✓ Integrating Redis pub/sub...
✓ Building email notification service...
```

**Track B: Frontend (Designer + Software Engineer)**
```
✓ Designing notification components...
✓ Implementing WebSocket client...
✓ Building notification list UI...
✓ Creating toast notification system...
✓ Building settings page...
```

**Track C: Integration (Software Engineer)**
```
✓ Connecting frontend to WebSocket...
✓ Implementing polling fallback...
✓ Adding email triggers...
```

**Track D: Testing (QA Engineer)**
```
✓ Writing unit tests...
✓ Creating integration tests...
✓ Building E2E test suite...
✓ Implementing load tests...
```

**Track E: DevOps (Platform Engineer)**
```
✓ Creating docker-compose.yml...
✓ Setting up GitHub Actions workflow...
✓ Configuring monitoring...
✓ Writing deployment docs...
```

#### Step 7: Monitor Progress

```bash
status
```

**Output:**
```
Implementation Progress: 87%

Track A: Backend ████████████████████ 100% (5/5 complete)
Track B: Frontend ███████████████████░ 95% (4/5 complete)
Track C: Integration ████████████████████ 100% (3/3 complete)
Track D: Testing ██████████████████░░ 90% (3/4 complete)
Track E: DevOps ████████████████████ 100% (4/4 complete)

Current: QA Engineer running load tests
Blocked: None
Next: Final review and PR creation
```

#### Step 8: Save Checkpoint

```bash
checkpoint "implementation-complete"
```

**Saved:** `.claude/state/checkpoints/implementation-complete.json`

### Phase 4: Quality Assurance (10-15 minutes)

#### Step 9: Multi-Agent Review

```bash
review
```

**Claude performs:**

**Architect Review:**
- ✓ Architecture follows design patterns
- ✓ Scalability considerations met
- ⚠️ Consider connection pooling for WebSocket

**Software Engineer Review:**
- ✓ Code quality high
- ✓ Error handling comprehensive
- ✓ Performance optimized

**Security Engineer Review:**
- ✓ No SQL injection vulnerabilities
- ✓ WebSocket connections authenticated
- ✓ Rate limiting implemented
- ⚠️ Add CSRF protection for email triggers

**QA Engineer Review:**
- ✓ 92% test coverage
- ✓ All critical paths tested
- ✓ Load tests passing
- ℹ️ Consider adding more edge case tests

**Platform Engineer Review:**
- ✓ Docker configuration correct
- ✓ CI/CD pipeline complete
- ✓ Monitoring in place
- ✓ Documentation comprehensive

#### Step 10: Address Warnings

```bash
"Security Engineer: Add CSRF protection for email notification triggers"
"Architect: Implement connection pooling for WebSocket connections"
```

**Claude implements fixes:**
```
✓ Added CSRF token validation
✓ Implemented WebSocket connection pooling
✓ Updated tests
✓ Documentation updated
```

#### Step 11: Final Validation

```bash
"QA Engineer: Run full test suite"
```

**Output:**
```
Test Results: ✓ 287 passed, 0 failed
Coverage: 94%
Performance: ✓ All benchmarks passed
Security: ✓ No vulnerabilities detected
```

### Phase 5: Refinement (Optional)

#### Step 12: Refactor if Needed

```bash
/s:refactor "notification-service"
```

**Claude improves:**
- Code readability
- Performance optimizations
- Type safety
- Documentation

### Phase 6: Deployment Preparation (5 minutes)

#### Step 13: Prepare for Deployment

```bash
ship
```

**Claude executes:**

1. **Final validation**
   - All tests passing
   - No security issues
   - Documentation complete
   - Performance benchmarks met

2. **Git operations**
   ```bash
   git add .
   git commit -m "Add: Real-time notification system with WebSocket, push notifications, and email integration

   Features:
   - WebSocket server for real-time notifications
   - Push notification support
   - Notification history with pagination
   - Read/unread status tracking
   - Multiple notification types
   - Email notifications for critical alerts
   - Redis pub/sub for scalability
   - Comprehensive test coverage (94%)
   - Load tested for 10k concurrent connections

   Technical:
   - Node.js + Express + Socket.io
   - PostgreSQL + Redis
   - React + TypeScript frontend
   - Docker compose for local dev
   - CI/CD pipeline with GitHub Actions
   - Monitoring with Prometheus + Grafana

   🤖 Generated with Claude Code

   Co-Authored-By: Claude <noreply@anthropic.com>"
   ```

3. **Create PR**
   ```bash
   gh pr create --title "Add: Real-time notification system" --body "$(cat PR_DESCRIPTION.md)"
   ```

**PR includes:**
- Comprehensive description
- Architecture diagrams
- API documentation
- Testing evidence
- Performance benchmarks
- Deployment instructions

### Result

**Time breakdown:**
- Specification: 7 minutes
- Planning: 3 minutes
- Implementation: 45 minutes (parallel execution)
- Quality assurance: 12 minutes
- Deployment prep: 5 minutes
- **Total: 72 minutes**

**Deliverables:**
- ✓ Complete notification system
- ✓ 94% test coverage
- ✓ Production-ready code
- ✓ Comprehensive documentation
- ✓ CI/CD pipeline configured
- ✓ Monitoring in place
- ✓ Security audited
- ✓ Performance tested

**Success metrics:**
- Supports 10k concurrent WebSocket connections
- < 50ms notification delivery time
- 99.9% uptime target
- Zero critical security issues
- Fully documented

## Key Takeaways

1. **Specification first**: Comprehensive specs save time during implementation
2. **Parallel execution**: 6 tracks running simultaneously = 3-4x faster
3. **Continuous validation**: Phase gates catch issues early
4. **Multi-agent review**: Multiple perspectives ensure quality
5. **Checkpoints**: Enable recovery and experimentation
6. **Ship with confidence**: Automated testing and validation

## Try It Yourself

Use this exact workflow for your next feature:

```bash
# 1. Specify
/s:specify "your feature description"

# 2. Clarify
# Answer questions

# 3. Plan
plan "your tech stack"

# 4. Tasks
tasks

# 5. Implement
/s:implement

# 6. Monitor
status

# 7. Checkpoint
checkpoint "implementation-complete"

# 8. Review
review

# 9. Refactor (if needed)
/s:refactor "component-name"

# 10. Ship
ship
```

---

Ship faster. Ship better. Ship with The Agentic Startup!