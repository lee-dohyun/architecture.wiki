# 구조도 앱 · 다국어 JSON 규격

## 1. Flask 웹앱 (`app.py`) 및 정적 빌드 (`build_static.py`)

`app.py` 는 데이터베이스나 클러스터 API 통신 없이 정적 JSON 데이터를 로드해 렌더링하는 얇은 로더입니다.

- **라우트**: `/` (`ko`), `/<lang>/` (`ko`, `en`, `ja`, `zh` — 미지원 언어는 `/` 로 리다이렉트), `/api/architecture?lang=`, `/api/status`
- **정적 사이트 변환 (`build_static.py`)**: GitHub Pages(`https://lee-dohyun.github.io/architecture/`) 서빙을 위해 `href="/..."`, `src="/..."` 절대 경로 앞에 `PAGES_BASE_PATH` (기본 `/architecture`)를 붙여 `dist/` 로 출력합니다.

---

## 2. 다국어 데이터 파일 (`data/{ko,en,ja,zh}.json`)

클러스터 구성이 변경되면 **4개 언어 JSON 파일을 모두 수동으로 동일하게 갱신**해야 합니다.

| 최상위 키 | 역할 | 주의사항 |
|---|---|---|
| `ui` | 탭·배지·제목 등 UI 문자열 (`t.ui.*`) | 한 언어에만 키가 빠지면 에러 없이 빈칸으로 렌더링됨 |
| `data` | 클러스터 본문(`current`, `domain_split`, `resources`, `improved`, `roadmap`, `updated_at`) | 실제 클러스터와 불일치하지 않도록 갱신 필수 |
| `mermaid` | 다이어그램 6종 (`posselect`, `leedohyun`, `infra`, `domainsplit`, `improved`, `roadmap`) | **`graph TB` / `graph LR` 지시자를 JSON 값에 넣지 말 것** |

> **Mermaid 지시자 주의**: `templates/index.html` 의 `<div class="mermaid">` 태그가 `graph TB` / `graph LR` 방향 지시자를 하드코딩해 주입합니다. JSON 본문에 지시자를 중복 기재하면 브라우저 렌더링이 깨집니다.

---

## 3. 정합성 검증 훅 및 드리프트 점검

JSON 편집 후 아래 결정적 스크립트로 무결성을 검증합니다:

- **`.claude/hooks/check-i18n-keys.sh`**: 템플릿이 참조하는 키가 4개 언어 모두에 빠짐없이 존재하는지 검사
- **`.claude/hooks/check-mermaid.sh`**: 6종 다이어그램의 괄호(`[]`, `()`, `{}`) 짝 및 지시자 중복 여부 검사
- **`~/msa/scripts/check-architecture-drift.sh`**: 실제 K3s 클러스터 Ingress 호스트와 구조도 데이터를 대조
