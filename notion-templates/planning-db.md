# Notion 기획 Database 스키마

AI 자동화 파이프라인을 위한 Notion Database 구조입니다.

---

## 📊 Database 이름

**기획 요청** (또는 원하는 이름)

---

## 🏗️ 속성 (Properties)

### 1. 제목 (Title) ✅ 필수
- **타입**: Title
- **설명**: 기능의 간단한 이름
- **예시**: 
  - "거래 내역 카테고리 추가"
  - "대시보드 통계 차트 개선"
  - "로그인 버그 수정"

---

### 2. 상태 (Status) ✅ 필수
- **타입**: Select
- **설명**: 현재 진행 상태 (이 값이 "검토 대기"면 AI가 자동 시작!)
- **옵션**:
  - 🟡 **검토 대기** ← AI 자동 시작 트리거!
  - 🔵 **AI작업중** ← AI가 코드 생성 중
  - 🟣 **개발 리뷰** ← 개발자 리뷰 대기
  - 🟢 **완료** ← 배포 완료
  - 🔴 **보류** ← 작업 중단

**⚠️ 중요**: "검토 대기"로 설정하면 1분 이내에 AI가 자동으로 작업을 시작합니다!

---

### 3. 유형 (Type)
- **타입**: Select
- **설명**: 요청의 종류
- **옵션**:
  - 기능 추가
  - 기능 수정
  - 버그 수정
  - 성능 개선
  - 리팩토링

---

### 4. 설명 (Description) ✅ 필수
- **타입**: Text (Long text)
- **설명**: 기획 내용을 자세히 작성 (AI가 이걸 읽고 코드 생성)
- **작성 팁**:
  ```
  ✅ 좋은 예:
  "사용자가 거래 등록 시 카테고리(식비, 교통비, 쇼핑 등)를 
   선택할 수 있게 하고, 목록에서 카테고리별로 필터링할 수 
   있어야 합니다."
  
  ❌ 나쁜 예:
  "카테고리 추가"
  ```

---

### 5. 우선순위 (Priority)
- **타입**: Select
- **설명**: 작업 우선순위
- **옵션**:
  - 🔴 긴급 (1일 이내)
  - 🟠 높음 (3일 이내)
  - 🟡 보통 (1주일 이내)
  - 🟢 낮음 (언제든 가능)

---

### 6. 담당자 (Assignee)
- **타입**: Person
- **설명**: 리뷰 담당 개발자
- **예시**: 유경원

---

### 7. 생성일 (Created)
- **타입**: Created time
- **설명**: 기획서 최초 작성 시간 (자동)

---

### 8. 완료일 (Completed)
- **타입**: Date
- **설명**: 실제 배포 완료된 날짜
- **사용**: AI가 완료 시 자동 입력

---

### 9. Backend PR
- **타입**: URL
- **설명**: AI가 생성한 Backend Pull Request 링크
- **예시**: `https://github.com/JasonYoo1995/gagyeboo-backend-poc/pull/123`
- **사용**: AI가 자동으로 입력 (수동 입력 불필요)

---

### 10. Frontend PR
- **타입**: URL
- **설명**: AI가 생성한 Frontend Pull Request 링크
- **예시**: `https://github.com/JasonYoo1995/gagyeboo-frontend-poc/pull/456`
- **사용**: AI가 자동으로 입력 (수동 입력 불필요)

---

### 11. 예상 공수 (Estimate)
- **타입**: Number
- **설명**: 예상 작업 시간 (시간 단위)
- **예시**: 8 (= 1일)

---

### 12. 실제 공수 (Actual)
- **타입**: Number
- **설명**: 실제 소요된 시간 (시간 단위)
- **사용**: 완료 후 기록

---

### 13. 태그 (Tags)
- **타입**: Multi-select
- **설명**: 관련 키워드
- **옵션**:
  - Backend
  - Frontend
  - Database
  - UI/UX
  - API
  - 성능
  - 보안

---

### 14. 관련 문서 (Related Docs)
- **타입**: URL
- **설명**: Confluence 명세서 링크
- **사용**: AI가 자동으로 입력

---

### 15. Jira 티켓 (Jira Ticket)
- **타입**: URL
- **설명**: 연동된 Jira 이슈 링크
- **사용**: AI가 자동으로 입력

---

## 🎨 View 설정

### Default View (Table)
**그룹화**: 상태별  
**정렬**: 우선순위 (내림차순) → 생성일 (내림차순)  
**필터**: 없음 (전체 표시)

### 검토 대기 View
**필터**: 상태 = "검토 대기"  
**정렬**: 우선순위 (내림차순)

### 진행 중 View
**필터**: 상태 IN ["AI작업중", "개발 리뷰"]  
**정렬**: 생성일 (내림차순)

### 완료 View
**필터**: 상태 = "완료"  
**정렬**: 완료일 (내림차순)

---

## 🔗 Integration 연결

Database 생성 후 반드시 Integration을 연결해야 합니다!

1. Database 우측 상단 ⋮ 클릭
2. **Add connections** 선택
3. **n8n AI Automation** (또는 생성한 Integration 이름) 선택
4. 연결 완료!

❌ Integration 연결 안 하면 n8n이 Database를 읽을 수 없습니다!

---

## 📝 Database 생성 방법

### Step 1: 새 페이지 만들기
```
Notion에서 아무 Workspace 접속
  ↓
좌측 사이드바 하단 "+" 버튼 클릭
  ↓
페이지 이름: "기획 요청"
```

### Step 2: Database 추가
```
페이지 내부에서 /database 입력
  ↓
"Table - Inline" 선택
```

### Step 3: 속성 추가
```
우측 상단 "..." → Properties 클릭
  ↓
위에 나열된 속성들을 하나씩 추가
  ↓
타입과 옵션 정확히 설정
```

### Step 4: Integration 연결
```
Database 우측 상단 ⋮
  ↓
Add connections
  ↓
n8n AI Automation 선택
```

### Step 5: Database ID 복사
```
Database URL:
https://www.notion.so/xxxxxxxxxxxxx?v=yyyyyyyyyyyyyy
                     ↑
                     이 부분 복사 (Database ID)
```

---

## 🎯 필수 속성 요약

AI가 작동하려면 최소한 이 3개는 필수입니다:

1. **제목** (Title) - 기능 이름
2. **상태** (Select) - "검토 대기" 옵션 필수!
3. **설명** (Text) - AI가 읽을 기획 내용

나머지는 선택사항이지만, PR 링크 속성(Backend PR, Frontend PR)은 만들어두면 AI가 자동으로 채워줍니다.

---

## ⚠️ 주의사항

### 상태 옵션 이름 정확히!
```
✅ "검토 대기" (띄어쓰기 포함)
❌ "검토대기" (붙여쓰기)
❌ "review" (영어)
```

n8n Workflow는 정확히 "검토 대기"를 찾습니다!

### Select 옵션은 미리 만들기
```
상태, 유형, 우선순위 등의 Select 타입은
옵션을 미리 만들어두어야 합니다.
나중에 추가해도 되지만, 최소한 "검토 대기"는 필수!
```

### Integration 꼭 연결!
```
Database 만들기만 하면 안 됩니다!
Integration을 연결해야 n8n이 접근 가능합니다.
```

---

## 📊 Database Template (JSON)

Notion에서 Database를 복제할 수 있도록 Template을 제공합니다.

```json
{
  "title": "기획 요청",
  "properties": {
    "제목": { "type": "title" },
    "상태": {
      "type": "select",
      "options": [
        { "name": "검토 대기", "color": "yellow" },
        { "name": "AI작업중", "color": "blue" },
        { "name": "개발 리뷰", "color": "purple" },
        { "name": "완료", "color": "green" },
        { "name": "보류", "color": "red" }
      ]
    },
    "유형": {
      "type": "select",
      "options": [
        { "name": "기능 추가", "color": "blue" },
        { "name": "기능 수정", "color": "green" },
        { "name": "버그 수정", "color": "red" },
        { "name": "성능 개선", "color": "orange" },
        { "name": "리팩토링", "color": "gray" }
      ]
    },
    "설명": { "type": "rich_text" },
    "우선순위": {
      "type": "select",
      "options": [
        { "name": "긴급", "color": "red" },
        { "name": "높음", "color": "orange" },
        { "name": "보통", "color": "yellow" },
        { "name": "낮음", "color": "green" }
      ]
    },
    "담당자": { "type": "people" },
    "생성일": { "type": "created_time" },
    "완료일": { "type": "date" },
    "Backend PR": { "type": "url" },
    "Frontend PR": { "type": "url" },
    "예상 공수": { "type": "number" },
    "실제 공수": { "type": "number" },
    "태그": {
      "type": "multi_select",
      "options": [
        { "name": "Backend", "color": "blue" },
        { "name": "Frontend", "color": "green" },
        { "name": "Database", "color": "orange" },
        { "name": "UI/UX", "color": "pink" },
        { "name": "API", "color": "purple" },
        { "name": "성능", "color": "yellow" },
        { "name": "보안", "color": "red" }
      ]
    },
    "관련 문서": { "type": "url" },
    "Jira 티켓": { "type": "url" }
  }
}
```

---

**문서 작성**: 2026-01-14 (UTC+9)  
**작성자**: 유경원 (jason95)
