# Ezpage Backend
> 메뉴판·지폐를 찍으면 AI가 원화 가격과 결제 방법을 알려주는 여행 결제 도우미 앱, **ezpage**의 백엔드

ezpage에서 백엔드 파트를 맡은 성신여대 AI융합학부 김예준입니다.
이 레포는 **백엔드 설계 · 구현 · 배포**를 다룹니다. 서비스 전체 소개와 시연은 팀 레포에서 볼 수 있습니다.

| 전체 프로젝트 | 담당 |
|---|---|
| [Sungshin-Capstone (팀 Organization)](https://github.com/Sungshin-Capstone) | 서비스 소개 · 시연 · 전체 구조 |
| **Backend (이 레포)** | API · DB 설계 · 배포 — 김예준 |
| Frontend 레포 링크 | 김은하 |
| AI 레포 링크 | 성유빈 · 오지윤 · 홍수인 |

- **기간**: 2025.03 – 2025.06 (캡스톤디자인, 5인 팀)
- **담당**: 백엔드 전체 · 커밋 165회
- **배포**: Render + Gunicorn

### Tech Stack
| 구분 | 기술 |
|---|---|
| Language · Framework | Python 3.8+, Django 4.2.20, Django REST Framework 3.16.0 |
| DB | PostgreSQL (dj-database-url 2.3.0) · 개발 초기 SQLite에서 전환 |
| Auth | JWT (djangorestframework-simplejwt 5.5.0) |
| External API | 한국수출입은행 환율 API (1시간 캐싱) |
| Deploy | Render, Gunicorn 23.0.0 |
| Etc | django-cors-headers 4.7.0, Pillow 11.2.1, python-dotenv 1.1.0, requests 2.32.3 |

### Architecture
```
앱 (카메라 촬영: 가격표 · 지폐)
  → AI 서버 (OCR · 화폐 인식 · 지불 가이드)   ← 딥러닝 파트
  → Django REST API (스캔 결과 저장 · 지출 등록 · 지갑 차감)   ← 백엔드 담당
  → PostgreSQL (사용자 · 여행 · 지출 · 지갑)
  ↔ 한국수출입은행 환율 API (원화 환산, 1시간 캐싱)
```

### API
기본 URL: `https://ezpage-backend.onrender.com/api/v1/`
모든 요청에 `Authorization: Bearer <token>` 헤더 필요 (회원가입 · 로그인 제외)

| 구분 | Method · Endpoint | 설명 |
|---|---|---|
| 인증 | `POST /accounts/signup/` · `POST /accounts/login/` · `POST /accounts/logout/` | 회원가입 · 로그인 · 로그아웃 |
| 인증 | `GET /accounts/profile/` · `POST /accounts/settings/language/` | 프로필 조회 · 언어/통화 설정 |
| 인증 | `POST /accounts/reset-password/` · `POST /accounts/reset-password-confirm/` | 비밀번호 재설정 |
| 여행 | `GET · POST /trips/` | 여행 목록 조회 · 생성 |
| 여행 | `GET · PATCH · DELETE /trips/<id>/` | 여행 상세 · 수정 · 삭제 |
| 지출 | `POST /expenses/` | 지출 수동 입력 |
| 지출 | `GET /expenses/<trip_id>/` · `GET /expenses/date/?date=YYYY-MM-DD` | 여행별 · 날짜별 지출 조회 |
| 지출 | `POST /expenses/scan-result/` | AI 가격표 스캔 결과로 지출 등록 |
| 지출 | `POST /expenses/guide-payment/` | 지불 가이드 결과로 지출 등록 + 지갑 차감 |
| 지갑 | `GET /wallet/` | 지갑 전체 조회 (원화 환산 총액 포함) |
| 지갑 | `POST /wallet/scan-result/` | 지폐 스캔 결과로 지갑 등록 |
| 지갑 | `PATCH /wallet/<id>/update/` · `POST /wallet/deduct/` | 화폐 수량 수정 · 차감 |

### Project Structure
```
ezpage_backend/
├── accounts/            # 회원 · 인증 · 프로필
├── expenses/            # 여행 · 지출 · 지갑
│   ├── views/           # trip_views · expense_views · wallet_views 로 분리
│   ├── services.py      # 환율 API 연동 + 캐싱
│   └── migrations/      # 지갑 · 환율 구조 개선 기록 (13회)
├── ezpage/              # 프로젝트 설정
├── build.sh             # Render 빌드 스크립트
├── Procfile             # Gunicorn 실행 설정
└── requirements.txt
```

### Getting Started
```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt

# .env 파일 생성
# SECRET_KEY=...
# DATABASE_URL=postgresql://...
# EXCHANGE_API_KEY=...

python manage.py migrate
python manage.py runserver
```

### What I Did
- **API 명세서 작성**과 인증 · 여행 · 지출 · 지갑 4개 모듈로 API 설계 및 구현
- **DB 설계**: 사용자 · 여행 · 지출 · 지갑 모델 설계, 지갑 · 환율 구조를 13번의 마이그레이션으로 개선
- **AI 연동**: AI 서버의 가격표 · 지폐 인식 결과를 지출 · 지갑 데이터로 저장하는 API 구현
- **지불 가이드 처리**: 결제 결과를 지출로 등록하면서 지갑의 화폐 수량을 함께 차감
- **환율**: 한국수출입은행 API로 원화 환산, 1시간 캐싱으로 외부 API 호출 최소화
- **배포**: 로컬 SQLite → 클라우드 PostgreSQL 전환, Render 배포, Postman으로 배포 서버 API 테스트
- **협업**: 프론트엔드 · 딥러닝 파트와 API 형식을 맞추고 연동

### Troubleshooting
- **지갑 · 환율 구조 변경**: 화폐 종류 · 수량 · 원화 환산 값을 어디에 둘지 기획이 바뀔 때마다 DB 구조를 수정 → 13번의 마이그레이션으로 정리하며 지갑(Wallet)과 여행(Trip)의 관계를 확정
- **AI 결과와 서비스 데이터 연결**: 인식 결과 형식이 바뀌면 저장 로직이 깨지는 문제 → 스캔 결과 전용 API(`scan-result`)를 따로 두어 AI 쪽 변경이 다른 API에 퍼지지 않게 분리
- **환율 API 호출 비용**: 요청마다 환율을 불러오면 느리고 호출 제한에 걸림 → Django 캐시로 1시간 동안 재사용

### Self Review
프로젝트를 마친 뒤 코드를 다시 보며 정리한 아쉬운 점과 개선 계획입니다.

| 아쉬운 점 | 개선 계획 |
|---|---|
| `SECRET_KEY`, DB 주소, 환율 API 키를 코드에 직접 작성 | 전부 환경 변수(.env)로 분리, 배포 환경 변수로 관리 |
| `DEBUG = True`, `ALLOWED_HOSTS = ['*']`로 배포 | 운영 설정을 분리하고 허용 도메인 지정 |
| 테스트 코드 없음 | 지갑 차감 · 지불 가이드 등록 같은 핵심 API부터 단위 테스트 작성 |
| 지갑 합계 · 통화 기호 계산 함수가 여러 View에 반복 | `services.py`로 모아 한 곳에서 관리 |
| URL 규칙 혼재 (`/wallet/`과 `/expenses/` 아래 지갑 기능) | 리소스별로 URL 규칙 통일 |
| 외부 환율 API에 timeout · 재시도 없음 | timeout 설정과 실패 시 마지막 캐시 값 사용 |
| AI 인식 결과를 검증 없이 저장 | 금액 범위 · 통화 코드 검증 후 저장 |

### Retrospective
- AI의 인식 결과를 실제 서비스 데이터로 바꾸는 연결 과정을 직접 설계하며 백엔드가 서비스 전체를 잇는 역할이라는 걸 이해
- AI 인식 결과가 틀릴 경우를 대비한 예외 처리와 검증의 필요성을 체감
- 기능 구현에 집중하느라 보안 설정과 테스트를 뒤로 미룬 점을 반성하고, 이후 프로젝트에서는 처음부터 환경 변수와 테스트를 갖추고 시작
