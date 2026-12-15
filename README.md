# Synapse

> **2026-12-16 운영 인계** · Synapse AWS 운영을 최소 6개월간 중단합니다. 자동 재개 일정은 없습니다.
> [운영 인계서](https://github.com/team-project-final/synapse-gitops/blob/main/docs/superpowers/HANDOFF_2026-12-16.md)에서 시크릿 복구 기한과 재구축 순서를 확인하세요.
> [작업 기록](https://github.com/team-project-final/documents/blob/main/docs/project-management/reports/aws-pause-2026-12-16.md) · [장애 대응](https://github.com/team-project-final/synapse-gitops/blob/main/docs/runbooks/troubleshooting-infra.md#10-장기-중단-후-재구축) · [로컬 개발](https://github.com/team-project-final/synapse-shared/blob/main/README.md)

Synapse는 AWS EKS에 배포하도록 설계한 학습 플랫폼입니다. Flutter 프론트엔드, API Gateway,
4개 백엔드 도메인 서비스, 공유 라이브러리, GitOps 배포 매니페스트로 구성된 마이크로서비스 아키텍처입니다.

이 레포는 **엄브렐러(메타) 레포**로, 각 서비스/인프라 레포를 git submodule로 묶어둡니다.
한 번의 클론으로 전체 코드를 받아볼 수 있습니다.

## 아키텍처

```mermaid
flowchart TD
    FE["synapse-frontend<br/>(Flutter web/mobile)"] --> GW["synapse-gateway<br/>(API Gateway)"]
    GW --> PLAT["synapse-platform-svc<br/>auth/audit/billing/notification"]
    GW --> ENG["synapse-engagement-svc<br/>community/gamification"]
    GW --> KNOW["synapse-knowledge-svc<br/>note/graph/chunking"]
    GW --> LEARN["synapse-learning-svc<br/>card/srs (Java) + ai (Python)"]
    PLAT -.->|Avro 스키마·공통 라이브러리| SHARED["synapse-shared"]
    ENG -.-> SHARED
    KNOW -.-> SHARED
    LEARN -.-> SHARED
    GITOPS["synapse-gitops<br/>ArgoCD ApplicationSet + Kustomize"] ==>|EKS dev/staging/prod 배포| PLAT
    GITOPS ==> ENG
    GITOPS ==> KNOW
    GITOPS ==> LEARN
    GITOPS ==> GW
```

## 서비스 레포

| 레포 | 역할 | 주소 |
|---|---|---|
| synapse-gateway | API Gateway | https://github.com/team-project-final/synapse-gateway |
| synapse-frontend | Flutter 프론트엔드 (web/mobile) | https://github.com/team-project-final/synapse-frontend |
| synapse-platform-svc | 플랫폼 서비스 (auth/audit/billing/notification) | https://github.com/team-project-final/synapse-platform-svc |
| synapse-engagement-svc | 인게이지먼트 (community/gamification) | https://github.com/team-project-final/synapse-engagement-svc |
| synapse-knowledge-svc | 지식 (note/graph/chunking) | https://github.com/team-project-final/synapse-knowledge-svc |
| synapse-learning-svc | 학습 (card/srs Java + ai Python) | https://github.com/team-project-final/synapse-learning-svc |
| synapse-shared | 공유 Avro 스키마 + 공통 라이브러리 | https://github.com/team-project-final/synapse-shared |
| synapse-gitops | K8s 매니페스트 + ArgoCD ApplicationSet | https://github.com/team-project-final/synapse-gitops |

## 클론 및 서브모듈 사용법

```bash
# 최초 클론 (서브모듈까지 한 번에)
git clone --recurse-submodules https://github.com/team-project-final/synapse.git

# 이미 클론한 경우 서브모듈 초기화
git submodule update --init --recursive

# 모든 서브모듈을 원격 최신 커밋으로 갱신
git submodule update --remote --merge
```

## 참고 링크 (서브모듈 미포함)

문서·템플릿·프로토타입 등 메타레포에 직접 묶지 않은 레포입니다.

| 레포 | 용도 | 주소 |
|---|---|---|
| synapse-svc-template | 신규 서비스 스캐폴딩 템플릿 | https://github.com/team-project-final/synapse-svc-template |
| synapse-mirror | Tier1 서비스 자동 동기 읽기전용 미러 | https://github.com/team-project-final/synapse-mirror |
| documents | 프로젝트 문서 | https://github.com/team-project-final/documents |
| documents.wiki | 위키 문서 | https://github.com/team-project-final/documents.wiki |
| synapse-prototype | UI 프로토타입 | https://github.com/team-project-final/synapse-prototype |

## 브랜치 전략

- `main`은 보호 브랜치 — 직접 push 금지.
- `develop`을 통합 브랜치로 사용.
- 작업 브랜치(`feat/*`·`fix/*`·`chore/*`·`docs/*`)는 `develop`에서 분기 → `develop`으로 PR.
- 릴리스 시점에만 `develop` → `main` PR.

자세한 내용은 [CLAUDE.md](CLAUDE.md) 참조.
