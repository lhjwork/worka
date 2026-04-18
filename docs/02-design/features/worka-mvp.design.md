# Worka MVP Design

## Executive Summary

| 항목 | 내용 |
|------|------|
| Feature | Worka MVP - 신입 채용 검증 플랫폼 |
| Plan 참조 | `docs/01-plan/features/worka-mvp.plan.md` |
| 아키텍처 | Django DRF (Backend) + Next.js App Router (Frontend) |

| 관점 | 설명 |
|------|------|
| **Problem** | 기업은 신입 지원자의 실무 능력을 면접만으로 검증할 수 없다 |
| **Solution** | Role 기반 실무 Task 수행 → AI 평가 → 기업 대시보드 검증 |
| **Function UX Effect** | 기업: 포지션 등록 5분 → 링크 배포 → 대시보드에서 지원자 랭킹 확인. 지원자: 링크 → 브리핑 → Task 수행 → 피드백 → 제출 |
| **Core Value** | 실행 기반 채용으로 전환하여 채용 미스매치 비용 절감 |

---

## 1. 시스템 아키텍처

### 1.1 전체 구조

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                         │
│                                                             │
│   ┌──────────────────┐     ┌──────────────────────────┐     │
│   │  기업 Dashboard   │     │  지원자 Task Execution   │     │
│   │  (Next.js)        │     │  (Next.js)               │     │
│   └────────┬─────────┘     └────────────┬─────────────┘     │
└────────────┼────────────────────────────┼───────────────────┘
             │            HTTPS           │
             ▼                            ▼
┌─────────────────────────────────────────────────────────────┐
│                        API Layer                            │
│                  Django + DRF + SimpleJWT                    │
│                                                             │
│   /api/v1/auth/        인증 (회원가입, 로그인, JWT)          │
│   /api/v1/industries/  Industry/Role 조회                   │
│   /api/v1/positions/   채용 포지션 CRUD                      │
│   /api/v1/templates/   WorkflowTemplate/Task 관리            │
│   /api/v1/applications/ 지원 & 제출물 관리                   │
│   /api/v1/upload/      파일 업로드 (Presigned URL)           │
│   /api/v1/evaluations/ AI 평가 결과 조회                     │
│   /api/v1/dashboard/   기업 대시보드 데이터                   │
└──────────────┬──────────────────────┬───────────────────────┘
               │                      │
               ▼                      ▼
┌──────────────────────┐  ┌───────────────────────────────────┐
│   PostgreSQL         │  │   AI Service Layer                │
│                      │  │                                   │
│   - Users            │  │   Claude API / OpenAI API         │
│   - Industries       │  │   - Task 생성                     │
│   - Roles            │  │   - 제출물 평가                    │
│   - Companies        │  │   - 피드백 생성                    │
│   - Positions        │  │                                   │
│   - Applications     │  └───────────────────────────────────┘
│   - Submissions      │
│   - Evaluations      │  ┌───────────────────────────────────┐
│                      │  │   Storage (S3)                    │
└──────────────────────┘  │   - 제출물 첨부파일                │
                          │   - 기업 로고                      │
                          └───────────────────────────────────┘
```

### 1.2 프로젝트 구조

```
worka/
├── backend/                    # Django 프로젝트
│   ├── config/                 # Django 설정
│   │   ├── settings/
│   │   │   ├── base.py
│   │   │   ├── local.py
│   │   │   └── production.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── apps/
│   │   ├── accounts/           # 사용자 인증/관리
│   │   │   ├── models.py
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── industries/         # Industry, Role 관리
│   │   │   ├── models.py
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── companies/          # Company, HiringPosition 관리
│   │   │   ├── models.py
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── workflows/          # WorkflowTemplate, Task 관리
│   │   │   ├── models.py
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── applications/       # Application, Submission 관리
│   │   │   ├── models.py
│   │   │   ├── serializers.py
│   │   │   ├── views.py
│   │   │   └── urls.py
│   │   ├── uploads/             # 파일 업로드 관리
│   │   │   ├── views.py
│   │   │   ├── urls.py
│   │   │   └── services/
│   │   │       └── s3_upload.py  # S3 Presigned URL 발급
│   │   └── evaluations/        # Evaluation, AI 평가 관리
│   │       ├── models.py
│   │       ├── serializers.py
│   │       ├── views.py
│   │       ├── urls.py
│   │       └── services/
│   │           └── ai_evaluator.py
│   ├── core/                   # 공통 유틸리티
│   │   ├── permissions.py
│   │   ├── pagination.py
│   │   ├── validators.py       # 파일 업로드 검증
│   │   └── exceptions.py
│   ├── manage.py
│   └── requirements.txt
│
├── frontend/                   # Next.js 프로젝트
│   ├── src/
│   │   ├── app/
│   │   │   ├── (auth)/         # 인증 페이지
│   │   │   │   ├── login/
│   │   │   │   └── signup/
│   │   │   ├── (company)/      # 기업 전용 페이지
│   │   │   │   ├── dashboard/
│   │   │   │   ├── positions/
│   │   │   │   │   ├── new/
│   │   │   │   │   └── [id]/
│   │   │   │   └── results/
│   │   │   │       └── [positionId]/
│   │   │   │           └── [applicationId]/
│   │   │   └── apply/          # 지원자 전용 페이지
│   │   │       └── [positionLink]/
│   │   │           ├── briefing/
│   │   │           ├── task/[step]/
│   │   │           ├── feedback/
│   │   │           └── complete/
│   │   ├── components/
│   │   │   ├── common/
│   │   │   ├── company/
│   │   │   ├── applicant/
│   │   │   └── editor/
│   │   │       ├── RichTextEditor.tsx    # Tiptap 에디터 래퍼
│   │   │       ├── EditorToolbar.tsx     # 서식 툴바 (B/I/U/H/List/Image)
│   │   │       └── FileUploader.tsx     # 드래그앤드롭 파일 업로드
│   │   ├── lib/
│   │   │   ├── api.ts          # Django API 클라이언트
│   │   │   ├── auth.ts         # JWT 토큰 관리
│   │   │   └── types.ts        # TypeScript 타입 정의
│   │   └── hooks/
│   ├── public/
│   ├── package.json
│   └── next.config.js
│
├── docs/
└── docker-compose.yml
```

---

## 2. 데이터 모델 상세 설계

### 2.1 Django Models

#### accounts/models.py

```python
class User(AbstractUser):
    class UserType(models.TextChoices):
        COMPANY = 'company', '기업'
        APPLICANT = 'applicant', '지원자'

    class AuthMethod(models.TextChoices):
        EMAIL = 'email', '이메일/비밀번호'
        IDENTITY_VERIFY = 'identity_verify', '간편본인인증'

    user_type = models.CharField(max_length=20, choices=UserType.choices)
    auth_method = models.CharField(max_length=20, choices=AuthMethod.choices, default=AuthMethod.EMAIL)
    phone = models.CharField(max_length=20, blank=True)

    # 본인인증 관련 필드 (지원자용)
    ci = models.CharField(max_length=255, blank=True, unique=True, null=True)  # 연계정보 (고유 식별값)
    di = models.CharField(max_length=255, blank=True)   # 중복가입 확인정보
    real_name = models.CharField(max_length=50, blank=True)  # 실명
    birth_date = models.DateField(null=True, blank=True)     # 생년월일
    gender = models.CharField(max_length=10, blank=True)     # 성별
    is_identity_verified = models.BooleanField(default=False)
    identity_verified_at = models.DateTimeField(null=True, blank=True)

    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

#### industries/models.py

```python
class Industry(models.Model):
    name = models.CharField(max_length=100, unique=True)
    slug = models.SlugField(unique=True)
    description = models.TextField(blank=True)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        verbose_name_plural = 'industries'


class Role(models.Model):
    industry = models.ForeignKey(Industry, on_delete=models.CASCADE, related_name='roles')
    name = models.CharField(max_length=100)
    slug = models.SlugField()
    description = models.TextField()
    key_tasks = models.JSONField(default=list)        # ["상품 등록", "가격 설정", ...]
    kpis = models.JSONField(default=list)              # ["매출 달성률", "전환율", ...]
    required_skills = models.JSONField(default=list)   # ["데이터 분석", "엑셀", ...]
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        unique_together = ['industry', 'slug']
```

#### companies/models.py

```python
class Company(models.Model):
    owner = models.ForeignKey(User, on_delete=models.CASCADE, related_name='companies')
    name = models.CharField(max_length=200)
    industry = models.ForeignKey(Industry, on_delete=models.SET_NULL, null=True)
    description = models.TextField(blank=True)
    logo_url = models.URLField(blank=True)
    website = models.URLField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)


class HiringPosition(models.Model):
    class Status(models.TextChoices):
        DRAFT = 'draft', '초안'
        ACTIVE = 'active', '진행중'
        CLOSED = 'closed', '마감'

    company = models.ForeignKey(Company, on_delete=models.CASCADE, related_name='positions')
    role = models.ForeignKey('industries.Role', on_delete=models.CASCADE)
    workflow_template = models.ForeignKey(
        'workflows.WorkflowTemplate', on_delete=models.CASCADE
    )
    title = models.CharField(max_length=200)
    description = models.TextField(blank=True)
    unique_link = models.CharField(max_length=50, unique=True, db_index=True)
    deadline = models.DateTimeField(null=True, blank=True)
    max_applicants = models.PositiveIntegerField(null=True, blank=True)
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.DRAFT)
    evaluation_weights = models.JSONField(default=dict)
    # {"accuracy": 30, "completeness": 25, "logic": 25, "communication": 20}
    passing_score = models.PositiveIntegerField(default=60)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

#### workflows/models.py

```python
class WorkflowTemplate(models.Model):
    class Source(models.TextChoices):
        SYSTEM = 'system', 'Worka 기본'
        COMPANY = 'company', '기업 커스텀'
        AI_GENERATED = 'ai_generated', 'AI 생성'

    role = models.ForeignKey('industries.Role', on_delete=models.CASCADE, related_name='templates')
    company = models.ForeignKey(
        'companies.Company', on_delete=models.CASCADE,
        null=True, blank=True, related_name='templates'
    )
    name = models.CharField(max_length=200)
    description = models.TextField()
    source = models.CharField(max_length=20, choices=Source.choices, default=Source.SYSTEM)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)


class Task(models.Model):
    workflow_template = models.ForeignKey(
        WorkflowTemplate, on_delete=models.CASCADE, related_name='tasks'
    )
    step_order = models.PositiveIntegerField()
    title = models.CharField(max_length=200)
    context = models.TextField()         # 맥락 제공
    instruction = models.TextField()     # 구체적 지시
    expected_output = models.TextField() # 기대 산출물 설명
    evaluation_criteria = models.JSONField(default=list)
    # [{"name": "accuracy", "description": "데이터 정확도", "rubric": "..."}]
    time_limit_minutes = models.PositiveIntegerField(null=True, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        ordering = ['step_order']
        unique_together = ['workflow_template', 'step_order']
```

#### applications/models.py

```python
class Application(models.Model):
    class Status(models.TextChoices):
        STARTED = 'started', '시작'
        IN_PROGRESS = 'in_progress', '진행중'
        SUBMITTED = 'submitted', '제출완료'
        EVALUATED = 'evaluated', '평가완료'

    hiring_position = models.ForeignKey(
        'companies.HiringPosition', on_delete=models.CASCADE, related_name='applications'
    )
    applicant = models.ForeignKey(User, on_delete=models.CASCADE, related_name='applications')
    status = models.CharField(max_length=20, choices=Status.choices, default=Status.STARTED)
    current_step = models.PositiveIntegerField(default=1)
    started_at = models.DateTimeField(auto_now_add=True)
    submitted_at = models.DateTimeField(null=True, blank=True)
    total_score = models.FloatField(null=True, blank=True)

    class Meta:
        unique_together = ['hiring_position', 'applicant']


class Submission(models.Model):
    application = models.ForeignKey(
        Application, on_delete=models.CASCADE, related_name='submissions'
    )
    task = models.ForeignKey('workflows.Task', on_delete=models.CASCADE)

    # 리치 텍스트 콘텐츠 (블로그형 에디터 - HTML/JSON 저장)
    content = models.JSONField(default=dict)
    # Tiptap JSON 형식:
    # {
    #   "type": "doc",
    #   "content": [
    #     {"type": "heading", "attrs": {"level": 2}, "content": [{"type": "text", "text": "제목"}]},
    #     {"type": "paragraph", "content": [{"type": "text", "text": "본문"}]},
    #     {"type": "image", "attrs": {"src": "https://...", "alt": "차트"}},
    #     ...
    #   ]
    # }
    content_html = models.TextField(blank=True)    # 렌더링용 HTML 변환본
    content_text = models.TextField(blank=True)    # AI 평가용 plain text 변환본

    submitted_at = models.DateTimeField(auto_now_add=True)
    version = models.PositiveIntegerField(default=1)

    class Meta:
        unique_together = ['application', 'task', 'version']


class SubmissionAttachment(models.Model):
    """제출물 첨부파일 (PDF, DOCX, 이미지 등)"""

    class FileType(models.TextChoices):
        IMAGE = 'image', '이미지'
        PDF = 'pdf', 'PDF'
        DOCUMENT = 'document', '문서 (DOCX, PPTX 등)'
        SPREADSHEET = 'spreadsheet', '스프레드시트'
        OTHER = 'other', '기타'

    submission = models.ForeignKey(
        Submission, on_delete=models.CASCADE, related_name='attachments'
    )
    file_url = models.URLField()                        # S3 URL
    file_name = models.CharField(max_length=255)
    file_type = models.CharField(max_length=20, choices=FileType.choices)
    file_size = models.PositiveIntegerField()            # bytes
    mime_type = models.CharField(max_length=100)         # "application/pdf"
    uploaded_at = models.DateTimeField(auto_now_add=True)

    # 허용 파일 형식
    ALLOWED_MIME_TYPES = [
        'image/jpeg', 'image/png', 'image/gif', 'image/webp',
        'application/pdf',
        'application/vnd.openxmlformats-officedocument.wordprocessingml.document',  # .docx
        'application/vnd.openxmlformats-officedocument.presentationml.presentation',  # .pptx
        'application/vnd.openxmlformats-officedocument.spreadsheetml.sheet',  # .xlsx
        'text/csv',
    ]
    MAX_FILE_SIZE = 20 * 1024 * 1024  # 20MB per file
    MAX_FILES_PER_SUBMISSION = 10
```

#### evaluations/models.py

```python
class Evaluation(models.Model):
    submission = models.OneToOneField(
        'applications.Submission', on_delete=models.CASCADE, related_name='evaluation'
    )
    scores = models.JSONField()
    # {"accuracy": 75, "completeness": 80, "logic": 70, "communication": 85}
    total_score = models.FloatField()
    feedback = models.TextField()
    strengths = models.JSONField(default=list)
    improvements = models.JSONField(default=list)
    ai_model = models.CharField(max_length=50)           # "claude-sonnet-4-6"
    ai_raw_response = models.JSONField(null=True)         # 디버깅용 원본 응답
    evaluation_version = models.PositiveIntegerField(default=1)
    created_at = models.DateTimeField(auto_now_add=True)
```

### 2.2 ER 다이어그램

```
┌──────────┐     ┌──────────┐     ┌──────────────┐
│ Industry │1──N│  Role     │1──N│ Workflow     │
│          │     │           │     │ Template     │
└──────────┘     └─────┬─────┘     └──────┬───────┘
                       │                   │
                       │              1    │  N
                       │              ┌────┴────┐
                       │              │  Task   │
                       │              └─────────┘
                       │
                  ┌────┴──────────┐
        ┌─────────┤HiringPosition │
        │         │               │
        │         └───────┬───────┘
        │                 │ 1
   N    │            N    │
┌───────┴──┐     ┌───────┴───────┐     ┌────────────┐
│ Company  │     │ Application   │1──N│ Submission  │
│          │     │               │     │ (Tiptap JSON│
└──────────┘     └───────────────┘     │ + HTML/Text)│
                                       └──────┬──────┘
        ┌──────────┐                     1    │  N
        │  User    │──────────────┐  ┌────────┴──────────┐
        │          │              │  │ Submission         │
        └──────────┘              │  │ Attachment         │
            owner ──→ Company     │  │ (PDF/DOCX/IMG/...) │
            applicant ──→ Application └──────────────────┘
                                       1    │
                                  ┌─────────┴────┐
                                  │ Evaluation    │
                                  └───────────────┘
```

---

## 3. API 설계

### 3.1 인증 API

#### 3.1.1 기업 인증 (이메일/비밀번호)

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| POST | `/api/v1/auth/company/signup/` | 기업 회원가입 | - |
| POST | `/api/v1/auth/company/login/` | 기업 로그인 (JWT 발급) | - |
| POST | `/api/v1/auth/refresh/` | JWT 토큰 갱신 | Refresh Token |
| GET | `/api/v1/auth/me/` | 내 정보 조회 | Access Token |

```json
// POST /api/v1/auth/company/signup/
// Request
{
  "email": "hr@company.com",
  "password": "securepassword",
  "first_name": "김",
  "last_name": "인사"
}

// Response 201
{
  "id": 1,
  "email": "hr@company.com",
  "user_type": "company",
  "tokens": {
    "access": "eyJ...",
    "refresh": "eyJ..."
  }
}
```

#### 3.1.2 지원자 인증 (PortOne 본인인증 V2)

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| POST | `/api/v1/auth/applicant/init-verify/` | 본인인증 초기화 (identityVerificationId 생성) | - |
| POST | `/api/v1/auth/applicant/complete-verify/` | 본인인증 완료 확인 + JWT 발급 | - |
| POST | `/api/v1/auth/refresh/` | JWT 토큰 갱신 | Refresh Token |

```
지원자 본인인증 흐름 (PortOne V2):

[채용 링크 클릭] → [본인인증 시작 버튼]
     │
     ▼
[POST /auth/applicant/init-verify/]
     │  → identityVerificationId 생성 + 반환
     ▼
[프론트엔드: PortOne.requestIdentityVerification() 호출]
     │  → storeId, identityVerificationId, channelKey 전달
     │  → 본인인증 팝업 (다날/KCP/KG이니시스)
     │  → PASS / 카카오 / 네이버 등 선택
     ▼
[본인인증 완료 → 프론트엔드 콜백]
     │  → identityVerificationId를 백엔드로 전달
     ▼
[POST /auth/applicant/complete-verify/]
     │  → PortOne REST API로 인증 결과 조회
     │  → CI/DI, 실명, 생년월일, 성별, 휴대폰번호 수신
     │  → User 생성 또는 기존 User 매칭 (CI 기준)
     ▼
[JWT 발급] → 지원 프로세스 진입

※ 모바일: redirectUrl로 리다이렉트 후 쿼리파라미터로 결과 수신
```

```json
// POST /api/v1/auth/applicant/init-verify/
// Request
{
  "position_link": "abc123"
}

// Response 200
{
  "identity_verification_id": "iv_worka_abc123_1713400000",
  "store_id": "store-xxxxx",
  "channel_key": "channel-xxxxx"
}

// 프론트엔드에서 PortOne SDK 호출:
// PortOne.requestIdentityVerification({
//   storeId: "store-xxxxx",
//   identityVerificationId: "iv_worka_abc123_1713400000",
//   channelKey: "channel-xxxxx"
// })

// POST /api/v1/auth/applicant/complete-verify/
// Request
{
  "identity_verification_id": "iv_worka_abc123_1713400000",
  "position_link": "abc123"
}

// Response 200
{
  "id": 2,
  "user_type": "applicant",
  "real_name": "홍길동",
  "is_identity_verified": true,
  "tokens": {
    "access": "eyJ...",
    "refresh": "eyJ..."
  }
}
```

### 3.2 Industry/Role API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| GET | `/api/v1/industries/` | Industry 목록 | Access Token |
| GET | `/api/v1/industries/{id}/roles/` | Industry별 Role 목록 | Access Token |
| GET | `/api/v1/roles/{id}/` | Role 상세 | Access Token |

### 3.3 기업 API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| POST | `/api/v1/companies/` | 회사 등록 | Company User |
| GET | `/api/v1/companies/{id}/` | 회사 정보 | Company User |
| POST | `/api/v1/positions/` | 채용 포지션 생성 | Company User |
| GET | `/api/v1/positions/` | 내 포지션 목록 | Company User |
| GET | `/api/v1/positions/{id}/` | 포지션 상세 | Company User |
| PATCH | `/api/v1/positions/{id}/` | 포지션 수정 | Company User |
| POST | `/api/v1/positions/{id}/activate/` | 포지션 활성화 (링크 생성) | Company User |
| POST | `/api/v1/positions/{id}/close/` | 포지션 마감 | Company User |

#### 포지션 생성 Request/Response

```json
// POST /api/v1/positions/
// Request
{
  "company_id": 1,
  "role_id": 3,
  "workflow_template_id": 5,
  "title": "콘텐츠 마케터 신입 채용",
  "description": "자사 SNS 채널 운영 인재 모집",
  "deadline": "2026-05-30T23:59:59Z",
  "max_applicants": 50,
  "evaluation_weights": {
    "accuracy": 30,
    "completeness": 25,
    "logic": 25,
    "communication": 20
  },
  "passing_score": 60
}

// Response 201
{
  "id": 1,
  "unique_link": "abc123xyz",
  "status": "draft",
  "apply_url": "https://worka.io/apply/abc123xyz",
  ...
}
```

### 3.4 WorkflowTemplate/Task API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| GET | `/api/v1/templates/` | Role별 기본 템플릿 목록 | Access Token |
| GET | `/api/v1/templates/{id}/` | 템플릿 상세 (Task 포함) | Access Token |
| POST | `/api/v1/templates/` | 기업 커스텀 템플릿 생성 | Company User |
| POST | `/api/v1/templates/generate/` | AI 기반 템플릿 생성 | Company User |

### 3.5 지원자 API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| GET | `/api/v1/apply/{link}/` | 채용 포지션 정보 (공개) | - |
| POST | `/api/v1/apply/{link}/start/` | 지원 시작 | Applicant User |
| GET | `/api/v1/applications/{id}/current-task/` | 현재 Task 조회 | Applicant User |
| POST | `/api/v1/applications/{id}/submit/` | Task 제출 | Applicant User |
| GET | `/api/v1/applications/{id}/feedback/` | AI 피드백 조회 | Applicant User |
| POST | `/api/v1/applications/{id}/finalize/` | 최종 제출 | Applicant User |

#### Task 제출 Request/Response

```json
// POST /api/v1/applications/1/submit/
// Request
{
  "task_id": 3,
  "content": {
    "type": "doc",
    "content": [
      {"type": "heading", "attrs": {"level": 2}, "content": [{"type": "text", "text": "인스타그램 콘텐츠 기획안"}]},
      {"type": "paragraph", "content": [{"type": "text", "text": "프레시마트 브랜드에 맞는 콘텐츠 3개를 기획했습니다."}]},
      {"type": "heading", "attrs": {"level": 3}, "content": [{"type": "text", "text": "콘텐츠 1: 계절 신선과일 릴스"}]},
      {"type": "paragraph", "content": [{"type": "text", "text": "타겟: 25-34세 건강 관심 여성..."}]},
      {"type": "image", "attrs": {"src": "https://s3.../attachment-uuid.png", "alt": "콘텐츠 레이아웃 예시"}}
    ]
  },
  "attachment_ids": [1, 2]
}

// Response 200
{
  "submission_id": 1,
  "attachments": [
    {"id": 1, "file_name": "기획안_참고자료.pdf", "file_type": "pdf", "file_size": 1048576},
    {"id": 2, "file_name": "레이아웃_시안.png", "file_type": "image", "file_size": 524288}
  ],
  "evaluation": {
    "scores": {
      "accuracy": 75,
      "completeness": 80,
      "logic": 70,
      "communication": 85
    },
    "total_score": 77.5,
    "feedback": "전반적으로 브랜드 톤앤매너를 잘 이해하고 있습니다. 다만 타겟 오디언스 분석이 구체적이지 않습니다.",
    "strengths": ["브랜드 이해도 높음", "비주얼 방향 구체적"],
    "improvements": ["타겟 세그먼트 명시 필요", "KPI 목표치 누락"]
  },
  "next_task": {
    "step_order": 2,
    "title": "콘텐츠 캘린더 작성"
  }
}
```

### 3.7 파일 업로드 API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| POST | `/api/v1/upload/presigned-url/` | S3 Presigned URL 발급 | Access Token |
| POST | `/api/v1/upload/complete/` | 업로드 완료 확인 + SubmissionAttachment 생성 | Access Token |

```json
// POST /api/v1/upload/presigned-url/
// Request
{
  "file_name": "기획안_참고자료.pdf",
  "mime_type": "application/pdf",
  "file_size": 1048576
}

// Response 200
{
  "presigned_url": "https://s3.ap-northeast-2.amazonaws.com/worka-uploads/...",
  "file_key": "submissions/2026/04/uuid-기획안_참고자료.pdf",
  "expires_in": 3600
}

// 프론트엔드: presigned_url로 PUT 요청하여 파일 직접 업로드

// POST /api/v1/upload/complete/
// Request
{
  "file_key": "submissions/2026/04/uuid-기획안_참고자료.pdf",
  "file_name": "기획안_참고자료.pdf",
  "mime_type": "application/pdf",
  "file_size": 1048576
}

// Response 201
{
  "id": 1,
  "file_url": "https://worka-uploads.s3.ap-northeast-2.amazonaws.com/submissions/2026/04/uuid-기획안_참고자료.pdf",
  "file_name": "기획안_참고자료.pdf",
  "file_type": "pdf",
  "file_size": 1048576
}
```

#### 파일 업로드 검증 규칙

```python
# core/validators.py

class FileUploadValidator:
    """업로드 파일 검증"""

    def validate(self, file_name: str, mime_type: str, file_size: int):
        # 1. MIME type 허용 여부
        if mime_type not in SubmissionAttachment.ALLOWED_MIME_TYPES:
            raise ValidationError(f"허용되지 않는 파일 형식: {mime_type}")

        # 2. 파일 크기 제한 (20MB)
        if file_size > SubmissionAttachment.MAX_FILE_SIZE:
            raise ValidationError("파일 크기는 20MB 이하만 가능합니다")

        # 3. 확장자-MIME 일치 여부
        ext = file_name.rsplit('.', 1)[-1].lower()
        if not self._is_ext_mime_match(ext, mime_type):
            raise ValidationError("파일 확장자와 형식이 일치하지 않습니다")
```

### 3.6 대시보드 API

| Method | Endpoint | 설명 | 인증 |
|--------|----------|------|------|
| GET | `/api/v1/dashboard/` | 기업 대시보드 요약 | Company User |
| GET | `/api/v1/dashboard/positions/{id}/ranking/` | 지원자 랭킹 | Company User |
| GET | `/api/v1/dashboard/applications/{id}/` | 지원자 상세 결과 | Company User |
| PATCH | `/api/v1/dashboard/applications/{id}/tag/` | 합격/불합격 태깅 | Company User |

#### 랭킹 Response

```json
// GET /api/v1/dashboard/positions/1/ranking/
{
  "position_title": "콘텐츠 마케터 신입 채용",
  "total_applicants": 23,
  "submitted": 18,
  "ranking": [
    {
      "application_id": 5,
      "applicant_name": "익명-A",
      "total_score": 85.2,
      "scores": {"accuracy": 90, "completeness": 85, "logic": 80, "communication": 85},
      "status": "evaluated",
      "tag": null,
      "submitted_at": "2026-05-15T14:30:00Z"
    },
    ...
  ]
}
```

---

## 4. AI 시스템 상세 설계

### 4.1 AI Service 구조

```
backend/apps/evaluations/services/
├── ai_evaluator.py          # 메인 평가 서비스
├── prompts/
│   ├── evaluation.py        # 평가 프롬프트 템플릿
│   ├── feedback.py          # 피드백 생성 프롬프트
│   └── task_generation.py   # Task 생성 프롬프트
└── validators.py            # AI 응답 검증
```

### 4.2 평가 프롬프트 설계

```python
# evaluations/services/prompts/evaluation.py

EVALUATION_SYSTEM_PROMPT = """
당신은 {role_name} 직무의 신입 채용 평가관입니다.
지원자의 제출물을 아래 기준에 따라 평가하세요.

## 평가 규칙 (반드시 준수)
1. 제출물에 실제로 작성된 내용만 평가하세요
2. 각 점수에 반드시 제출물의 원문을 인용하여 근거를 제시하세요
3. 인용할 내용이 없으면 해당 항목은 0점입니다
4. 추론이나 가정으로 점수를 부여하지 마세요
5. 지원자의 이름, 성별, 학력 등 개인정보는 무시하세요

## 평가 항목
{evaluation_criteria}

## 응답 형식 (JSON)
{response_format}
"""

EVALUATION_USER_PROMPT = """
## Task 정보
- 제목: {task_title}
- 맥락: {task_context}
- 지시사항: {task_instruction}
- 기대 산출물: {expected_output}

## 지원자 제출물 (본문)
{submission_content}

## 첨부파일 목록
{attachment_list}
※ 첨부파일은 파일명과 형식만 참고하세요. PDF/문서 내용은 텍스트 추출본이 포함됩니다.

위 제출물을 평가하고 지정된 JSON 형식으로 응답하세요.
"""

RESPONSE_FORMAT = {
    "scores": {
        "accuracy": {"score": "0-100", "evidence": "제출물 원문 인용"},
        "completeness": {"score": "0-100", "evidence": "제출물 원문 인용"},
        "logic": {"score": "0-100", "evidence": "제출물 원문 인용"},
        "communication": {"score": "0-100", "evidence": "제출물 원문 인용"}
    },
    "total_score": "가중 평균",
    "feedback": "200자 이내 종합 피드백",
    "strengths": ["강점 1", "강점 2"],
    "improvements": ["개선점 1", "개선점 2"]
}
```

### 4.3 AI Evaluator Service

```python
# evaluations/services/ai_evaluator.py

class AIEvaluator:
    """AI 기반 제출물 평가 서비스"""

    def evaluate(self, submission: Submission) -> EvaluationResult:
        """
        1. Task 정보 + 제출물 조합하여 프롬프트 생성
        2. AI API 호출 (JSON mode 강제)
        3. 응답 검증 (스키마 체크, 인용 확인)
        4. 가중치 적용하여 총점 계산
        5. Evaluation 레코드 저장
        """
        task = submission.task
        position = submission.application.hiring_position

        # 프롬프트 조립 (본문 plain text + 첨부파일 목록)
        attachment_list = self._format_attachments(submission.attachments.all())
        prompt = self._build_prompt(task, submission.content_text, attachment_list)

        # AI API 호출
        raw_response = self._call_ai(prompt)

        # 응답 검증
        validated = self._validate_response(raw_response)

        # 가중치 적용 총점
        total_score = self._calculate_weighted_score(
            validated['scores'],
            position.evaluation_weights
        )

        # 저장
        return Evaluation.objects.create(
            submission=submission,
            scores=validated['scores'],
            total_score=total_score,
            feedback=validated['feedback'],
            strengths=validated['strengths'],
            improvements=validated['improvements'],
            ai_model=self.model_name,
            ai_raw_response=raw_response
        )

    def _validate_response(self, response: dict) -> dict:
        """
        - 필수 필드 존재 여부
        - 점수 범위 (0~100)
        - evidence 필드에 실제 인용 존재 여부
        - 인용 없는 항목은 0점 처리
        """
        ...

    def _calculate_weighted_score(self, scores: dict, weights: dict) -> float:
        """가중 평균 계산. weights 합계는 100"""
        total = sum(
            scores[key]['score'] * (weights.get(key, 25) / 100)
            for key in scores
        )
        return round(total, 1)
```

### 4.4 평가 일관성 보장

```python
# 동일 제출물 재평가 → 편차 확인
class ConsistencyChecker:
    VARIANCE_THRESHOLD = 10  # 10% 이상 편차 시 3차 평가

    def check_and_evaluate(self, submission):
        eval_1 = self.evaluator.evaluate(submission)
        eval_2 = self.evaluator.evaluate(submission)

        variance = abs(eval_1.total_score - eval_2.total_score)

        if variance > self.VARIANCE_THRESHOLD:
            eval_3 = self.evaluator.evaluate(submission)
            # 3개 중 중간값 채택
            return self._pick_median(eval_1, eval_2, eval_3)

        # 편차 작으면 첫 번째 평가 채택
        return eval_1
```

---

## 5. 인증/권한 설계

### 5.1 인증 방식 (사용자 유형별 분리)

| 사용자 | 인증 방식 | 이유 |
|--------|----------|------|
| **기업** | 이메일/비밀번호 + JWT | 기업 담당자 계정 관리, 반복 로그인 |
| **지원자** | PortOne 본인인증 V2 + JWT | 실명 확인 필수, 중복 지원 방지 (CI 기반) |

### 5.2 기업 인증 흐름

```
[이메일/비밀번호 회원가입 또는 로그인]
     │
     ▼
Access Token (1시간) + Refresh Token (7일) 발급
     │
     ▼
[API 요청] Authorization: Bearer {access_token}
     │
     ├─ 유효 → 요청 처리
     │
     └─ 만료 → Refresh Token으로 갱신
              │
              ├─ 유효 → 새 Access Token 발급
              └─ 만료 → 재로그인 필요
```

### 5.3 지원자 인증 흐름 (PortOne 본인인증 V2)

```
[채용 링크 클릭] → 포지션 정보 확인
     │
     ▼
[POST /auth/applicant/init-verify/]
     │  → identityVerificationId 생성
     ▼
[프론트엔드: PortOne.requestIdentityVerification()]
     │  → 본인인증 팝업 (다날/KCP/KG이니시스)
     │
     ├─ PASS 인증
     ├─ 카카오 인증
     ├─ 네이버 인증
     └─ 통신사 인증
     │
     ▼
[본인인증 완료 → 프론트엔드 콜백 수신]
     │  → identityVerificationId를 백엔드로 전달
     ▼
[POST /auth/applicant/complete-verify/]
     │  → PortOne REST API로 인증 결과 조회
     │  → CI/DI + 실명 + 생년월일 + 성별 + 휴대폰번호
     │
     ├─ CI 기존 존재 → 기존 User 매칭 (재지원 감지)
     └─ CI 신규 → User 자동 생성
     │
     ▼
Access Token (1시간) + Refresh Token (7일) 발급
     │
     ▼
지원 프로세스 진입

※ 모바일: redirectUrl로 리다이렉트 방식 처리
```

#### PortOne 본인인증 연동 설계

```python
# apps/accounts/services.py
import httpx

class PortOneIdentityService:
    """PortOne 본인인증 V2 API 연동 서비스"""

    BASE_URL = "https://api.portone.io"

    def __init__(self):
        self.api_secret = settings.PORTONE_API_SECRET
        self.store_id = settings.PORTONE_STORE_ID
        self.channel_key = settings.PORTONE_IDENTITY_CHANNEL_KEY

    def _get_headers(self):
        return {
            "Authorization": f"PortOne {self.api_secret}",
            "Content-Type": "application/json"
        }

    def init_verification(self, position_link: str) -> dict:
        """본인인증 초기화 → identityVerificationId 생성"""
        verification_id = f"iv_worka_{position_link}_{int(time.time())}"
        return {
            "identity_verification_id": verification_id,
            "store_id": self.store_id,
            "channel_key": self.channel_key,
        }

    def get_verification_result(self, identity_verification_id: str) -> dict:
        """PortOne API에서 본인인증 결과 조회"""
        response = httpx.get(
            f"{self.BASE_URL}/identity-verifications/{identity_verification_id}",
            headers=self._get_headers()
        )
        response.raise_for_status()
        data = response.json()

        if data["status"] != "VERIFIED":
            raise ValueError("본인인증이 완료되지 않았습니다")

        verified = data["verifiedCustomer"]
        return {
            "ci": verified.get("ci"),
            "di": verified.get("di"),
            "name": verified["name"],
            "birth_date": verified.get("birthDate"),
            "gender": verified.get("gender"),
            "phone": verified.get("phoneNumber"),
        }

    def find_or_create_user(self, identity_data: dict) -> User:
        """CI 기반 사용자 조회 또는 생성"""
        user, created = User.objects.get_or_create(
            ci=identity_data["ci"],
            defaults={
                "username": f"applicant_{uuid4().hex[:8]}",
                "user_type": "applicant",
                "auth_method": "identity_verify",
                "real_name": identity_data["name"],
                "birth_date": identity_data["birth_date"],
                "gender": identity_data["gender"],
                "phone": identity_data["phone"],
                "di": identity_data.get("di", ""),
                "is_identity_verified": True,
                "identity_verified_at": timezone.now(),
            }
        )
        return user
```

### 5.4 권한 체계

```python
# core/permissions.py

class IsCompanyUser(BasePermission):
    """기업 사용자만 접근"""
    def has_permission(self, request, view):
        return request.user.user_type == 'company'

class IsApplicantUser(BasePermission):
    """지원자만 접근"""
    def has_permission(self, request, view):
        return request.user.user_type == 'applicant'

class IsPositionOwner(BasePermission):
    """해당 포지션의 소유 기업만 접근"""
    def has_object_permission(self, request, view, obj):
        return obj.company.owner == request.user
```

| API 그룹 | 권한 |
|----------|------|
| Industry/Role 조회 | 로그인 사용자 |
| 포지션 CRUD | Company User + 소유자 |
| 채용 링크 정보 조회 | 비로그인 허용 |
| 지원/제출 | Applicant User |
| 대시보드 | Company User + 포지션 소유자 |

---

## 6. 프론트엔드 화면 설계

### 6.1 라우팅 구조

```
/ (랜딩 페이지)
├── /login                              # 기업 로그인
├── /signup                             # 기업 회원가입
│
├── /company (기업 전용 - Layout: 사이드바)
│   ├── /company/dashboard          # 대시보드 홈
│   ├── /company/positions          # 포지션 목록
│   ├── /company/positions/new      # 포지션 등록 (스텝 위자드)
│   ├── /company/positions/[id]     # 포지션 상세/편집
│   ├── /company/results/[positionId]           # 지원자 랭킹
│   └── /company/results/[positionId]/[appId]   # 지원자 상세
│
└── /apply/[link] (지원자 전용 - Layout: 클린)
    ├── /apply/[link]               # 랜딩 (포지션 소개)
    ├── /apply/[link]/briefing      # 직무 브리핑
    ├── /apply/[link]/task/[step]   # Task 수행
    ├── /apply/[link]/feedback      # AI 피드백 확인
    └── /apply/[link]/complete      # 완료
```

### 6.2 주요 화면 상세

#### 기업 - 포지션 등록 (스텝 위자드)

```
Step 1: 기본 정보
┌──────────────────────────────────────┐
│  Industry  [이커머스      ▼]         │
│  Role      [콘텐츠 마케터  ▼]         │
│  포지션명   [________________]        │
│  설명      [________________]        │
│                          [다음 →]    │
└──────────────────────────────────────┘

Step 2: Task 템플릿 선택
┌──────────────────────────────────────┐
│  ○ Worka 기본 템플릿 (추천)           │
│    "콘텐츠 마케터 실무 검증 v1"       │
│    Task 3개 | 예상 90분               │
│                                      │
│  ○ 직접 만들기                       │
│                          [다음 →]    │
└──────────────────────────────────────┘

Step 3: 평가 기준
┌──────────────────────────────────────┐
│  정확도      [━━━━━━━━━━] 30%        │
│  완성도      [━━━━━━━━] 25%          │
│  논리성      [━━━━━━━━] 25%          │
│  커뮤니케이션 [━━━━━━] 20%            │
│                                      │
│  통과 기준:  [60] 점 이상             │
│                          [다음 →]    │
└──────────────────────────────────────┘

Step 4: 배포 설정
┌──────────────────────────────────────┐
│  마감일     [2026-05-30]             │
│  최대 인원  [50명]                    │
│                                      │
│  채용 링크 미리보기:                  │
│  https://worka.io/apply/abc123xyz    │
│                                      │
│                     [생성 완료 ✓]     │
└──────────────────────────────────────┘
```

#### 기업 - 결과 대시보드

```
┌──────────────────────────────────────────────────────┐
│  콘텐츠 마케터 신입 채용                              │
│  지원: 23명 | 완료: 18명 | 마감: 2026-05-30          │
├──────────────────────────────────────────────────────┤
│  [전체] [합격] [면접] [불합격] [미분류]    [검색...]   │
├──┬───────┬──────┬──────┬──────┬───────┬──────────────┤
│# │ 지원자 │ 총점  │정확도│완성도│논리성 │ 상태         │
├──┼───────┼──────┼──────┼──────┼───────┼──────────────┤
│1 │익명-A │ 85.2 │ 90   │ 85   │ 80    │ ○ 면접대상   │
│2 │익명-B │ 82.1 │ 85   │ 80   │ 82    │ ○ 미분류     │
│3 │익명-C │ 77.5 │ 75   │ 80   │ 70    │ ○ 미분류     │
│..│       │      │      │      │       │              │
└──┴───────┴──────┴──────┴──────┴───────┴──────────────┘
```

#### 지원자 - Task 수행

```
┌──────────────────────────────────────────────────────┐
│  Step 1 of 3                    ━━━━━━━━━━░░░ 33%   │
├──────────────────────────────────────────────────────┤
│                                                      │
│  📋 맥락                                             │
│  당신은 "프레시마트"의 콘텐츠 마케터입니다.            │
│  프레시마트는 20~30대를 타겟으로 한 신선식품            │
│  이커머스 브랜드입니다. 인스타그램 팔로워 1.2만명.      │
│                                                      │
│  ✏️ 지시사항                                         │
│  프레시마트의 인스타그램에 올릴 콘텐츠 3개를            │
│  기획하세요. 각 콘텐츠에 대해 아래 항목을 작성하세요:   │
│  - 콘텐츠 주제 / 타겟 오디언스 / 비주얼 방향          │
│  - 캡션 초안 / 예상 KPI                              │
│                                                      │
│  ┌────────────────────────────────────────────────┐  │
│  │ [B] [I] [U] [H1][H2][H3] [•] [1.] [—] [📷] [🔗]│  │
│  ├────────────────────────────────────────────────┤  │
│  │                                                │  │
│  │  인스타그램 콘텐츠 기획안                       │  │
│  │  ═══════════════════════                       │  │
│  │                                                │  │
│  │  콘텐츠 1: 계절 신선과일 릴스                   │  │
│  │  ──────────────────────                        │  │
│  │  타겟: 25-34세 건강 관심 여성                   │  │
│  │  비주얼: 과일 클로즈업 + 텍스트 오버레이        │  │
│  │                                                │  │
│  │  [📷 레이아웃_시안.png]  ← 인라인 이미지       │  │
│  │                                                │  │
│  │  (Tiptap 리치 텍스트 에디터)                    │  │
│  │  블로그처럼 자유롭게 작성 가능                   │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  📎 첨부파일                                         │
│  ┌────────────────────────────────────────────────┐  │
│  │  ┌──────────┐ ┌──────────┐                     │  │
│  │  │ 📄 기획안 │ │ 📊 데이터│     [+ 파일 추가]  │  │
│  │  │ _참고.pdf │ │ _분석.xlsx│     또는 드래그    │  │
│  │  │ 1.0MB    │ │ 0.5MB    │                     │  │
│  │  │    [✕]   │ │    [✕]   │                     │  │
│  │  └──────────┘ └──────────┘                     │  │
│  │  허용: PDF, DOCX, PPTX, XLSX, 이미지 | 최대 20MB │ │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│                              [제출하기 →]             │
└──────────────────────────────────────────────────────┘
```

---

## 7. 구현 순서

### Phase 1: 기반 구축

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 1-1 | Django 프로젝트 초기화 | `backend/config/` | P0 |
| 1-2 | User 모델 (AbstractUser 확장) | `apps/accounts/models.py` | P0 |
| 1-3 | JWT 인증 (SimpleJWT) | `apps/accounts/views.py` | P0 |
| 1-4 | Next.js 프로젝트 초기화 | `frontend/` | P0 |
| 1-5 | API 클라이언트 설정 | `frontend/src/lib/api.ts` | P0 |
| 1-6 | 로그인/회원가입 UI | `frontend/src/app/(auth)/` | P0 |

### Phase 2: 핵심 도메인

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 2-1 | Industry/Role 모델 + API | `apps/industries/` | P0 |
| 2-2 | Industry/Role 시드 데이터 | `fixtures/industries.json` | P0 |
| 2-3 | Company 모델 + API | `apps/companies/` | P0 |
| 2-4 | WorkflowTemplate/Task 모델 + API | `apps/workflows/` | P0 |
| 2-5 | 기본 Task 템플릿 시드 데이터 | `fixtures/templates.json` | P0 |

### Phase 3: 기업 플로우

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 3-1 | HiringPosition 모델 + API | `apps/companies/` | P0 |
| 3-2 | 포지션 등록 위자드 UI | `frontend/src/app/(company)/positions/new/` | P0 |
| 3-3 | 채용 링크 생성 로직 | `apps/companies/services.py` | P0 |
| 3-4 | 기업 대시보드 UI | `frontend/src/app/(company)/dashboard/` | P0 |

### Phase 4: 지원자 플로우

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 4-1 | Application/Submission 모델 + API | `apps/applications/` | P0 |
| 4-2 | 채용 링크 랜딩 페이지 | `frontend/src/app/apply/[link]/` | P0 |
| 4-3 | 직무 브리핑 UI | `frontend/src/app/apply/[link]/briefing/` | P0 |
| 4-4 | Task 수행 UI | `frontend/src/app/apply/[link]/task/[step]/` | P0 |

### Phase 5: AI 평가

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 5-1 | Evaluation 모델 | `apps/evaluations/models.py` | P0 |
| 5-2 | AI Evaluator 서비스 | `apps/evaluations/services/ai_evaluator.py` | P0 |
| 5-3 | 평가 프롬프트 템플릿 | `apps/evaluations/services/prompts/` | P0 |
| 5-4 | 피드백 화면 UI | `frontend/src/app/apply/[link]/feedback/` | P0 |

### Phase 6: 대시보드 & 마무리

| # | 작업 | 파일 | 우선순위 |
|---|------|------|----------|
| 6-1 | 결과 대시보드 API | `apps/evaluations/views.py` | P0 |
| 6-2 | 지원자 랭킹 UI | `frontend/src/app/(company)/results/` | P0 |
| 6-3 | 지원자 상세 결과 UI | `frontend/src/app/(company)/results/[positionId]/[appId]/` | P0 |
| 6-4 | 합격/불합격 태깅 기능 | `frontend/src/components/company/` | P0 |
| 6-5 | Django Admin 설정 | `apps/*/admin.py` | P1 |

---

## 8. 환경 구성

### 8.1 개발 환경

```yaml
# docker-compose.yml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: worka
      POSTGRES_USER: worka
      POSTGRES_PASSWORD: worka_dev
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build: ./backend
    command: python manage.py runserver 0.0.0.0:8000
    environment:
      DATABASE_URL: postgres://worka:worka_dev@db:5432/worka
      DJANGO_SETTINGS_MODULE: config.settings.local
      AI_API_KEY: ${AI_API_KEY}
    ports:
      - "8000:8000"
    volumes:
      - ./backend:/app
    depends_on:
      - db

volumes:
  postgres_data:
```

### 8.2 환경 변수

```
# backend/.env
DATABASE_URL=postgres://worka:worka_dev@localhost:5432/worka
DJANGO_SECRET_KEY=your-secret-key
DJANGO_DEBUG=True
AI_API_KEY=sk-...
AI_MODEL=claude-sonnet-4-6
CORS_ALLOWED_ORIGINS=http://localhost:3000
JWT_ACCESS_TOKEN_LIFETIME=60      # minutes
JWT_REFRESH_TOKEN_LIFETIME=10080  # minutes (7 days)

# PortOne 본인인증 V2
PORTONE_API_SECRET=your-portone-api-secret
PORTONE_STORE_ID=your-store-id
PORTONE_IDENTITY_CHANNEL_KEY=your-channel-key

# AWS S3 (파일 업로드)
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_STORAGE_BUCKET_NAME=worka-uploads
AWS_S3_REGION_NAME=ap-northeast-2

# frontend/.env.local
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1
```

### 8.3 주요 의존성

```
# backend/requirements.txt
Django==5.1
djangorestframework==3.15
djangorestframework-simplejwt==5.4
django-cors-headers==4.6
psycopg2-binary==2.9
anthropic==0.42        # Claude API
httpx==0.28           # PortOne API 호출
django-storages==1.14  # S3 파일 관리
boto3==1.35            # AWS S3 SDK (Presigned URL)
gunicorn==23.0
python-dotenv==1.0

# frontend/package.json
next: ^15
react: ^19
typescript: ^5
axios: ^1.7                    # API 클라이언트
@portone/browser-sdk: ^0.0.11  # PortOne 본인인증 SDK
@tiptap/react: ^2.10           # 리치 텍스트 에디터
@tiptap/starter-kit: ^2.10     # 기본 확장 (Bold, Italic, Heading, List 등)
@tiptap/extension-image: ^2.10 # 이미지 삽입 확장
@tiptap/extension-link: ^2.10  # 링크 삽입 확장
@tiptap/extension-placeholder: ^2.10  # 플레이스홀더
```

---

## 9. 미확정 사항 (Plan에서 이관)

| # | 항목 | 설계 의견 | 구현 영향 |
|---|------|----------|----------|
| 1 | 재제출 허용 여부 | C) 기업이 선택 추천. HiringPosition에 `allow_resubmit` 필드 추가 | Submission.version 필드로 이미 대응 가능 |
| 2 | 시간 제한 | B) 전체 마감일만 (MVP). Task별 시간 제한은 후순위 | Task.time_limit_minutes는 nullable로 이미 설계됨 |
| 3 | 프론트엔드 UI 라이브러리 | 구현 시작 전 확정 필요 | 모든 컴포넌트에 영향 |
