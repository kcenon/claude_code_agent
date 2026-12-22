# Claude Code Agent Guides

> Practical guides for deploying and operating Claude Code Agents

## Available Guides

| Guide                                           | Description                                                                  |
| ----------------------------------------------- | ---------------------------------------------------------------------------- |
| [Deployment Guide](deployment.md)               | Install, configure, and deploy agents                                        |
| [배포 가이드](deployment.kr.md)                 | 에이전트 설치, 구성 및 배포 (한글)                                           |
| [Agent Customization](agent-customization.md)   | Create and customize agents                                                  |
| [Enhancement Mode](enhancement-mode.md)         | Guide for enhancement pipeline mode                                          |
| [Testing Guide](testing.md)                     | Running and writing tests                                                    |
| [Artifact Manifests](artifact-manifests.md)     | Durable outputs, lineage, validation, and resume                             |
| [Verification Policy](verification-policy.md)   | Advisory and delivery profiles, verification states, and migration           |
| [Approval Policy](approval-policy.md)           | Approval modes, review and delivery boundaries, decision records, and resume |
| [Delivery Metrics](delivery-metrics.md)         | Attempt, stage, and run records, SDK usage, local export, and the report     |
| [Package Entry Points](package-entry-points.md) | Supported import paths, the deep-import alias, and the API surface baseline  |
| [Troubleshooting](troubleshooting.md)           | Diagnose and resolve common issues                                           |
| [Usage Scenarios](usage-scenarios.md)           | All execution environments and pipeline modes                                |
| [사용 시나리오](usage-scenarios.kr.md)          | 모든 실행 환경 및 파이프라인 모드 (한글)                                     |

## Guide Contents

### Deployment Guide

1. **Prerequisites**
   - System requirements
   - Required software
   - Authentication setup (API Key, Subscription, Cloud Providers)

2. **Installation Methods**
   - Claude Code CLI (npm)
   - Agent SDK (Python/TypeScript)
   - From source

3. **CLI Integration**
   - Adding custom agents
   - Agent configuration options
   - CLI flags

4. **SDK Deployment**
   - Basic setup
   - Packaging as module
   - Distribution via PyPI

5. **Container Deployment**
   - Dockerfile examples
   - Docker Compose
   - Kubernetes manifests

6. **CI/CD Integration**
   - GitHub Actions
   - GitLab CI
   - Jenkins Pipeline

7. **Production Considerations**
   - Security best practices
   - Cost management
   - Logging and monitoring
   - Health checks

8. **Troubleshooting**
   - Common issues and solutions
   - Debug mode
   - Getting help

### Troubleshooting Guide

1. **Quick Diagnostic Commands**
   - System status checks
   - Configuration validation
   - API connectivity tests

2. **Error Reference Guide**
   - API rate limit issues
   - Agent timeouts
   - Scratchpad corruption
   - Authentication failures

3. **Diagnostic Procedures**
   - Checking agent status
   - Inspecting scratchpad state
   - Viewing and analyzing logs

4. **Recovery Procedures**
   - Resume from failure
   - Reset specific stages
   - Manual intervention
   - Emergency recovery

5. **Performance Troubleshooting**
   - Pipeline optimization
   - Token usage reduction
   - Memory management

6. **Integration Issues**
   - GitHub integration
   - Agent-specific problems
   - Environment configuration

## Quick Links

- [Reference Documentation](../reference/README.md)
- [Observability Examples](../../examples/observability/README.md)
- [한글 레퍼런스](../reference/README.kr.md)
- [설정 예제](../../examples/config/agents.yaml)

---

_Part of [Claude Code Agent Documentation](../README.md)_
