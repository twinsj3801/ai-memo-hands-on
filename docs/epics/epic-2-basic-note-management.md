# Epic 2: 기본 노트 관리

## Epic Goal
사용자가 노트를 생성, 조회, 수정, 삭제할 수 있는 기본적인 CRUD 기능을 구현하고, 직관적이고 반응형인 노트 관리 인터페이스를 제공한다.

## Epic Description

**기술 컨텍스트:**
- Next.js App Router와 Server Actions 활용
- Drizzle ORM으로 notes 테이블 CRUD 작업
- shadcn/ui로 노트 관리 UI 구성
- 사용자별 데이터 격리 (user_id 스코프)

**구현 세부사항:**
- 노트 목록 조회 및 표시
- 새 노트 생성 (제목, 내용)
- 기존 노트 수정
- 노트 삭제 (확인 다이얼로그 포함)
- 노트 상세 보기
- 반응형 레이아웃 (모바일/데스크탑)

## Stories

### Story 1: 데이터베이스 스키마 및 기본 Server Actions
- Drizzle schema에서 notes 테이블 정의
- 노트 CRUD를 위한 Server Actions 구현
- 데이터베이스 마이그레이션 실행
- 기본 타입 정의 및 유틸리티 함수

### Story 2: 노트 목록 및 네비게이션 UI
- 노트 목록 페이지 구현
- 노트 카드 컴포넌트 (제목, 생성일, 미리보기)
- 네비게이션 바 및 라우팅
- 빈 상태 (노트가 없을 때) UI
- 로딩 상태 및 에러 처리

### Story 3: 노트 생성/수정/삭제 기능
- 노트 생성 폼 구현
- 노트 상세 보기 페이지
- 노트 수정 기능 (인라인 또는 별도 페이지)
- 노트 삭제 기능 (확인 다이얼로그)
- 자동 저장 또는 수동 저장 UX

## Acceptance Criteria

### Story 1 완료 기준:
- [ ] notes 테이블이 Drizzle schema에 정의됨 (id, user_id, title, content, created_at, updated_at)
- [ ] createNote, updateNote, deleteNote, getNotes Server Actions 구현됨
- [ ] 모든 쿼리에 user_id 스코프가 적용됨
- [ ] 데이터베이스 마이그레이션이 성공적으로 실행됨
- [ ] TypeScript 타입 정의가 완료됨

### Story 2 완료 기준:
- [ ] 노트 목록 페이지가 구현되고 정상 작동함
- [ ] 노트 카드가 제목, 생성일, 내용 미리보기를 표시함
- [ ] 반응형 레이아웃이 모바일/데스크탑에서 정상 작동함
- [ ] 빈 상태 UI가 적절히 표시됨
- [ ] 로딩 및 에러 상태가 처리됨

### Story 3 완료 기준:
- [ ] 새 노트 생성이 정상 작동함
- [ ] 노트 상세 보기가 구현됨
- [ ] 노트 수정 기능이 정상 작동함
- [ ] 노트 삭제 시 확인 다이얼로그가 표시됨
- [ ] 모든 변경사항이 실시간으로 반영됨

## Technical Requirements

### 데이터베이스 스키마:
```sql
CREATE TABLE notes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id),
  title VARCHAR(255) NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### 성능 요구사항:
- 노트 목록 로딩 시간 < 1초
- 노트 생성/수정 응답 시간 < 500ms
- 페이지네이션 (50개 노트씩)
- 인덱스 최적화 (user_id, created_at)

### UI/UX 요구사항:
- 모바일 우선 반응형 디자인
- 직관적인 네비게이션
- 키보드 단축키 지원 (Ctrl+N for 새 노트)
- 접근성 준수 (ARIA 레이블, 포커스 관리)

## Definition of Done

- [ ] 모든 스토리의 승인 기준이 충족됨
- [ ] 노트 CRUD 기능이 완전히 작동함
- [ ] 사용자별 데이터 격리가 확실히 구현됨
- [ ] UI가 직관적이고 반응형임
- [ ] 에러 처리 및 로딩 상태가 적절히 구현됨
- [ ] 성능 요구사항이 충족됨
- [ ] 접근성 가이드라인이 준수됨
- [ ] 코드 리뷰 및 테스트가 완료됨

## Dependencies

### 선행 조건:
- Epic 1 (사용자 인증 시스템) 완료 필수

### 기술 의존성:
- Drizzle ORM 설정
- shadcn/ui 컴포넌트 라이브러리
- Supabase 데이터베이스 연결

## Risk Mitigation

**주요 위험요소:** 대량의 노트로 인한 성능 저하
**완화 방안:** 페이지네이션 구현 및 인덱스 최적화

**주요 위험요소:** 사용자 데이터 누출
**완화 방안:** 모든 쿼리에 user_id 필터 강제 적용 및 보안 테스트

**주요 위험요소:** 동시 편집으로 인한 데이터 손실
**완화 방안:** Optimistic updates 및 충돌 해결 메커니즘 구현

## Success Metrics

- 노트 생성 성공률 99% 이상
- 노트 목록 로딩 시간 평균 < 800ms
- 사용자 만족도 4.0/5 이상
- 모바일 사용성 점수 90% 이상
- 데이터 무결성 100% (데이터 손실 0건)

## Future Considerations

이 에픽 완료 후 고려할 확장 기능:
- 노트 정렬 옵션 (제목, 날짜, 수정일)
- 노트 즐겨찾기 기능
- 노트 아카이브 기능
- 무한 스크롤
- 노트 템플릿
