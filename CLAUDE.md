# CLAUDE.md — synapse 메타레포

## 레포 성격

이 레포는 Synapse 서비스/인프라 레포 8개를 git submodule로 묶는 엄브렐러(메타) 레포다.
실제 애플리케이션 코드는 각 서브모듈 레포에 있으며, 여기서는 README와 서브모듈 포인터만 관리한다.

## 서브모듈 갱신

```bash
# 모든 서브모듈을 원격 최신으로 끌어와 메타레포 포인터 갱신
git submodule update --remote --merge
git add <갱신된 서브모듈 경로>
git commit -m "chore: bump submodule pointers"
```

서브모듈 포인터 갱신도 아래 브랜치 전략(develop 경유 PR)을 따른다.

## 브랜치 전략 (모든 변경 공통)

- `main`은 **보호 브랜치**. 직접 commit·push·force-push 금지.
- `develop`을 통합 브랜치로 둔다.
- 흐름(2단계 PR):
  1. `develop`에서 `feat/*`·`fix/*`·`chore/*`·`docs/*` 분기.
  2. 작업 브랜치 → `develop` PR, CI 통과 후 머지.
  3. 릴리스 시점에만 `develop` → `main` PR 머지.
- 머지 전 CI가 녹색인지 확인. 기본 merge commit(스쿼시·리베이스는 명시 요청 시).
