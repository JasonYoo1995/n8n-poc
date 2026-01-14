# n8n PoC: AI 기반 자동 개발 파이프라인

**비개발자(기획자)가 Notion에 글을 쓰면 → AI가 자동으로 코드를 생성하는 시스템**

---

## 🎯 핵심 개념

```
기획자가 Notion에 작성
  "거래 내역에 카테고리 필드 추가하고 싶어요"
        ↓
AI가 자동으로 코드 생성
        ↓
개발자가 리뷰 & 승인
        ↓
자동 배포 & 모든 문서 동기화
```

---

## 📊 전체 프로세스

```mermaid
graph TD
    A[기획자: Notion 기획서 작성] --> B[n8n: 변경 감지]
    B --> C[AI: 기획 분석]
    C --> D[AI: Backend 코드 생성]
    C --> E[AI: Frontend 코드 생성]
    C --> F[AI: DB Migration 생성]
    D --> G[GitHub: PR 생성]
    E --> G
    F --> G
    G --> H[개발자: 리뷰 & 승인]
    H --> I[자동 배포]
    I --> J[Notion/Confluence/Jira 자동 동기화]
```

---

## 🎮 사용 방법 (기획자 관점)

### 1단계: Notion에 기획서 작성 (5분)

```
Notion 기획 Database에서:
- 제목: "거래 내역 카테고리 추가"
- 유형: "기능 추가"
- 상태: "검토 대기" ← 이거 선택하면 자동 시작!
- 설명: 사용자가 거래 등록 시 카테고리를 선택할 수 있게...
```

### 2단계: AI가 자동 작업 (10분)

```
[자동 실행]
✅ 기획 의도 분석
✅ Backend 코드 생성 (Spring Boot)
✅ Frontend 코드 생성 (Next.js)
✅ DB Migration SQL 생성
✅ GitHub PR 2개 생성
✅ Notion 상태 → "개발 리뷰"
```

### 3단계: 개발자 리뷰 (20분)

```
Slack 알림 받음
  ↓
GitHub PR 확인
  ↓
AI 생성 코드 검토
  ↓
Approve & Merge
```

### 4단계: 자동 배포 & 동기화 (5분)

```
[자동 실행]
✅ CI/CD 배포
✅ Notion → "완료"
✅ Confluence 명세서 생성
✅ Jira 티켓 Close
✅ Slack 전체 공지
```

**총 소요 시간**: 기존 2주 → **40분** 🚀

---

## 🏗️ 시스템 구조

### PoC 대상 프로젝트

- **Backend**: [gagyeboo-backend](https://github.com/JasonYoo1995/gagyeboo-backend) (Spring Boot)
- **Frontend**: [gagyeboo-frontend](https://github.com/JasonYoo1995/gagyeboo-frontend) (Next.js)

### PoC 전용 Repository (AI 작업용)

- **gagyeboo-backend-poc** (원본 Clone, 여기서 모든 작업)
- **gagyeboo-frontend-poc** (원본 Clone, 여기서 모든 작업)

⚠️ **원본 Repository는 건드리지 않습니다!**

---

## 🔧 기술 스택

### 자동화
- **n8n**: 워크플로우 자동화 플랫폼

### AI
- **Claude API (Sonnet 4)**: 코드 생성 및 분석

### 연동 서비스
- **GitHub API**: 코드 관리
- **Notion API**: 기획서 관리
- **Confluence API**: 명세서 자동 생성
- **Jira API**: 티켓 관리
- **Slack API**: 알림

---

## 📁 프로젝트 구조

```
n8n-poc/
├── README.md                    # 프로젝트 개요 (현재 파일)
├── setup-guide.md               # 환경 셋업 가이드
│
├── workflows/                   # n8n 워크플로우 (JSON)
│   ├── 00-clone-repos.json     # PoC Repo 초기 생성 (1회만)
│   ├── 01-notion-monitor.json  # 기획서 모니터링
│   ├── 02-backend-gen.json     # Backend 코드 생성
│   ├── 03-frontend-gen.json    # Frontend 코드 생성
│   ├── 04-migration.json       # DB Migration 생성
│   └── 05-sync-docs.json       # 문서 통합 동기화
│
├── notion-templates/            # Notion 템플릿
│   ├── planning-db.md          # 기획 Database 스키마
│   └── planning-page.md        # 기획서 작성 템플릿
│
└── prompts/                     # AI 프롬프트
    ├── analyze-planning.txt    # 기획 분석
    ├── generate-backend.txt    # Backend 생성
    ├── generate-frontend.txt   # Frontend 생성
    └── generate-migration.txt  # Migration 생성
```

---

## 🚀 Quick Start

### 1. 사전 준비

- [ ] n8n 설치 (Docker 권장)
- [ ] GitHub Personal Access Token 발급
- [ ] Notion Integration Token 발급
- [ ] Claude API Key 발급
- [ ] Slack Webhook URL 생성 (선택)

### 2. PoC Repository 생성 (1회만)

**수동 생성**:
```
1. GitHub에서 Fork
   - gagyeboo-backend → gagyeboo-backend-poc
   - gagyeboo-frontend → gagyeboo-frontend-poc

2. Private으로 설정
```

**또는 n8n으로 자동 생성**:
```
workflows/00-clone-repos.json Import
  ↓
Execute Workflow (1회만)
  ↓
PoC Repo 자동 생성 완료!
```

### 3. Workflows Import

```
n8n 접속 (http://localhost:5678)
  ↓
Workflows → Import from File
  ↓
workflows/*.json 순서대로 Import
  ↓
Credentials 설정 (GitHub, Notion, Claude)
```

### 4. Notion Database 생성

`notion-templates/planning-db.md` 참고하여 Database 생성

### 5. 테스트 실행

```
Notion에 테스트 기획서 작성
  ↓
상태: "검토 대기"
  ↓
1분 이내 자동 시작!
```

---

## 💰 예상 비용

### PoC 기간 (2주)
- **Claude API**: ~$10
- **n8n**: 무료 (Self-hosted)
- **GitHub/Notion/Jira API**: 무료

**총 비용**: ~$10

### 본격 운영 (월)
- **Claude API**: ~$25 (월 20개 기능 기준)
- **n8n Cloud**: $20 (선택)

**월 총 비용**: ~$50

**팀원 1명 인건비 절감**: $5,000+/월  
**ROI**: 10,000%+ 🚀

---

## 📊 성과 측정

### 개발 속도
- **Before**: 기획 → 개발 → 배포 (2주)
- **After**: 기획 → AI → 리뷰 → 배포 (2일)
- **개선**: **85% 단축**

### 문서 동기화
- **Before**: 수동으로 Notion/Confluence/Jira 각각 작성 (3시간)
- **After**: 자동 동기화 (0분)
- **개선**: **100% 자동화**

### 비개발자 참여
- **Before**: 기획자는 기획만, 개발자만 코딩
- **After**: 기획자가 직접 서비스 기능 추가 가능
- **개선**: **팀 역량 확장**

---

## ✅ 핵심 장점

### 1. 비개발자도 개발 참여
```
기획자가 자연어로 요청
  ↓
AI가 코드로 변환
  ↓
개발자는 검증만
```

### 2. 모든 문서 자동 동기화
```
Notion ↔ GitHub ↔ Confluence ↔ Jira
(더 이상 수동 작성 불필요!)
```

### 3. 빠른 실험/검증
```
아이디어 → PoC Repo에서 테스트 → 검증 후 적용
(원본 코드 안전!)
```

---

## ⚠️ 주의사항

### 안전성
- ✅ 원본 Repository는 절대 건드리지 않음
- ✅ PoC Repository에서만 작업
- ✅ 개발자 리뷰 필수
- ✅ CI/CD 테스트 통과 후 배포

### 품질 관리
- AI 생성 코드는 **초안**입니다
- 개발자가 **반드시 리뷰**해야 합니다
- 보안/성능 이슈는 **수동 검증** 필요

### 제한사항
- 복잡한 비즈니스 로직은 AI가 완벽히 생성 못할 수 있음
- 레거시 코드와의 통합은 추가 작업 필요
- 초기 셋업에 학습 곡선 존재

---

## 📅 PoC 2주 일정

### Week 1: 기본 Pipeline 구축

**Day 1-2** (환경 셋업)
- [ ] n8n 설치
- [ ] PoC Repository 생성
- [ ] API 토큰 발급
- [ ] Notion Database 구축

**Day 3-4** (Core Workflows)
- [ ] Workflow 1: 기획서 모니터링
- [ ] Workflow 2: Backend 코드 생성
- [ ] Workflow 3: Frontend 코드 생성

**Day 5** (테스트)
- [ ] 간단한 기능 추가 테스트
- [ ] End-to-End 검증

### Week 2: 통합 & 최적화

**Day 1-2** (문서 동기화)
- [ ] Workflow 4: DB Migration
- [ ] Workflow 5: Confluence/Jira 연동

**Day 3-4** (실전 테스트)
- [ ] 실제 기획서로 기능 추가
- [ ] 개발자 리뷰 프로세스 검증

**Day 5** (결과 정리)
- [ ] 성과 측정
- [ ] 팀 데모
- [ ] 본격 도입 여부 결정

---

## 🔗 다음 단계

1. **setup-guide.md** 읽고 환경 구축
2. Notion Database 생성
3. Workflows Import
4. 첫 기획서 작성 & 테스트
5. 팀 피드백 수집

---

## 🎯 Re:Platform 팀 적용 시나리오

PoC 성공 후:
1. GitLab으로 전환 (보안 정책 협의)
2. 팀 전체 Notion Workspace 연동
3. 실제 프로젝트 50-500개 적용
4. 사내 서버(EC2)에 n8n 배포

---

## 📝 FAQ

**Q1. 원본 코드가 망가지면 어떡하죠?**  
A. 원본은 절대 건드리지 않습니다. PoC Repository에서만 작업합니다.

**Q2. AI가 잘못된 코드를 만들면?**  
A. 개발자가 반드시 리뷰합니다. PR 승인 없이는 배포 안 됩니다.

**Q3. 비용이 얼마나 드나요?**  
A. PoC는 $10, 운영은 월 $50 정도입니다. 인건비 대비 0.1% 수준입니다.

**Q4. 기획자가 정말 코드를 만들 수 있나요?**  
A. 네! 자연어로 요청하면 AI가 코드로 변환합니다.

**Q5. 회사 보안 정책은?**  
A. PoC는 개인 GitHub으로 검증 후, 팀 도입 시 사내 정책에 맞게 조정합니다.

---

**문서 작성**: 2026-01-14 (UTC+9)  
**작성자**: 유경원 (jason95)  
**버전**: 1.0  
**프로젝트**: Re:Platform 팀 n8n 자동화 PoC
