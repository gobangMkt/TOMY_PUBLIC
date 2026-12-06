# 출발선의 알려진 부채 (baseline §10에서 분리)

bunyang 코드·문서를 신규 화면으로 옮겨 올 때 읽는다. 어느 값이 부채이고 신규에선 무엇을 쓰는지 적었다(bunyang repo 기준).

| 부채 | 어디 | 신규에서는 |
|---|---|---|
| 액센트 토큰 3개(`accent2` 앰버·`accent3` 코럴) | bunyang | **`accent`/`accent-deep` 2개만** |
| 본문 13~14px · 캡션 12px · "12px 미만 금지" | bunyang | 읽히는 글 13px 이상, 본문 14~16(2026-11-27 출발선 정정) |
| PageHeader 제목이 `h1` | bunyang | `p` |
| SectionHeading 위계 1단 | bunyang | `level` 2/3 |
| 썸네일 문서 64 vs 코드 84 | bunyang | **64로 시작**, 그 repo를 만질 때 정본 재확정 |
| D-day 칩 9px/radius 3 | bunyang | **11px/radius 4**(자기 문서 위반 중) |
| 자체 SVG hex 하드코딩 | bunyang | 토큰 유틸 + 가드 테스트 |
| 드롭다운 3개 파일 분산 | bunyang | 제네릭 1개 |
| 라운딩 §원칙 vs §6 불일치 | bunyang 문서 | **§6이 최신**(카드 10 / 박스·팝오버 12) |
| `MoreButton`이 문서엔 있고 파일이 없음 | bunyang | 컴포넌트로 |
| CLAUDE.md가 폐기된 "에디토리얼 매거진"을 참조 | bunyang | — |
