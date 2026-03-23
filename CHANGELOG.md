# Changelog

All notable changes to `pi-superintel` will be documented in this file.

## [2.0.0] - 2026-03-23

### Added — Major Feature Release

#### API Integration (11 new capabilities)
- `rest-api-integration` — Full REST calls with Bearer, API Key, OAuth2, Basic, HMAC auth
- `graphql-operations` — Queries, mutations, subscriptions, introspection, federation
- `grpc-operations` — gRPC service calls, protobuf, streaming
- `webhook-management` — Webhook creation, validation, retry logic
- `openapi-swagger` — OpenAPI/Swagger spec parsing, generation, SDK generation
- `oauth2-flows` — Auth code, PKCE, client credentials, device flow
- `websocket-operations` — Real-time WebSocket connections
- `soap-xml-operations` — SOAP/WSDL enterprise web services
- `api-testing` — Contract testing, load testing, fuzzing
- `api-security-testing` — GraphQL injection, BOLA/IDOR, auth bypass
- `api-authentication` — All auth type flows

#### New Tools
- `superintel_call_api` — Execute any REST/GraphQL API with auto-type detection
- `superintel_automate_browser` — Automate any website via agent-browser or playwright

#### Browser & Automation (10 new capabilities)
- `playwright-automation` — playwright-cli integration with fallback
- `agent-browser-automation` — agent-browser CLI integration
- `e2e-testing`, `visual-regression-testing`, `web-performance-testing`
- `accessibility-testing`, `web-scraping-advanced`, `rpa-enterprise`
- `mitmproxy-analysis`, `mobile-web-automation`

#### Enterprise Apps (18 integrations)
- Salesforce, Jira, Confluence, Slack, GitHub, GitLab
- ServiceNow, Microsoft 365, Google Workspace
- Stripe, Twilio, SendGrid
- Active Directory/LDAP, SSO/SAML/OIDC
- SAP/NetSuite (ERP), HubSpot/Zoho (CRM), Datadog, PagerDuty

#### Messaging & Streaming
- Kafka, RabbitMQ, MQTT, Redis Pub/Sub, Celery

#### ML / AI / Data
- `llm-integration`, `vector-database`, `ml-operations`
- `data-engineering`, `data-visualization`, `statistical-analysis`

#### Advanced Security
- `osint-operations`, `threat-intelligence`, `cryptography-operations`
- `reverse-engineering`, `forensics`, `container-security`, `devsecops`

#### Advanced Infrastructure
- `service-mesh`, `chaos-engineering`, `ebpf-operations`
- `multi-cloud-operations`, `gitops-operations`, `secrets-management`
- `cost-optimization-cloud`, `cdn-edge-operations`

#### New Slash Commands
- `/si-call-api` — Quick API call from command line
- `/si-browse` — Quick browser automation
- `/si-diagnose` — System health check

#### Robustness
- Pre-flight checks (`checkPrerequisites`)
- Automatic fallbacks (`executeWithFallback`)
- Safe execution with retries (`safeExecute`)
- Direct AWS CLI fallback (`directAWSAnalysis`)
- AWS-specific error detection and guidance

---

## [1.0.0] - 2026-03-23

### Added — Initial Release

#### Core Capabilities (40+ domains)
- Task analysis, capability assessment, execution planning
- Self-extension: auto-install extensions, create skills, spawn agents
- AWS/Azure/GCP cloud operations
- Kubernetes, Docker, Terraform, Ansible
- Security testing, penetration testing, vulnerability assessment
- Database administration, CI/CD pipelines, monitoring setup
- Firewall, VPN, load balancer, DNS, SSL/TLS configuration
- Browser automation, RPA, temporal workflows
- Web research, email operations, multi-agent orchestration

#### Tools (8)
- `superintel_analyze`, `superintel_plan`, `superintel_execute`
- `superintel_research`, `superintel_status`
- `superintel_acquire_capability`, `superintel_create_skill`, `superintel_install_extension`

#### Commands (8)
- `/si-analyze`, `/si-plan`, `/si-execute`
- `/si-status`, `/si-capabilities`, `/si-research`, `/si-autopilot`
