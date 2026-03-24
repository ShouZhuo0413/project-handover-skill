# Project Handover Skill

> An AI Agent Skill that auto-generates structured handover documentation for Java projects — turning tribal knowledge into a searchable knowledge base.

Works with **Cursor / Claude Code** and other AI coding assistants that support Agent Skills.

## What It Does

Automatically analyzes a Java (Spring Boot + Maven + MyBatis) project and generates structured handover documentation across **5 modules**:

| Module | Output |
|--------|--------|
| **Architecture** | Module structure, tech stack, layering design, core dependencies, config center, upstream/downstream service diagrams |
| **API Docs** | REST APIs, Feign Clients, MQ Producers/Consumers, scheduled tasks — with request/response field expansion |
| **Database** | Table schemas, index design, core SQL analysis, sharding strategy, ER diagrams |
| **Business Flows** | Decision flowcharts + sequence diagrams (with error branches) for core flows, state machines, async message flows |
| **High Availability** | 6-dimension coverage assessment: idempotency, concurrency control, failure compensation, feature flags, degradation, rate limiting |

All diagrams use **Mermaid** syntax — renderable directly in Markdown.

## Use Cases

- **Onboarding**: Quickly understand a project you're taking over, without relying solely on verbal walkthroughs
- **Offboarding**: Automatically capture project knowledge before someone leaves the team
- **Project Review**: Periodically audit architecture, dependencies, and HA coverage
- **Code Audit**: Cross-validate code against design documents to catch inconsistencies

## Prerequisites

### Required

- **AI Coding Assistant**: Cursor (Agent Mode) or Claude Code
- **Target Project**: Java + Spring Boot + Maven + MyBatis/MyBatis-Plus

### Optional MCP Servers

The Skill works standalone, but connecting these MCP Servers enhances analysis:

| MCP Server | Purpose | Impact Without It |
|------------|---------|-------------------|
| **Maven-Decoder** | Deep analysis of internal dependency source code (class structure, method implementations) | Internal dependencies analyzed by naming and import inference only — no source code inspection |
| **Confluence** | Fetch design documents for cross-validation against code analysis | Cross-validation phase is skipped; core analysis is unaffected |

## Installation

### Cursor

Clone this repo into Cursor's Skills directory:

```bash
git clone https://github.com/<your-repo>/project-handover-skill.git \
  ~/.cursor/skills/project-handover-skill
```

### Claude Code

Clone this repo into Claude Code's Skills directory:

```bash
git clone https://github.com/<your-repo>/project-handover-skill.git \
  ~/.claude/skills/project-handover-skill
```

Once installed, the AI assistant will automatically detect the Skill.

## Usage

Trigger it with natural language in your AI assistant. Here are some examples:

### Full Analysis

```
Analyze this project and generate handover documentation
```

### Specific Modules

```
Only analyze architecture and database structure
```

```
I only care about business flows and high availability, skip the rest
```

### With Design Documents

```
Analyze this project, here's the Confluence design doc: https://wiki.example.com/pages/viewpage.action?pageId=12345
```

```
Generate handover docs, search Confluence for "order service" design documents
```

## Workflow

```
Phase 0: Initialization
    │  Locate project root, parse analysis scope
    ▼
Phase 1: Context Collection
    │  Scan pom.xml, package structure, config files
    │  Analyze internal dependencies (Maven-Decoder)
    │  Fetch design docs (Confluence, optional)
    ▼
Phase 1.5: User Confirmation ◀── Pauses here to confirm scope
    │
    ▼
Phase 2: Module Analysis
    │  Batch 1 (parallelizable): Architecture + API + Database
    │  Batch 2: Business Flows (depends on API & Database)
    │  Batch 3: High Availability (depends on Business Flows)
    ▼
Phase 3: Cross-Validation (if design docs available)
    │  Code vs. doc discrepancy detection → embedded into relevant sections
    ▼
Phase 4: Output Generation
       Write to project-handover/ directory
```

Phase 1.5 displays a project summary (file count, controller count, table count, etc.) and waits for your confirmation before proceeding — avoiding wasted effort on misscoped analysis.

## Output Structure

After analysis, a `project-handover/` folder is generated at the project root:

```
project-handover/
├── 00-overview.md           # Project overview (tech stack, capabilities, middleware, doc index)
├── 01-architecture.md       # Architecture (module structure, layering, dependencies, diagrams)
├── 02-api-docs.md           # API documentation (REST / Feign / MQ / scheduled tasks)
├── 03-database.md           # Database structure (schemas, indexes, SQL, ER diagrams)
├── 04-business-flow.md      # Business flows (flowcharts + sequence diagrams + state machines)
├── 05-high-availability.md  # High availability analysis (6-dimension coverage)
└── .cache/                  # Intermediate analysis files (can be ignored)
```

## Output Examples

### Project Overview (00-overview.md)

```markdown
## Tech Stack

| Dimension | Version |
|-----------|---------|
| Java | 11 |
| Spring Boot | 2.7.18 |
| Build Tool | Maven |
| ORM | MyBatis-Plus 3.5.3 |

## Core Business Capabilities

1. Order Creation: Receives upstream requests, creates transaction orders, pushes to downstream
2. Callback Handling: Receives downstream results, updates order status, notifies upstream
3. Reconciliation: Periodically scans failed orders for retry or manual intervention

## Middleware Dependencies

### ✅ Actively Used
| Middleware | Purpose |
|------------|---------|
| MySQL | Order data persistence, ShardingSphere sharding |
| Redis | Distributed locks, idempotency control |
| RocketMQ | Async message notifications |
```

### Business Flow (04-business-flow.md)

Generated Mermaid sequence diagrams include full conditional branching:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as OrderService
    participant DB as Database
    participant MQ as RocketMQ
    participant Ext as PaymentService

    C->>S: POST /api/v1/orders
    S->>DB: Query idempotency record
    DB-->>S: record

    alt Record exists with terminal status
        S-->>C: Return idempotent result
    else Record not found
        S->>DB: Insert order (INIT)
        S->>Ext: Call payment service
        alt Call succeeded
            S->>DB: Update status (SUCCESS)
            S->>MQ: Send success notification
            S-->>C: 200 OK
        else Call failed
            S->>DB: Update status (FAILED)
            S-->>C: 500 Error
        else Call timed out
            S->>DB: Mark for retry
            S-->>C: 202 Accepted
        end
    end
```

### HA Coverage Summary (05-high-availability.md)

```markdown
| Dimension | Status | Coverage | Key Risks |
|-----------|--------|----------|-----------|
| Idempotency | ✅ | 3/3 core endpoints | - |
| Concurrency Control | ✅ | 3/3 core operations | - |
| Failure Compensation | ⚠️ | 2/3 core flows | Callback flow has no compensation task |
| Feature Flags | ✅ | 2 Apollo switches | - |
| Degradation | ❌ | 0/2 external calls | Payment service call has no circuit breaker |
| Rate Limiting | ❌ | 0 endpoints | Core endpoints have no rate limiting |
```

### Cross-Validation Discrepancies (embedded in modules)

When Confluence design documents are available, discrepancies are embedded directly in the relevant sections:

```markdown
> ⚠️ **Design Doc Discrepancy**: The design document specifies that the response
> includes an `estimatedTime` field, but the code's Response DTO does not contain it.
> 📄 Source: Order Service Technical Design (pageId: 12345)
```

## Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `modules` | Modules to analyze (comma-separated): `architecture`, `api`, `database`, `flow`, `ha` | All 5 modules |
| `confluence_url` | Confluence design document page URL | None (skips cross-validation) |
| `confluence_keyword` | Confluence search keyword | None (skips cross-validation) |

Parameters are passed via natural language — no need to memorize the format. For example, "only look at architecture and APIs" automatically maps to `modules=architecture,api`.

## Project Structure

```
project-handover-skill/
├── SKILL.md                              # Main Skill file (workflow definition)
├── references/
│   ├── architecture-guide.md             # Architecture analysis guide
│   ├── api-docs-guide.md                 # API documentation analysis guide
│   ├── database-guide.md                 # Database structure analysis guide
│   ├── business-flow-guide.md            # Business flow analysis guide
│   ├── high-availability-guide.md        # High availability analysis guide
│   └── output-templates.md               # Output format templates
├── README.md                             # Documentation (Chinese)
├── README_EN.md                          # Documentation (English)
└── LICENSE                               # Apache License 2.0
```

## FAQ

**Q: How long does analysis take?**

Depends on project size. Small projects (<20 Java files) take about 5–10 minutes; medium projects (50–100 files) take about 15–30 minutes. You can speed things up by selecting specific modules.

**Q: Does it support Gradle projects?**

The current version is optimized for Maven projects (dependency analysis relies on `pom.xml`). Gradle projects may not get full dependency tree resolution, but layering, API, database, and other module analyses still work.

**Q: Can I use it without MCP Servers?**

Yes. Both Maven-Decoder and Confluence are optional enhancements. Without them, the Skill gracefully degrades: internal dependencies are inferred from naming conventions, and cross-validation is skipped. The core 5-module analysis is unaffected.

**Q: Does it support multi-module Maven projects?**

Yes. It automatically detects `<modules>` in the root POM and analyzes inter-module dependencies.

## License

[Apache License 2.0](LICENSE)
