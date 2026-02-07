# Phase V - Advanced Cloud Deployment Specification

## 1. Project Context
- **Phase**: V - Advanced Cloud Deployment
- **Prerequisites**: Phase IV completed (Minikube deployment working)
- **Target Platform**: Azure AKS / Google GKE / Oracle OKE
- **Timeline**: 4-6 weeks

## 2. Advanced Features Requirements

### 2.1 Recurring Tasks
- **User Story**: As a user, I want to create recurring tasks (daily/weekly/monthly)
- **Acceptance Criteria**:
  - [ ] Support recurring patterns: daily, weekly (specific days), monthly (specific date)
  - [ ] When recurring task is completed, next occurrence auto-creates
  - [ ] Event published to `task-events` topic on completion
  - [ ] Recurring service consumes event and spawns next task
  - [ ] User can disable/modify recurrence pattern
- **Business Rules**:
  - Next task spawns only after current is marked complete
  - Recurrence data stored in `recurrence_config` JSON field
  - Maximum 100 future occurrences allowed
- **Data Model**:
```python
  recurrence_config: Optional[dict] = {
    "enabled": true,
    "pattern": "weekly",  # daily|weekly|monthly
    "days": [1, 3, 5],    # For weekly: Monday=1, Sunday=7
    "date": 15,           # For monthly: day of month
    "time": "09:00"       # Time to create next task
  }
```

### 2.2 Due Dates & Reminders
- **User Story**: As a user, I want due dates and reminders for my tasks
- **Acceptance Criteria**:
  - [ ] Store due_date as timezone-aware datetime (ISO 8601)
  - [ ] When task with due_date created, schedule reminder via Dapr Jobs API
  - [ ] Reminder triggers 24h before due date
  - [ ] Notification service receives reminder event
  - [ ] User receives notification (email/push - Phase V scope: just event publishing)
- **Technical Requirements**:
  - Use Dapr Jobs API (NOT cron polling)
  - Reminder job scheduled at: `due_date - 24 hours`
  - Job callback endpoint: `POST /api/jobs/trigger`
  - Event published to `reminders` topic
- **Data Model**:
```python
  due_date: Optional[datetime]  # Timezone-aware
  reminder_scheduled: bool = False
  reminder_job_id: Optional[str]  # Dapr job ID
```

### 2.3 Priorities
- **User Story**: As a user, I want to prioritize my tasks
- **Acceptance Criteria**:
  - [ ] Three priority levels: High, Medium, Low
  - [ ] Default priority: Medium
  - [ ] Filter tasks by priority
  - [ ] Sort tasks by priority
  - [ ] Visual indicators in UI (colors/icons)
- **Data Model**:
```python
  priority: str = "medium"  # high|medium|low
```

### 2.4 Tags
- **User Story**: As a user, I want to organize tasks with tags
- **Acceptance Criteria**:
  - [ ] Add multiple tags to a task
  - [ ] Filter tasks by tag(s)
  - [ ] Auto-suggest existing tags
  - [ ] Max 10 tags per task
  - [ ] Tag names: 2-20 characters, alphanumeric + dash
- **Data Model**:
```python
  # New table: task_tags
  task_id: int (FK)
  tag: str  # e.g., "urgent", "work", "personal"
```

### 2.5 Search & Filtering
- **User Story**: As a user, I want to search and filter my tasks
- **Acceptance Criteria**:
  - [ ] Full-text search on title + description
  - [ ] Filter by: status, priority, tags, due date range
  - [ ] Sort by: created_at, updated_at, due_date, priority
  - [ ] Combine multiple filters (AND logic)
  - [ ] Search results paginated (20 per page)
- **API Endpoints**:
```
  GET /api/{user_id}/tasks?search=grocery&priority=high&tags=urgent,work&sort=due_date
```

## 3. Event-Driven Architecture

### 3.1 Kafka Topics
| Topic | Producer | Consumer | Retention |
|-------|----------|----------|-----------|
| `task-events` | Chat API (all CRUD) | Recurring Service, Audit Service | 7 days |
| `reminders` | Chat API (due date set) | Notification Service | 30 days |
| `task-updates` | Chat API (any update) | WebSocket Service | 1 day |

### 3.2 Event Schemas

**Task Event Schema**:
```json
{
  "event_id": "uuid",
  "event_type": "created|updated|completed|deleted",
  "task_id": 123,
  "user_id": "user-abc",
  "task_data": {
    "title": "...",
    "description": "...",
    "priority": "high",
    "due_date": "2025-01-20T10:00:00Z",
    "recurrence_config": {...}
  },
  "timestamp": "2025-01-15T08:30:00Z"
}
```

**Reminder Event Schema**:
```json
{
  "event_id": "uuid",
  "task_id": 123,
  "user_id": "user-abc",
  "title": "Buy groceries",
  "due_at": "2025-01-20T10:00:00Z",
  "remind_at": "2025-01-19T10:00:00Z",
  "timestamp": "2025-01-15T08:30:00Z"
}
```

### 3.3 New Microservices

**Recurring Task Service**:
- Consumes: `task-events` (filter: event_type=completed, recurrence_config.enabled=true)
- Produces: Creates new task via Chat API or directly to DB
- Logic: Parse recurrence pattern, calculate next due date, create task

**Notification Service**:
- Consumes: `reminders` topic
- Produces: Notification events (email/push - out of scope, just log for Phase V)
- Logic: Receive reminder event, format notification, send to user

**Audit Service** (Optional):
- Consumes: `task-events` (all events)
- Produces: Nothing
- Logic: Store complete audit trail in separate table

## 4. Dapr Integration Requirements

### 4.1 Dapr Components Needed
- [x] Pub/Sub (Kafka)
- [x] State Store (PostgreSQL)
- [x] Jobs API (Reminders)
- [x] Secrets Store (Kubernetes Secrets)
- [x] Service Invocation (Frontend ↔ Backend)

### 4.2 Dapr Sidecar Configuration
All pods must have Dapr annotations:
```yaml
annotations:
  dapr.io/enabled: "true"
  dapr.io/app-id: "[service-name]"
  dapr.io/app-port: "[port]"
  dapr.io/config: "dapr-config"
```

### 4.3 Application Code Changes
- Replace kafka-python with Dapr Pub/Sub HTTP API
- Replace direct DB calls with Dapr State API (optional for conversation state)
- Use Dapr Jobs API for reminder scheduling
- Access secrets via Dapr Secrets API

## 5. Kubernetes Deployment Requirements

### 5.1 Local Deployment (Minikube)
- [x] Deploy Kafka via Strimzi operator
- [x] Deploy Dapr control plane
- [x] Deploy all microservices with Dapr sidecars
- [x] Test complete workflow locally

### 5.2 Cloud Deployment (AKS/GKE/OKE)
**Infrastructure**:
- Kubernetes cluster: 3 nodes minimum
- Node size: 4 vCPU, 16GB RAM per node
- Kafka: Strimzi operator OR Redpanda Cloud
- Database: Neon Serverless PostgreSQL (external)
- Ingress: Nginx Ingress Controller
- TLS: Let's Encrypt via cert-manager

**Services to Deploy**:
1. Frontend (Next.js) - 3 replicas
2. Backend (FastAPI) - 3 replicas, HPA enabled
3. Recurring Task Service - 2 replicas
4. Notification Service - 2 replicas
5. Audit Service (optional) - 1 replica

**Scaling Rules**:
- Backend HPA: min=3, max=10, CPU threshold=70%
- Frontend: fixed 3 replicas
- Services: fixed 2 replicas each

### 5.3 Resource Allocation
| Service | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|-------------|-----------|----------------|--------------|
| Frontend | 250m | 500m | 256Mi | 512Mi |
| Backend | 500m | 1000m | 512Mi | 1Gi |
| Recurring Service | 250m | 500m | 256Mi | 512Mi |
| Notification Service | 250m | 500m | 256Mi | 512Mi |
| Kafka Broker | 1000m | 2000m | 2Gi | 4Gi |

## 6. CI/CD Pipeline Requirements

### 6.1 GitHub Actions Workflow
Trigger: Push to `main` branch

**Steps**:
1. **Build & Test**
   - Run unit tests (pytest)
   - Lint code (ruff, black)
   - Build Docker images (multi-stage)

2. **Push Images**
   - Tag: `<registry>/todo-backend:${GITHUB_SHA}`
   - Tag: `<registry>/todo-backend:latest`
   - Push to Docker Hub / GHCR / ACR

3. **Deploy to Minikube (Test)**
   - Spin up Minikube in CI
   - Deploy via Helm
   - Run integration tests
   - Teardown

4. **Deploy to Cloud (Production)**
   - Update Helm values with new image tag
   - `helm upgrade --install todo-app ./helm-chart`
   - Wait for rollout completion
   - Run smoke tests

### 6.2 Rollback Strategy
- Helm keeps last 10 releases
- Rollback command: `helm rollback todo-app`
- Blue-green deployment preferred (requires additional load balancer config)

## 7. Monitoring & Observability

### 7.1 Metrics (Prometheus)
Expose metrics on `/metrics` endpoint:
- HTTP request count by endpoint
- HTTP request duration (histogram)
- Active connections
- Kafka consumer lag
- Task count by status/priority

### 7.2 Logging (Structured JSON)
All services log to stdout in JSON format:
```json
{
  "timestamp": "2025-01-15T08:30:00Z",
  "level": "INFO",
  "service": "backend",
  "trace_id": "abc123",
  "message": "Task created",
  "task_id": 123,
  "user_id": "user-abc"
}
```

### 7.3 Tracing (OpenTelemetry)
- Enable Dapr tracing (automatic)
- Export to Jaeger (optional for Phase V)

## 8. Security Requirements

### 8.1 Authentication
- JWT tokens required on all API endpoints
- Better Auth on frontend
- Token expiry: 7 days
- Refresh token: 30 days

### 8.2 Authorization
- User can only access their own tasks
- Service-to-service: mTLS via Dapr

### 8.3 Secrets Management
Store in Kubernetes Secrets:
- `DATABASE_URL`
- `OPENAI_API_KEY`
- `JWT_SECRET`
- `BETTER_AUTH_SECRET`

Access via Dapr Secrets API (never hardcode)

### 8.4 Network Policies
- Frontend can talk to: Backend
- Backend can talk to: Database, Kafka
- Services can talk to: Kafka
- Kafka isolated in `kafka` namespace

## 9. Database Schema Changes

### 9.1 New Fields in `tasks` Table
```sql
ALTER TABLE tasks ADD COLUMN priority VARCHAR(10) DEFAULT 'medium';
ALTER TABLE tasks ADD COLUMN due_date TIMESTAMP WITH TIME ZONE;
ALTER TABLE tasks ADD COLUMN recurrence_config JSONB;
ALTER TABLE tasks ADD COLUMN reminder_scheduled BOOLEAN DEFAULT FALSE;
ALTER TABLE tasks ADD COLUMN reminder_job_id VARCHAR(255);

CREATE INDEX idx_tasks_priority ON tasks(priority);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);
```

### 9.2 New Table: `task_tags`
```sql
CREATE TABLE task_tags (
  id SERIAL PRIMARY KEY,
  task_id INTEGER REFERENCES tasks(id) ON DELETE CASCADE,
  tag VARCHAR(50) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(task_id, tag)
);

CREATE INDEX idx_task_tags_tag ON task_tags(tag);
CREATE INDEX idx_task_tags_task_id ON task_tags(task_id);
```

### 9.3 New Table: `audit_log` (Optional)
```sql
CREATE TABLE audit_log (
  id SERIAL PRIMARY KEY,
  event_id UUID UNIQUE NOT NULL,
  event_type VARCHAR(50) NOT NULL,
  task_id INTEGER,
  user_id VARCHAR(255) NOT NULL,
  event_data JSONB,
  timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_log_user_id ON audit_log(user_id);
CREATE INDEX idx_audit_log_timestamp ON audit_log(timestamp);
```

## 10. Acceptance Criteria (Phase V Complete)

### 10.1 Feature Completeness
- [x] All Advanced features implemented (Recurring, Due Dates, Reminders)
- [x] All Intermediate features implemented (Priorities, Tags, Search, Filter, Sort)
- [x] Event-driven architecture with Kafka operational
- [x] Dapr integrated for Pub/Sub, State, Jobs, Secrets

### 10.2 Deployment Success
- [x] Application running on Minikube locally
- [x] Application deployed to Cloud (AKS/GKE/OKE)
- [x] All services healthy and responding
- [x] Kafka topics created with correct config
- [x] HPA scaling validated (load test)

### 10.3 Operational Readiness
- [x] CI/CD pipeline functional
- [x] Monitoring dashboards showing metrics
- [x] Logs aggregated and queryable
- [x] Rollback tested and documented
- [x] Documentation complete (README, deployment guide)

### 10.4 Performance Validation
- [x] API latency < 200ms (p95)
- [x] Support 1000 concurrent users (load test)
- [x] Kafka consumer lag < 100 messages
- [x] Zero downtime during rolling updates

## 11. Non-Functional Requirements

### 11.1 Scalability
- Horizontal scaling validated for backend
- Kafka handles 1000 events/sec
- Database connection pooling configured

### 11.2 Reliability
- Service uptime: 99.9% target
- Zero data loss on pod restarts
- Automatic retries for failed Kafka publishes

### 11.3 Maintainability
- All code follows Constitution standards
- Comprehensive inline comments
- API documentation (OpenAPI/Swagger)
- Deployment runbooks

## 12. Out of Scope (Future Phases)
- Email/SMS notification delivery (just event publishing)
- WebSocket real-time updates (just publish to topic)
- Advanced analytics/reporting
- Mobile app
- Team collaboration features

---

## Specification Validation Checklist
Before moving to `/plan`, verify:
- [x] All Advanced features specified with acceptance criteria
- [x] Event schemas defined for all Kafka topics
- [x] Dapr components identified
- [x] Database migrations planned
- [x] Cloud platform selected (AKS/GKE/OKE)
- [x] CI/CD pipeline stages outlined
- [x] Monitoring requirements clear
- [x] Security measures defined
- [x] Performance targets set

---

## Next Steps
After specification approval:
1. Run `/plan` to generate architecture plan
2. Run `/sp.tasks` to generate implementation tasks
3. Begin implementation following the defined architecture