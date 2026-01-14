# 환경 셋업 가이드

n8n AI 자동화 파이프라인을 실행하기 위한 환경 구축 가이드입니다.

---

## 📋 목차

1. [n8n 설치](#1-n8n-설치)
2. [PoC Repository 생성](#2-poc-repository-생성)
3. [GitHub 설정](#3-github-설정)
4. [Notion 설정](#4-notion-설정)
5. [Claude API 설정](#5-claude-api-설정)
6. [Slack 설정](#6-slack-설정-선택)
7. [n8n Credentials 설정](#7-n8n-credentials-설정)
8. [Workflows Import](#8-workflows-import)

---

## 1. n8n 설치

### Option A: Docker로 설치 (권장)

```bash
# n8n 컨테이너 실행
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  --restart unless-stopped \
  n8nio/n8n

# 실행 확인
docker ps | grep n8n

# 접속
# http://localhost:5678
```

### Option B: npm으로 설치

```bash
# Node.js 18+ 필요
npm install n8n -g

# 실행
n8n start

# 접속
# http://localhost:5678
```

### 초기 설정

1. 브라우저에서 `http://localhost:5678` 접속
2. 계정 생성 (이메일, 비밀번호)
3. 워크스페이스 이름 설정

---

## 2. PoC Repository 생성

원본 Repository를 Clone하여 PoC 전용 Repository를 만듭니다.

### 방법 1: GitHub UI에서 Fork (수동)

1. **Backend Repository Fork**
   ```
   https://github.com/JasonYoo1995/gagyeboo-backend
   → Fork 버튼 클릭
   → Repository name: gagyeboo-backend-poc
   → Description: "PoC 전용 실험 Repository"
   → Create fork
   ```

2. **Frontend Repository Fork**
   ```
   https://github.com/JasonYoo1995/gagyeboo-frontend
   → Fork 버튼 클릭
   → Repository name: gagyeboo-frontend-poc
   → Create fork
   ```

3. **Private으로 설정 (권장)**
   ```
   Settings → General → Danger Zone
   → Change repository visibility → Make private
   ```

### 방법 2: n8n Workflow로 자동 생성

1. n8n에서 `workflows/00-clone-repos.json` Import
2. GitHub Credentials 설정
3. Execute Workflow (1회만)
4. PoC Repository 자동 생성 완료!

---

## 3. GitHub 설정

### Personal Access Token 발급

1. GitHub 로그인
2. Settings → Developer settings → Personal access tokens → Tokens (classic)
3. **Generate new token (classic)**
4. 설정:
   ```
   Note: n8n PoC Automation
   Expiration: 90 days (또는 No expiration)
   
   Select scopes:
   ✅ repo (전체)
   ✅ workflow
   ✅ write:packages
   ✅ read:packages
   ```
5. **Generate token**
6. 토큰 복사 (다시 볼 수 없으니 안전한 곳에 저장!)

### 토큰 저장

```
GitHub Personal Access Token: ghp_xxxxxxxxxxxxxxxxxxxx
```

---

## 4. Notion 설정

### Integration 생성

1. https://www.notion.so/my-integrations 접속
2. **+ New integration** 클릭
3. 설정:
   ```
   Name: n8n AI Automation
   Logo: (선택사항)
   Associated workspace: (본인 Workspace 선택)
   
   Capabilities:
   ✅ Read content
   ✅ Update content
   ✅ Insert content
   ```
4. **Submit** 클릭
5. **Integration Token (Internal)** 복사

### 기획 Database 생성

1. Notion에서 새 페이지 생성
2. Database → Table 선택
3. 이름: "기획 요청"
4. 속성 추가 (`notion-templates/planning-db.md` 참고):

| 속성명 | 타입 | 옵션 |
|--------|------|------|
| 제목 | Title | - |
| 상태 | Select | 검토대기, AI작업중, 개발리뷰, 완료 |
| 유형 | Select | 기능추가, 기능수정, 버그수정 |
| 설명 | Text | - |
| 우선순위 | Select | 긴급, 높음, 보통, 낮음 |
| 담당자 | Person | - |
| 생성일 | Created time | - |
| 완료일 | Date | - |
| Backend PR | URL | - |
| Frontend PR | URL | - |

5. **Database 공유**
   - Database 우측 상단 ⋮ → Add connections
   - "n8n AI Automation" Integration 선택

6. **Database ID 복사**
   ```
   Database URL:
   https://notion.so/xxxxx?v=yyyyy
                  ↑
                  이 부분이 Database ID (xxxxx)
   ```

### Notion 정보 저장

```
Notion Integration Token: secret_xxxxxxxxxxxxxxxxxxxx
Notion Database ID: xxxxxxxxxxxxxxxxxxxxx
```

---

## 5. Claude API 설정

### API Key 발급

1. https://console.anthropic.com 접속
2. 로그인 (Google/GitHub)
3. **Get API keys** 클릭
4. **Create Key** 클릭
5. 설정:
   ```
   Name: n8n PoC
   ```
6. API Key 복사

### 사용량 설정 (선택)

1. Settings → Billing
2. **Add credit** (최소 $5)
3. Usage limits 설정 (권장: $10/월)

### Claude API 정보 저장

```
Claude API Key: sk-ant-xxxxxxxxxxxxxxxxxxxx
```

**예상 비용**: PoC 2주 동안 약 $10

---

## 6. Slack 설정 (선택)

알림을 받고 싶다면 Slack Webhook을 설정합니다.

### Webhook URL 생성

1. https://api.slack.com/apps 접속
2. **Create New App** → From scratch
3. 설정:
   ```
   App Name: n8n AI Bot
   Workspace: (본인 Workspace)
   ```
4. **Incoming Webhooks** 클릭
5. Activate Incoming Webhooks → **On**
6. **Add New Webhook to Workspace**
7. 채널 선택 (예: #replatform-alerts)
8. Webhook URL 복사

### Slack 정보 저장

```
Slack Webhook URL: https://hooks.slack.com/services/T.../B.../xxx
```

---

## 7. n8n Credentials 설정

n8n에서 API 연동을 위한 Credentials를 추가합니다.

### GitHub Credentials

1. n8n 접속 → Credentials → **+ New Credential**
2. **GitHub** 검색 및 선택
3. 설정:
   ```
   Credential Name: GitHub PoC
   Access Token: [3번에서 복사한 Token]
   ```
4. **Save**

### Notion Credentials

1. Credentials → **+ New Credential**
2. **Notion** 검색 및 선택
3. **Notion API** 선택
4. 설정:
   ```
   Credential Name: Notion Planning DB
   Internal Integration Token: [4번에서 복사한 Token]
   ```
5. **Save**

### Claude (Anthropic) Credentials

1. Credentials → **+ New Credential**
2. **HTTP Request** 선택 (Claude 전용 Credential 없음)
3. 또는 **Anthropic** 검색 (최신 n8n에만 있음)
4. 설정:
   ```
   Credential Name: Claude API
   
   [Anthropic Credential인 경우]
   API Key: [5번에서 복사한 Key]
   
   [HTTP Request Credential인 경우]
   Authentication: Generic Credential Type
   Generic Auth Type: Header Auth
   Name: x-api-key
   Value: [5번에서 복사한 Key]
   ```
5. **Save**

### Slack Credentials (선택)

1. Credentials → **+ New Credential**
2. **Slack** 검색 및 선택
3. **Webhook** 선택
4. 설정:
   ```
   Credential Name: Slack Alerts
   Webhook URL: [6번에서 복사한 URL]
   ```
5. **Save**

---

## 8. Workflows Import

### Import 순서

1. n8n → Workflows → **Import from File**
2. 다음 순서로 Import:

```
1. workflows/00-clone-repos.json       (1회만 실행)
2. workflows/01-notion-monitor.json
3. workflows/02-backend-gen.json
4. workflows/03-frontend-gen.json
5. workflows/04-migration.json
6. workflows/05-sync-docs.json
```

### Credentials 연결

각 Workflow에서 빨간 ❌ 표시된 노드 클릭:
- Credential을 위에서 만든 것으로 선택
- Save

### Workflow 활성화

1. 각 Workflow 우측 상단 토글 → **Active**
2. 01-notion-monitor는 자동으로 1분마다 실행됨

---

## 9. 테스트 실행

### 첫 번째 기획서 작성

1. Notion 기획 Database 접속
2. 새 행 추가:
   ```
   제목: "[테스트] 거래 메모 필드 추가"
   유형: "기능 추가"
   상태: "검토 대기"  ← 중요!
   설명: "거래 등록 시 메모를 입력할 수 있게 해주세요"
   우선순위: "낮음"
   ```

### 자동 실행 확인

1. 1분 이내에 n8n이 감지
2. Notion 상태 → "AI작업중"으로 변경
3. 5-10분 후:
   - GitHub에 PR 2개 생성
   - Notion 상태 → "개발리뷰"
   - Slack 알림 (설정한 경우)

### 결과 확인

```
✅ GitHub: gagyeboo-backend-poc에 PR 생성됨
✅ GitHub: gagyeboo-frontend-poc에 PR 생성됨
✅ Notion: Backend PR, Frontend PR 링크 자동 입력
✅ Notion: 상태가 "개발리뷰"로 변경
```

---

## ✅ 셋업 체크리스트

- [ ] n8n 설치 및 접속 확인
- [ ] PoC Repository 2개 생성
- [ ] GitHub Personal Access Token 발급
- [ ] Notion Integration 생성
- [ ] Notion Database 생성 및 공유
- [ ] Claude API Key 발급
- [ ] n8n Credentials 4개 등록
- [ ] Workflows 6개 Import
- [ ] Workflows 활성화
- [ ] 테스트 기획서 작성
- [ ] 자동 실행 확인

---

## 🔧 문제 해결

### n8n이 실행 안 됨
```bash
# Docker 재시작
docker restart n8n

# 로그 확인
docker logs n8n
```

### Workflow가 실행 안 됨
- Credentials 연결 확인
- 각 노드의 ❌ 표시 확인
- Workflow가 Active 상태인지 확인

### GitHub API 오류
- Token 권한 확인 (`repo` 전체 필요)
- Token 만료 확인
- Rate Limit 확인 (5,000 req/hour)

### Notion API 오류
- Integration이 Database에 연결되었는지 확인
- Database ID가 올바른지 확인

### Claude API 오류
- API Key가 올바른지 확인
- 잔액 확인 (최소 $5 필요)
- Usage limit 확인

---

## 🚀 다음 단계

셋업이 완료되었다면:

1. `notion-templates/planning-page.md`로 기획서 작성법 익히기
2. 간단한 기능부터 테스트
3. AI 생성 코드 품질 확인
4. 팀원들과 공유

---

**문서 작성**: 2026-01-14 (UTC+9)  
**작성자**: 유경원 (jason95)
