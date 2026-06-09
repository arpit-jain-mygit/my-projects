# Data Collection Platform Requirements - Structured Finance, USPF, Corp and Governance

## User Types

### Data User Level 1

- Enters the data either manually or reviews extracted data.

### Data User Level 2

- Can perform all activities of Level 1.
- Reviews and approves data entered by Level 1 users.

## 0. Configuration

### 0.1 Template Management

- Template definitions
- Template versioning
- Template lifecycle management

### 0.2 Taxonomy Management

- Taxonomy mappings
- External-to-internal field mappings
- Canonical model mappings

### 0.3 Dissemination Configuration

- Destination systems
- Delivery schedules
- Delivery formats

### 0.4 Additional Configurations (To Be Evaluated)

- Source configurations
- Validation rule configurations
- Workflow configurations
- Security configurations
- Notification configurations
- Retention configurations
- AI extraction configurations

## 1. Sourcing

### 1.1 Source Channels

- File System
- Delta Sharing
- Databases
- Mail Inbox
- S3 Buckets
- REST APIs (RDR)
- Outlook Mailbox
- Other Enterprise Sources

### 1.2 Source File Types

- CSV
- Excel
- PDF

### 1.3 Sourcing Requirements

- Connector framework
- Routing capabilities
- Source authentication
- Scheduling
- Polling mechanisms
- Metadata extraction
- Deduplication
- Security scanning

### Technology Considerations

- Apache Camel connectors
- Spring Boot Scheduler
- Kubernetes Leasing for distributed scheduling

## 2. Security Scanning

- Malware scanning
- Virus scanning
- File validation
- File integrity checks
- Content inspection
- Security audit logging

## 3. Tagging and Mapping

### Internal Data Tagging

- Tag source data to internal formats
- Canonical model mapping
- Taxonomy mapping
- Entity mapping

### Supporting Technologies

- ElasticSearch
- Soniq dataset integration
- Metadata extraction engines

## 4. Work Assignment

### Assigned To

- Data User Level 1
- Manual data entry
- Review extracted data
- Data corrections

## 5. Raw Data Ingestion (Raw Zone)

Following Medallion Architecture principles.

### 5.1 Manual Ingestion

- Manual uploads
- Manual entry

### 5.2 Automated Extraction

#### Extraction Solutions

- SparkAir
- Cognaize
- Deepmine

### 5.3 Annotation Support

- Manual annotations
- AI-assisted annotations

### 5.4 Extraction Mapping

- Extraction-to-taxonomy mapping
- Confidence scoring
- Validation support

## 6. Rules and Transformations

### Validation Rules

- UI validations
- Backend validations
- Rules engine validations

### Transformations

- Canonical transformations
- Business rule transformations
- Data normalization

## 7. Review of Captured Data

### Review Workflow

- Review extracted data
- Approve/reject data
- Data correction workflows
- Audit trail maintenance

## 8. Dissemination

### Distribution

- Internal consumers
- External consumers
- APIs
- Data feeds
- Reports

### Dissemination Controls

- Scheduling
- Routing
- Access control
- Delivery monitoring

## Data Storage

### PostgreSQL

Used for metadata storage:

- Templates
- Taxonomy mappings
- Dissemination configurations
- Workflow metadata
- Audit metadata

### MongoDB

Used for storing:

- Collected financial data
- Semi-structured extracted content
- Document metadata

## Workflow Architecture

### High-Level Flow

```text
Source
   ↓
Security Scan
   ↓
Metadata Extraction
   ↓
Deduplication
   ↓
Workflow Service
   ↓
Tagging
   ↓
Extraction Service
   ↓
Rules & Transformations
   ↓
Review
   ↓
Dissemination
```

### Workflow Orchestration

#### Options

- Apache Camunda
- S&P Orchestrate8 APIs
- Temporal
- Custom Orchestration Engine

#### Patterns

- Saga Pattern
- Orchestration-based workflows
- Choreography-based workflows

## Event Processing

### Kafka Usage

- Metadata events
- Document processing events
- Workflow events
- Review events
- Dissemination events

## AI / GenAI Capabilities

### AI Readiness

- AI-ready datasets
- Canonical data model
- Data lineage support

### Confidence Scoring

- Extraction confidence
- Validation confidence
- Review prioritization

### Agentic Workflows

- AI-driven processing workflows
- Automated decision support

### GenAI Use Cases

#### RVT

- Read handbook rule sheets
- Generate formulas automatically
- Rule recommendation engine

## Data Quality (DQ)

Applicable at every stage:

### Sourcing

- File quality
- Metadata completeness

### Extraction

- Extraction confidence
- Missing values

### Transformation

- Rule validation
- Schema validation

### Review

- Approval checks

### Dissemination

- Delivery validation

## Architecture Technologies

### UI Layer

- Angular

### Service Layer

- Spring Boot Microservices

### Processing Layer

- Apache Spark

### Integration Layer

- Apache Camel

### Workflow Layer

- Camunda / Temporal / Orchestrator

### Messaging Layer

- Kafka

### Data Layer

- PostgreSQL
- MongoDB

### Search Layer

- ElasticSearch

### Container Platform

- Docker
- Kubernetes

### CI/CD

- Azure DevOps
- Continuous Integration (CI)
- Continuous Delivery (CD)
- Continuous Testing (CT)

### Observability
