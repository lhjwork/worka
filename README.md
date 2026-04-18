# Worka

**Company Simulation & AI Work Execution Platform**

신입 채용 지원자의 실무 능력을 Role 기반 Task 수행과 AI 평가로 검증하는 B2B 채용 플랫폼

## 핵심 컨셉

- **기업**: 채용 포지션 등록 → 채용 링크 배포 → 대시보드에서 지원자 랭킹 확인
- **지원자**: 채용 링크 접속 → 본인인증 → 실무 Task 수행 → AI 피드백 → 제출
- **AI Manager**: 제출물(리치 텍스트 + 첨부파일) 자동 평가 + 피드백 생성

## 시스템 구조

```
Industry (이커머스, SaaS, 콘텐츠 등)
  └─ Role (콘텐츠 마케터, 상품 운영자 등)
       └─ WorkflowTemplate (업무 흐름 정의)
            └─ Task (개별 실행 단위)
```

## 기술 스택

| 영역 | 기술 |
|------|------|
| Frontend | Next.js (App Router) + React 19 + TypeScript |
| Backend | Django + Django REST Framework + SimpleJWT |
| Database | PostgreSQL |
| AI | Claude API / OpenAI API |
| Auth (기업) | 이메일/비밀번호 + JWT |
| Auth (지원자) | PortOne 본인인증 V2 (PASS/카카오/네이버) + JWT |
| Storage | AWS S3 (django-storages + boto3) |
| Editor | Tiptap (리치 텍스트 에디터) |

## 프로젝트 구조

```
worka/
├── backend/                    # Django
│   ├── config/                 # 설정 (settings, urls)
│   └── apps/
│       ├── accounts/           # 사용자 인증/관리
│       ├── industries/         # Industry, Role
│       ├── companies/          # Company, HiringPosition
│       ├── workflows/          # WorkflowTemplate, Task
│       ├── applications/       # Application, Submission
│       ├── uploads/            # 파일 업로드 (S3 Presigned URL)
│       └── evaluations/        # AI 평가
│
├── frontend/                   # Next.js
│   └── src/
│       ├── app/
│       │   ├── (auth)/         # 기업 로그인/회원가입
│       │   ├── (company)/      # 기업 대시보드
│       │   └── apply/[link]/   # 지원자 Task 수행
│       ├── components/
│       │   └── editor/         # Tiptap 에디터, 파일 업로더
│       └── lib/                # API 클라이언트, 타입
│
└── docs/                       # 설계 문서
```

## 개발 환경 설정

### 사전 요구사항

- Python 3.12+
- Node.js 20+
- PostgreSQL 16
- Docker (선택)

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # 환경 변수 설정
python manage.py migrate
python manage.py runserver
```

### Frontend

```bash
cd frontend
npm install
cp .env.example .env.local  # 환경 변수 설정
npm run dev
```

### Docker

```bash
docker-compose up -d
```

## 환경 변수

```bash
# Backend
DATABASE_URL=postgres://worka:worka_dev@localhost:5432/worka
DJANGO_SECRET_KEY=your-secret-key
AI_API_KEY=sk-...
AI_MODEL=claude-sonnet-4-6
PORTONE_API_SECRET=your-portone-api-secret
PORTONE_STORE_ID=your-store-id
PORTONE_IDENTITY_CHANNEL_KEY=your-channel-key
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_STORAGE_BUCKET_NAME=worka-uploads
AWS_S3_REGION_NAME=ap-northeast-2

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

## 문서

- [Plan](docs/01-plan/features/worka-mvp.plan.md) - 제품 기획 및 MVP 범위
- [Design](docs/02-design/features/worka-mvp.design.md) - 시스템 설계 (모델, API, AI, 화면)
