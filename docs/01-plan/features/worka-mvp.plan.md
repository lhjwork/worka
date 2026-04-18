# Worka MVP Plan

## Executive Summary

| 항목 | 내용 |
|------|------|
| Feature | Worka MVP - 신입 채용 검증 플랫폼 |
| 시작일 | 2026-04-18 |
| 목표 | B2B 파일럿 기업 3~5개사 확보 |

| 관점 | 설명 |
|------|------|
| **Problem** | 기업은 신입 지원자의 실무 능력을 면접만으로 검증할 수 없고, 채용 미스매치 비용이 크다 |
| **Solution** | Role 기반 실무 Task를 수행하게 하여 채용 전 실행 능력을 검증하는 B2B 플랫폼 |
| **Function UX Effect** | 기업: 5분 세팅 → 채용 링크 배포 → AI 스크리닝 대시보드 확인. 지원자: 링크 클릭 → 실무 Task 수행 → AI 피드백 → 제출 |
| **Core Value** | 이력서 기반 채용을 실행 기반 채용으로 전환하여 채용 정확도를 높이고, 신입에게 증명 기회를 제공 |

---

## 1. 제품 개요

### 1.1 제품 정의

Worka는 **Company Simulation & AI Work Execution Platform**이다.

- 기업이 채용 포지션을 등록하면, 해당 Role에 맞는 실무 Task가 생성된다
- 지원자는 채용 링크를 통해 접속하여 Task를 수행한다
- AI Manager가 제출물을 평가하고 피드백을 제공한다
- 기업은 대시보드에서 지원자별 수행 결과를 확인하고 채용 의사결정을 한다

### 1.2 핵심 원칙

- **Experience Execution System**: 교육이 아닌 실행
- **Role-based Work Simulation**: Industry × Role 기반 구조
- **Pre-hiring Verification**: 채용 전 검증 인프라
- **B2B-First**: 기업이 구직자를 데려오는 구조

### 1.3 MVP 범위 결정 기준

- 신입 채용 전용 (경력직 제외)
- 첫 파일럿 기업의 채용 포지션이 MVP Role
- 기업의 시간 투자 최소화 ("5분 안에 세팅 완료")

---

## 2. 타겟 사용자

### 2.1 Primary: 기업 (B2B)

| 항목 | 정의 |
|------|------|
| 대상 | 신입 채용을 진행하는 스타트업~중견기업 |
| 페인포인트 | 이력서/면접만으로 신입의 실무 능력을 판단할 수 없음 |
| 기대 가치 | 채용 전에 지원자의 실제 업무 수행 능력을 검증 |
| 구매 결정자 | HR 담당자, 팀 리드, CTO 등 (초기에는 고정하지 않음) |

### 2.2 Secondary: 구직자 (신입)

| 항목 | 정의 |
|------|------|
| 대상 | 경력이 없는 신입 구직자 |
| 진입 경로 | 기업이 발송한 채용 링크를 통해 유입 (Worka 자체 마케팅 불필요) |
| 기대 가치 | 실무를 경험하고, 역량을 증명할 기회 |

---

## 3. 핵심 구조

### 3.1 시스템 구조 (Industry × Role 기반)

```
Industry (이커머스, SaaS, 콘텐츠 등)
  └─ Role (콘텐츠 마케터, 상품 운영자, 데이터 분석가 등)
       └─ Company (기업별 커스터마이징 - 선택적)
            └─ WorkflowTemplate (업무 흐름 정의)
                 └─ Task (개별 실행 단위)
```

### 3.2 4-Layer Architecture
ß
| Layer | 역할 | MVP 범위 |
|-------|------|----------|
| **Role Layer** | 직무 정의, 주요 업무, KPI, 필요 역량 | 파일럿 기업 포지션 1~3개 |
| **Simulation Layer** | 업무 할당, 단계별 실행 구조 | 멀티 스텝 워크플로우 |
| **AI Manager Layer** | 업무 지시, 피드백, 결과 평가 | Lv2 (맥락 기반 피드백 + 반복 개선 유도) |
| **Verification Layer** | 수행 능력 점수, 업무 정확도, 경험 로그 | 점수 + 평가 요약 |

---

## 4. 사용자 흐름

### 4.1 기업 플로우 (5단계)

```
① 채용 포지션 등록
   └─ Industry 선택
   └─ Role 선택
   └─ 채용 유형: 신입 (MVP 고정)

② Task 설정
   └─ Worka 기본 템플릿 사용 (빠른 시작) ← MVP 핵심
   └─ 또는 기업 자체 Task 업로드 (커스터마이징)

③ 평가 기준 설정
   └─ 자동 평가 항목 선택 (정확도, 완성도, 창의성 등)
   └─ 가중치 조정
   └─ 통과 기준 점수 설정

④ 채용 링크 생성 & 배포
   └─ 고유 URL 생성
   └─ 마감일, 최대 인원 설정

⑤ 결과 대시보드 확인
   └─ 지원자별 점수 랭킹
   └─ Task별 수행 결과 열람
   └─ AI 평가 요약 + 원본 제출물 확인
   └─ 합격/불합격/면접 대상 분류
```

### 4.2 지원자 플로우

```
① 채용 링크 클릭
② 가입/로그인
③ 직무 브리핑 확인 (Role 설명, 회사 소개)
④ Task 수행 (멀티 스텝)
   └─ 각 스텝: 맥락 제공 → 구체적 지시 → 산출물 제출
⑤ AI 피드백 수신
⑥ 수정/재제출 (허용 여부 - 미확정, 논의 필요)
⑦ 최종 제출
⑧ 완료 확인 (기업에 결과 자동 전달)
```

### 4.3 미확정 사항

| 항목 | 선택지 | 논의 필요 |
|------|--------|----------|
| 재제출 허용 여부 | A) 1회 제출 고정 / B) AI 피드백 후 수정 허용 / C) 기업이 선택 | 피드백 반영 능력도 평가 요소가 될 수 있음 |
| 시간 제한 | A) Task별 시간 제한 / B) 전체 마감일만 / C) 없음 | 실무 데드라인 시뮬레이션 관점 |

---

## 5. 핵심 기능 정의

### 5.1 Role System

| 항목 | 설명 |
|------|------|
| Role 정의 구조 | Industry → Role → 주요 업무 목록 → 핵심 KPI → 필요 역량 |
| Role → Task 연결 | 하나의 Role에 1개의 WorkflowTemplate, Template 내 3~5개 Task |
| MVP 대상 Role | 파일럿 기업 포지션 기반 (후보: 이커머스 MD, 콘텐츠 마케터, 데이터 분석가, 주니어 PM) |

**Worka에 적합한 Role 조건:**
- 업무 결과물이 문서/데이터로 나옴
- 정량 평가가 가능함
- 면접만으로 검증이 어려움

### 5.2 Task System

| 항목 | 설명 |
|------|------|
| Task 구조 | `맥락 제공 → 구체적 지시 → 산출물 명시` (신입 실행 수준) |
| 멀티 스텝 | 1개 Workflow = 3~5개 순차 Task |
| 난이도 | 신입 통일: "지시받고 실행할 수 있는 수준" |

**Task 설계 원칙 (신입 특화):**
```
❌ "마케팅 전략을 수립하세요" (전략 수준)
✅ "아래 브랜드 정보를 읽고, 인스타그램 콘텐츠 3개를 기획하세요" (실행 수준)

❌ "매출 데이터를 분석하세요" (범위 불명확)
✅ "아래 엑셀 데이터에서 매출 상위 5개 상품을 찾고, 이유를 정리하세요" (구체적 실행)
```

### 5.3 AI Manager System (Lv2)

| 항목 | 설명 |
|------|------|
| 역할 | 맥락 기반 피드백 + 반복 개선 유도 |
| 입력 | 지원자 제출물 + Task 정의 + 평가 기준 |
| 출력 | 구조화된 평가 점수 + 정성 피드백 |
| MVP 제외 | 동적 Task 생성, 상황 시뮬레이션 (Lv3) |

### 5.4 평가 시스템

| 항목 | 설명 |
|------|------|
| 점수 산정 | 평가 항목별 0~100점, 가중치 적용 종합 점수 |
| 기본 항목 | 정확도, 완성도, 논리성, 커뮤니케이션 |
| 기업 커스터마이징 | 항목 선택 + 가중치 조정 + 통과 기준 설정 |
| KPI 연동 | Role별 KPI와 Task 평가 항목 매핑 |

### 5.5 결과 대시보드

| 항목 | 설명 |
|------|------|
| 지원자 랭킹 | 종합 점수 기준 정렬 |
| 개별 상세 | Task별 점수, AI 평가 요약, 원본 제출물 |
| 분류 기능 | 합격 / 불합격 / 면접 대상 태깅 |
| 비교 | 지원자 간 항목별 비교 뷰 |

---

## 6. 데이터 모델 (초안)

### 6.1 핵심 엔티티

```
User
├── id, email, name, type (company | applicant), createdAt

Industry
├── id, name, description

Role
├── id, industryId, name, description, keyTasks[], kpis[], requiredSkills[]

Company
├── id, userId (owner), name, industry, description, logoUrl

WorkflowTemplate
├── id, roleId, companyId (nullable), name, description, taskCount, timeLimit

Task
├── id, workflowTemplateId, stepOrder, title, context, instruction
├── expectedOutput, evaluationCriteria[], maxScore

HiringPosition
├── id, companyId, roleId, workflowTemplateId, title
├── uniqueLink, deadline, maxApplicants, status, evaluationWeights{}

Application
├── id, hiringPositionId, userId (applicant), status, startedAt, submittedAt

Submission
├── id, applicationId, taskId
├── content (Tiptap JSON), contentHtml, contentText
├── submittedAt, version

SubmissionAttachment
├── id, submissionId, fileUrl, fileName, fileType, fileSize, mimeType

Evaluation
├── id, submissionId, scores{}, totalScore, aiFeedback, rawResponse

ExperienceLog
├── id, userId, applicationId, roleId, industryId
├── totalScore, completedAt, verified
```

### 6.2 엔티티 관계

```
Industry  1──N  Role
Role      1──N  WorkflowTemplate
Company   1──N  WorkflowTemplate (커스터마이징)
Company   1──N  HiringPosition
Role      1──N  HiringPosition
WorkflowTemplate 1──N Task

HiringPosition 1──N Application
User (applicant) 1──N Application
Application    1──N Submission
Task           1──N Submission
Submission     1──N SubmissionAttachment
Submission     1──1 Evaluation

User (applicant) 1──N ExperienceLog
Application      1──1 ExperienceLog
```

---

## 7. AI 시스템 설계

### 7.1 Role 기반 Task 생성

```
입력: Role 정의 (주요 업무, KPI, 필요 역량)
     + Industry 맥락
     + 난이도: 신입 (고정)

처리: LLM이 Role에 맞는 3~5개 실무 Task 생성
     각 Task는 [맥락 → 지시 → 산출물] 구조

출력: WorkflowTemplate + Task[]
```

### 7.2 Company 커스터마이징 적용

```
기본 Template (Worka 제공)
  + 기업 브랜드 정보 (이름, 산업, 제품)
  + 기업 업로드 자료 (선택)
  = 커스터마이징된 Task (기업 맥락 반영)
```

### 7.3 AI 평가 로직

```
입력: 지원자 제출물
     + Task 정의 (기대 산출물, 평가 기준)
     + 평가 항목별 루브릭

처리: 항목별 독립 평가 → 점수 + 근거
     구조화된 JSON 응답 강제

출력: {
  scores: { accuracy: 75, completeness: 80, logic: 70, communication: 85 },
  totalScore: 77.5,
  feedback: "구체적 개선 피드백",
  strengths: ["..."],
  improvements: ["..."]
}
```

### 7.4 프롬프트 설계 전략

| 전략 | 방법 |
|------|------|
| 일관성 | 구조화된 루브릭 + JSON 출력 강제 + Few-shot 예시 |
| 공정성 | 동일 Task에 대해 동일 평가 기준 적용 |
| 환각 방지 | 제출물 원문 기반 평가만 허용, 추론 금지 |
| 편향 제어 | 이름/성별/학교 등 개인정보 비식별 처리 후 평가 |

### 7.5 리스크 제어

| 리스크 | 대응 |
|--------|------|
| AI 환각 (없는 내용 평가) | 제출물 원문 인용 강제, 인용 없는 평가 항목 무효 처리 |
| 점수 불일치 | 동일 제출물 2회 평가 → 편차 10% 이상 시 3차 평가 |
| 잘못된 평가 | 기업 대시보드에 원본 제출물 항상 노출, AI 평가는 참고 자료 |

---

## 8. MVP 정의

### 8.1 MVP에 포함하는 기능

| 기능 | 설명 | 우선순위 |
|------|------|----------|
| 기업 회원가입/로그인 | 이메일 기반 | P0 |
| 채용 포지션 등록 | Industry → Role 선택, 신입 고정 | P0 |
| 기본 Task 템플릿 | Worka가 Role별 기본 Task 제공 | P0 |
| 채용 링크 생성 | 고유 URL 생성 + 마감일 설정 | P0 |
| 지원자 본인인증/로그인 | PortOne 본인인증(PASS/카카오/네이버 등) → 채용 링크 진입 | P0 |
| Task 수행 화면 | 리치 텍스트 에디터(Tiptap) + 파일 첨부(PDF/DOCX/이미지 등) | P0 |
| AI 평가 | 제출물(본문+첨부) 자동 채점 + 피드백 | P0 |
| 결과 대시보드 | 지원자 랭킹 + 개별 상세 | P0 |
| 평가 기준 커스터마이징 | 항목 선택 + 가중치 조정 | P1 |
| 기업 자체 Task 업로드 | 커스텀 Task 등록 | P1 |

### 8.2 MVP에서 제외하는 기능

| 기능 | 제외 이유 |
|------|----------|
| 경력직 채용 | 복잡도 증가, 신입 검증이 우선 |
| 구직자 자체 유입 (B2C) | B2B-First 전략 |
| 동적 Task 생성 (AI Lv3) | 기본 템플릿으로 충분 |
| 경험 로그 → 경력 변환 | 검증 체계 필요, 후순위 |
| 결제 시스템 | 파일럿은 수동 계약 |
| 지원자 간 협업/경쟁 | 단독 수행으로 시작 |

### 8.3 MVP Role 후보

첫 파일럿 기업의 포지션이 결정하지만, 영업 타겟팅 우선순위:

1. **이커머스 상품 운영자 (MD)** - Task가 구조적, 정량 평가 용이
2. **콘텐츠 마케터** - 결과물이 명확, 기업 수요 높음
3. **데이터 분석가** - 정량 평가 최적, 스킬 검증 명확
4. **주니어 PM** - 기획서 품질 평가 가능

---

## 9. 수익 모델

### 9.1 MVP 단계: 파일럿 프로그램

```
3개월 파일럿 - 월 30만원 (정식 출시 후 월 100만원 예정)

포함:
- 채용 포지션 3개까지
- 포지션당 지원자 무제한
- 전담 세팅 지원 (Worka팀 직접 지원)

파일럿 기업 혜택:
- 정식 출시 후 6개월 50% 할인
- 기능 요청 우선 반영
```

### 9.2 정식 출시 후 (예상)

| 플랜 | 가격 | 포함 |
|------|------|------|
| Starter | 월 50만원 | 포지션 3개, 월 50명 지원자 |
| Growth | 월 100만원 | 포지션 10개, 월 200명 지원자 |
| Enterprise | 협의 | 무제한, 전담 매니저, API 연동 |

### 9.3 가격 검증 방법

파일럿 기업에게 질문:
- "지금 채용 한 건에 얼마나 쓰고 계세요?"
- "채용 미스매치로 퇴사 시 비용이 얼마나 들었나요?"
- "이 도구에 월 얼마까지 쓸 의향이 있으세요?"

---

## 10. 리스크 및 대응 전략

| # | 리스크 | 영향도 | 대응 전략 |
|---|--------|--------|----------|
| 1 | **직무(Role) 정의 실패** - Task가 실무와 괴리 | 높음 | 파일럿 기업 현직자 인터뷰로 Task 검증. 기업 자체 Task 업로드 기능 제공 |
| 2 | **AI 평가 신뢰성 부족** - 기업이 AI 점수를 못 믿음 | 높음 | 원본 제출물 항상 노출. AI 평가는 1차 스크리닝, 최종은 기업 판단. 동일 제출물 재평가로 일관성 검증 |
| 3 | **기업 참여 부족** - 파일럿 기업 확보 실패 | 높음 | 무료 파일럿 → 저가 파일럿(30만원)으로 진입 장벽 낮춤. 채용 공고 사이트와 연동 제안 |
| 4 | **지원자 이탈** - Task 중간에 포기 | 중간 | Task를 3~5개 짧은 단위로 분리. 진행률 표시. 예상 소요시간 명시 |
| 5 | **데이터 부족** - Role별 평가 데이터 부족으로 AI 품질 저하 | 중간 | 초기에는 소수 Role에 집중. 파일럿 데이터로 평가 루브릭 개선 |
| 6 | **법적 리스크** - AI 기반 채용 평가의 공정성 문제 | 중간 | AI 평가는 "참고 자료"로 포지셔닝. 최종 결정은 기업. 개인정보 비식별 처리 |
| 7 | **경쟁사 진입** - 대형 채용 플랫폼이 유사 기능 출시 | 낮음 | Role 기반 Task 품질 + 기업별 커스터마이징 깊이로 차별화 |

---

## 11. 주요 화면 정의

### 11.1 기업 측

| 화면 | 핵심 요소 |
|------|----------|
| 대시보드 (홈) | 활성 포지션 목록, 지원자 현황 요약 |
| 포지션 등록 | Industry/Role 선택, Task 템플릿 선택/업로드 |
| 평가 기준 설정 | 항목 체크박스 + 가중치 슬라이더 + 통과 점수 |
| 채용 링크 관리 | URL 복사, QR, 마감일/인원 설정 |
| 결과 대시보드 | 지원자 랭킹 테이블, 필터/정렬, 상태 태깅 |
| 지원자 상세 | Task별 점수, AI 피드백, 원본 제출물 뷰어 |

### 11.2 지원자 측

| 화면 | 핵심 요소 |
|------|----------|
| 랜딩 (채용 링크) | 회사 소개, Role 설명, 예상 소요시간, 시작 버튼 |
| 본인인증 | PortOne 본인인증 (PASS/카카오/네이버 등) → 실명 확인 후 진입 |
| 직무 브리핑 | Role 상세, Task 개요, 주의사항 |
| Task 수행 | 스텝 진행바, 맥락/지시 영역, 리치 텍스트 에디터(Tiptap) + 파일 첨부 |
| 피드백 확인 | AI 피드백 내용, 점수 (재제출 허용 시: 수정 버튼) |
| 완료 | 제출 확인, 다음 단계 안내 |

---

## 12. 기술 스택

| 영역 | 기술 | 근거 |
|------|------|------|
| Frontend | Next.js (App Router) | SSR/SSG, SEO, 빠른 개발 |
| UI | 미정 (Design 단계에서 확정) | - |
| Backend | Django + Django REST Framework | Admin 패널, ORM, 인증 내장. 복잡한 엔티티 관계 처리에 강함 |
| Database | PostgreSQL | 관계형 데이터, Django 기본 지원 |
| Auth (기업) | Django Auth + SimpleJWT | 이메일/비밀번호 + JWT 기반 API 인증 |
| Auth (지원자) | PortOne 본인인증 V2 + SimpleJWT | 간편본인인증(다날/KCP/KG이니시스 통합) → JWT 발급 |
| AI | Claude API / OpenAI API | 평가 + 피드백 생성 |
| Storage | S3 호환 (django-storages) | 제출물 첨부파일 관리 |
| Frontend Hosting | Vercel | Next.js 최적화 배포 |
| Backend Hosting | AWS EC2 또는 Railway | Django 서버 배포 |

---

## 13. 성공 지표 (MVP)

| 지표 | 목표 | 측정 방법 |
|------|------|----------|
| 파일럿 기업 수 | 3~5개사 | 계약 체결 수 |
| 포지션당 지원자 완료율 | 70% 이상 | 시작 대비 최종 제출 비율 |
| 기업 만족도 | NPS 40 이상 | 파일럿 종료 후 설문 |
| AI 평가 신뢰도 | 기업 평가와 80% 이상 일치 | 기업의 수동 평가와 AI 평가 비교 |
| 유료 전환 의향 | 60% 이상 | 파일럿 종료 후 유료 전환 제안 시 수락률 |
