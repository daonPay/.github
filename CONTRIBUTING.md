# 기여 가이드

## 브랜치

```text
type/작업영역/#이슈번호
```

예시: `feat/place/#12`, `fix/qr/#18`, `refactor/user/#23`

- type: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`
- 작업영역: `place`, `qr`, `user`, `terminal`, `whitelist`, `web` 등 도메인 또는 화면 단위

## 커밋

Conventional Commits 형식을 사용합니다.

```text
type(scope): 변경 요약
```

예시: `refactor(server): 장소 검색 파라미터를 DTO로 통합`

## 이슈와 PR

이슈와 PR은 조직 공통 템플릿을 사용하고, 관련 PR 본문에는 반드시 `Closes #번호`를 작성합니다.
