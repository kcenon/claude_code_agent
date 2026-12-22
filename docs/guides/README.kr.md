# Claude Code Agent 가이드

> Claude Code Agent 배포 및 운영을 위한 실용 가이드

## 사용 가능한 가이드

| 가이드                                 | 설명                                                    |
| -------------------------------------- | ------------------------------------------------------- |
| [배포 가이드](deployment.kr.md)        | 에이전트 설치, 구성 및 배포                             |
| [Deployment Guide](deployment.md)      | Install, configure, and deploy agents (English)         |
| [사용 시나리오](usage-scenarios.kr.md) | 모든 실행 환경 및 파이프라인 모드                       |
| [Usage Scenarios](usage-scenarios.md)  | All execution environments and pipeline modes (English) |

## 가이드 내용

### 배포 가이드

1. **사전 요구사항**
   - 시스템 요구사항
   - 필수 소프트웨어
   - 인증 설정 (API 키, 구독, 클라우드 제공자)

2. **설치 방법**
   - Claude Code CLI (npm)
   - Agent SDK (Python/TypeScript)
   - 소스에서 설치

3. **CLI 통합**
   - 커스텀 에이전트 추가
   - 에이전트 설정 옵션
   - CLI 플래그

4. **SDK 배포**
   - 기본 설정
   - 모듈로 패키징
   - PyPI를 통한 배포

5. **컨테이너 배포**
   - Dockerfile 예시
   - Docker Compose
   - Kubernetes 매니페스트

6. **CI/CD 통합**
   - GitHub Actions
   - GitLab CI
   - Jenkins 파이프라인

7. **프로덕션 고려사항**
   - 보안 모범 사례
   - 비용 관리
   - 로깅 및 모니터링
   - 헬스 체크

8. **문제 해결**
   - 일반적인 문제 및 해결책
   - 디버그 모드
   - 도움 받기

## 빠른 링크

- [레퍼런스 문서](../reference/README.kr.md)
- [관찰성 예제 프로젝트](../../examples/observability/README.md)
- [Reference Documentation](../reference/README.md)
- [Config Examples](../../examples/config/agents.yaml)

---

_[Claude Code Agent 문서](../README.md)의 일부_
