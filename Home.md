# architecture 위키

`architecture`는 `leedohyun.com` / `posselect.com` K3s 클러스터의 **아키텍처 구조도 시각화 웹앱(`architecture-web`)** 과 **PosSelect 전 서비스 Playwright E2E 테스트 스위트(`e2e/`)** 를 보관하는 저장소입니다.

## 핵심 특징

- **DB·인증 없는 정적 데이터 시각화**: `data/{ko,en,ja,zh}.json` 4개 언어 JSON 을 `app.py` (Flask)가 읽어 `templates/index.html` 로 렌더링합니다(`architecture.leedohyun.com`, `architecture.posselect.com`).
- **GitHub Pages 정적 미러**: `build_static.py` 로 정적 HTML 을 생성해 GitHub Pages 로도 배포합니다.
- **CD 없음 (수동 배포 필수)**: 클러스터 전체 저장소 중 유일하게 자동 CD 잡이 없어 Docker Hub 푸시 후 `kubectl set image` 로 직접 반영해야 합니다.
- **전 서비스 E2E 테스트 홈**: `e2e/` 디렉터리에서 운영 도메인을 대상으로 Playwright `smoke` / `flow` 스위트를 실행합니다.

## 페이지

- [구조도 앱 · 다국어 JSON 규격](Architecture-and-i18n-Data) — 4개 언어 JSON 키(`ui`/`data`/`mermaid`), Mermaid `graph TB`/`LR` 템플릿 규율, 무결성 검증 훅
- [E2E 테스트 · 수동 배포 가이드](E2E-Testing-and-Deployment) — Playwright `smoke` vs `flow` 실행법, 수동 K8s 배포, 표준 문서 링크

## 저장소 내 주요 표준 문서

- [테스트 피라미드 전략 (2026-08-21-test-pyramid-strategy.md)](https://github.com/lee-dohyun/architecture/blob/main/docs/2026-08-21-test-pyramid-strategy.md)
- [사용자 설명서 작성 표준 (USER_GUIDE_STANDARD.md)](https://github.com/lee-dohyun/architecture/blob/main/docs/USER_GUIDE_STANDARD.md)
