# AI 메모장 MVP 에픽 개요

## 프로젝트 개요

AI 메모장은 음성과 텍스트 입력을 통한 편리한 기록과 AI 기반 자동 요약 및 태깅을 제공하는 웹 애플리케이션입니다.

### 기술 스택
- **프레임워크:** Next.js (App Router, Server Actions)
- **UI:** shadcn/ui + Tailwind CSS
- **데이터베이스:** Supabase (Postgres, Auth, Storage)
- **ORM:** Drizzle ORM
- **AI:** Google Gemini API
- **호스팅:** Vercel

## MVP 범위 분석

PRD의 MVP 범위에 따라 다음 기능들을 구현해야 합니다:
- 이메일 로그인
- 노트 CRUD
- 음성인식 메모
- AI 요약/태깅
- 검색/필터
- 데이터 내보내기

## 에픽 구조

MVP를 다음 6개 에픽으로 분할하여 체계적으로 구현합니다:

### 1. Epic 1: 사용자 인증 시스템
**파일:** `epic-1-user-authentication.md`
- Supabase Auth를 활용한 이메일 기반 로그인/회원가입
- 사용자 세션 관리
- 보안 스코프 설정

### 2. Epic 2: 기본 노트 관리
**파일:** `epic-2-basic-note-management.md`
- 노트 생성, 조회, 수정, 삭제 (CRUD)
- 기본 UI/UX 컴포넌트
- 사용자별 데이터 격리

### 3. Epic 3: 음성인식 메모
**파일:** `epic-3-voice-recognition.md`
- 웹 브라우저 STT API 통합
- 실시간 음성-텍스트 변환
- 음성 메모 UI/UX

### 4. Epic 4: AI 기반 요약 및 태깅
**파일:** `epic-4-ai-summarization.md`
- Google Gemini API 통합
- 자동 요약 생성 (3-6 불릿)
- 자동 태깅 (최대 6개)
- AI 재생성 기능

### 5. Epic 5: 검색 및 필터링
**파일:** `epic-5-search-filtering.md`
- Postgres Full Text Search 구현
- 태그 기반 필터링
- 제목/내용 검색
- 검색 최적화

### 6. Epic 6: 데이터 내보내기
**파일:** `epic-6-data-export.md`
- 개별 노트 내보내기
- 전체 데이터 내보내기
- 다양한 형식 지원 (JSON, Markdown 등)

## 구현 순서

에픽은 다음 순서로 구현하는 것을 권장합니다:

1. **Epic 1** (사용자 인증) - 기반 인프라
2. **Epic 2** (기본 노트 관리) - 핵심 기능
3. **Epic 3** (음성인식) - 차별화 기능 1
4. **Epic 4** (AI 요약/태깅) - 차별화 기능 2
5. **Epic 5** (검색/필터) - 사용성 향상
6. **Epic 6** (데이터 내보내기) - 부가 기능

## 각 에픽의 의존성

- Epic 2는 Epic 1에 의존 (인증 필요)
- Epic 3-6은 모두 Epic 2에 의존 (기본 노트 기능 필요)
- Epic 4는 Epic 3과 병렬 개발 가능
- Epic 5는 Epic 4 완료 후 진행 권장 (태그 검색 포함)
- Epic 6은 독립적으로 개발 가능

## 예상 개발 기간

각 에픽당 2-3주 예상 (총 3-4개월):
- Epic 1: 2주
- Epic 2: 3주  
- Epic 3: 2주
- Epic 4: 3주
- Epic 5: 2주
- Epic 6: 1주

## 성공 지표

MVP 완료 시 달성해야 할 핵심 지표:
- 음성인식 정확도 95% 이상
- 메모 검색 정확도 90% 이상
- 모든 기본 CRUD 기능 정상 작동
- 사용자별 데이터 완전 격리
- AI 요약/태깅 기능 정상 작동
