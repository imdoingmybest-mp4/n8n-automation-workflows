# n8n-automation-workflows
Self-hosted content automation platform utilizing Docker, n8n, REST APIs, OAuth 2.0, JavaScript, and AI-powered media processing.
# Self-Hosted Content Automation Platform

## Overview

A self-hosted automation platform designed to streamline digital content production, video processing, metadata generation, and scheduled publishing across multiple YouTube channels.

Built using n8n, Docker, custom scripts, REST APIs, and AI integrations, the platform reduces repetitive manual tasks through automated content management pipelines.

The system operates on a dedicated physical machine within a privately managed homelab environment.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Docker | Application containerization |
| Windows 11 | Host operating system |
| JavaScript | Data transformation and workflow logic |
| REST APIs | Communication with host-side services |
| YouTube Data API | Automated video publishing |
| OAuth 2.0 | API authentication and authorization |
| Anthropic Claude API | AI-powered metadata generation |
| Cron | Scheduled workflow execution |
| GitHub | Version control and documentation |

## Key Features

- Automated long-form and short-form video publishing
- AI-generated video descriptions and metadata
- Scheduled workflow execution using cron expressions
- Communication between containerized applications and host-side services
- Automated file retrieval and archiving
- JSON parsing and data transformation
- Time zone-aware publishing schedules
- Credential management through n8n

## System Architecture

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[n8n Workflow Engine]

    B --> C[Local Processing API]
    B --> D[Anthropic Claude API]

    D --> E[JavaScript Metadata Processing]
    E --> C

    C --> F[Local Media Storage]
    F --> G[Read Media Files]
    G --> H[YouTube Data API]
    I[OAuth 2.0 Credentials] -.-> H

    H --> J[Scheduled Publishing]
    H --> K[File Archiving]
```

The platform runs within a Docker environment on a dedicated Windows host. n8n orchestrates scheduled tasks, communicates with local processing services through HTTP requests, retrieves generated media files, and publishes content through the YouTube Data API.

The underlying homelab infrastructure includes a dedicated firewall, managed network switch, virtualization server, and network-attached storage.

## Workflow Inventory

### Long-Form Content Automation

**File:** `beat-longform.json`

- Scheduled workflow execution
- HTTP requests to local processing services
- Media file retrieval
- Automated YouTube uploads
- Scheduled video publishing

### Short-Form Content Automation

**File:** `beat-shorts.json`

- Daily scheduled execution
- Integration with local video processing services
- Automated media retrieval and publishing
- Post-upload file archiving
- Multiple publishing schedules

### AI-Powered Content Automation

**File:** `candle-shorts.json`

- Anthropic Claude API integration
- AI-generated video descriptions
- JavaScript-based JSON parsing
- Dynamic filename generation
- HTTP-based video processing
- Automated title and metadata preparation
- Scheduled YouTube publishing

## Security Considerations

- API authentication through n8n's credential management system
- OAuth 2.0 authentication for YouTube API access
- Removal of credential references from public workflow exports
- Removal of instance-specific identifiers
- Anonymization of channel and business identities
- Workflows deactivated by default in distributed templates
- Local processing services accessed through Docker host networking

## Deployment Requirements

- Docker
- Self-hosted n8n instance
- YouTube Data API credentials
- Anthropic API credentials for AI-powered workflows
- Compatible host-side media processing services
- Configured Docker volume mappings

The exported workflows are provided for technical demonstration. Credentials, media assets, and supporting host-side applications must be configured separately before execution.

## Skills Demonstrated

- Infrastructure administration
- Workflow automation
- API integration
- Identity and access management fundamentals
- OAuth 2.0 authentication
- Containerized application deployment
- JavaScript scripting
- AI integration
- Data transformation
- Secure configuration management
- Technical documentation

## Project Status

Active — continuously maintained and improved as part of a personal automation and infrastructure homelab.

## Disclaimer

All workflows have been sanitized to protect credentials, private identifiers, and business identities. This repository is intended for educational and professional portfolio purposes.
## Automation Architecture


