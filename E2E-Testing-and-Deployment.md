# E2E 테스트 · 수동 배포 가이드

## 1. Playwright E2E 테스트 스위트 (`e2e/`)

배포된 `posselect.com` 서비스 간 핵심 흐름을 검증하는 Test Pyramid 최상단 테스트입니다.

| 프로젝트 | 대상 파일 | 쓰기 여부 | 검증 내용 |
|---|---|---|---|
| `smoke` | `*.smoke.spec.ts` | 없음 (읽기 전용) | 메인 렌더(`home`), 카탈로그 목록·검색(`catalog`), 상품 상세(`product-detail`), 비로그인 접근 제어(`auth-gate`) |
| `flow` | `*.flow.spec.ts` | 있음 (`E2E_ALLOW_WRITES=1`) | 비로그인 장바구니 담기 -> 표시 -> 삭제, 재고 불변(`cart`) |

```bash
cd e2e
npm ci
npx playwright install chromium   # 최초 1회
npm run test:smoke                # 읽기 전용 기본 실행
E2E_ALLOW_WRITES=1 npm test       # flow 포함 실행
npm run report                    # HTML 리포트 열람
```

- **환경변수 대상 전환**: `E2E_HOME_URL`, `E2E_PRODUCT_URL`, `E2E_CUSTOMER_URL` 로 스테이징/로컬 대상 변경 가능.
- **CI 스케줄 (`.github/workflows/e2e.yml`)**: `e2e/` PR, 매일 05:00 KST, 수동 `workflow_dispatch` 시 `smoke` 를 실행합니다(`flow` 는 수동 `allow_writes` 활성화 시만 실행).
- **작성 규칙**: 특정 상품 ID 하드코딩 금지(`tests/support/catalog.ts` 로 동적 조회), 쓰기 테스트는 `finally` 에서 반드시 원복, 예상된 4xx 허용 목록은 `tests/support/fixtures.ts` 에 사유와 함께 기록.

---

## 2. 로컬 실행 · 배포 절차 (CD 없음)

```bash
# 로컬 실행 (:5000)
pip install -r requirements.txt
python app.py

# push 전 검증 (캐논 블록, E2E 타입체크 등)
bash scripts/verify.sh
```

- **Docker 빌드/푸시**: `main` push 시 `.github/workflows/docker-image.yml` 이 `leedohyun1985/architecture-web:latest` 및 `:<sha>` 를 Docker Hub 에 푸시합니다.
- **GitHub Pages 배포**: `.github/workflows/pages-deploy.yml` 이 `build_static.py` 로 정적 사이트를 배포합니다.
- **K3s 수동 배포 필수**: 이 저장소에는 자동 CD 잡이 없으므로, 클러스터 반영 시 아래처럼 직접 이미지를 갱신하고 확인해야 합니다(`default` 네임스페이스, 컨테이너 포트 `5000` -> `architecture-web-service` 80:5000, 구 `architecture-web` 서비스와 혼동 주의).

```bash
kubectl set image deployment/architecture-web architecture-web=leedohyun1985/architecture-web:<commit-sha> -n default
kubectl rollout status deployment/architecture-web -n default --timeout=120s
```
