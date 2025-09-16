# Epic 4: AI 기반 요약 및 태깅

## Epic Goal
Google Gemini API를 활용하여 노트 내용을 자동으로 요약(3-6 불릿)하고 관련 태그(최대 6개)를 생성하여, 사용자의 정보 정리 및 검색 효율성을 극대화한다.

## Epic Description

**기술 컨텍스트:**
- Google Gemini API 통합 (서버사이드에서만 호출)
- AI 응답 파싱 및 구조화
- 요약 및 태그 데이터 저장 (summaries, note_tags 테이블)
- 재생성 기능 및 사용자 맞춤화

**구현 세부사항:**
- 노트 저장 시 자동 AI 요약/태깅 생성
- 3-6개 불릿 포인트 요약 생성
- 최대 6개 관련 태그 자동 생성
- AI 결과 수동 재생성 기능
- 요약/태그 편집 기능
- AI 처리 중 로딩 상태 표시

## Stories

### Story 1: Google Gemini API 통합 및 기본 서비스
- Google Gemini API 설정 및 환경 변수 구성
- Gemini API 호출을 위한 Server Action 구현
- AI 요청/응답 타입 정의
- API 에러 처리 및 재시도 로직
- 요금 제한 및 할당량 관리

### Story 2: 데이터베이스 스키마 및 요약/태그 저장
- summaries 테이블 스키마 정의 및 마이그레이션
- note_tags 테이블 스키마 정의 및 마이그레이션
- AI 결과 저장/조회를 위한 Server Actions
- 요약 및 태그 데이터 타입 정의
- 데이터베이스 인덱스 최적화

### Story 3: AI 요약/태깅 UI 및 사용자 경험
- 노트 상세 페이지에 요약/태그 섹션 추가
- AI 생성 중 로딩 인디케이터
- 요약 재생성 버튼 및 기능
- 태그 편집 및 삭제 기능
- AI 결과 품질 피드백 UI (선택사항)

## Acceptance Criteria

### Story 1 완료 기준:
- [ ] Google Gemini API가 서버에서 정상 호출됨
- [ ] AI 요청/응답이 구조화된 타입으로 정의됨
- [ ] API 에러 및 타임아웃이 적절히 처리됨
- [ ] 할당량 초과 시 graceful degradation 구현됨
- [ ] 보안: API 키가 서버에서만 사용됨

### Story 2 완료 기준:
- [ ] summaries 테이블이 생성되고 정상 작동함
- [ ] note_tags 테이블이 생성되고 정상 작동함
- [ ] AI 결과 저장/조회 Server Actions가 구현됨
- [ ] 데이터베이스 관계가 올바르게 설정됨
- [ ] 사용자별 데이터 스코프가 적용됨

### Story 3 완료 기준:
- [ ] 노트 저장 시 자동으로 AI 요약/태깅이 생성됨
- [ ] 3-6개 불릿 요약이 UI에 표시됨
- [ ] 최대 6개 태그가 생성되고 표시됨
- [ ] 요약 재생성 기능이 정상 작동함
- [ ] 태그 편집/삭제가 정상 작동함

## Technical Requirements

### 데이터베이스 스키마:
```sql
-- summaries 테이블
CREATE TABLE summaries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  model VARCHAR(50) NOT NULL DEFAULT 'gemini-pro',
  content TEXT NOT NULL, -- JSON 형태의 불릿 리스트
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- note_tags 테이블
CREATE TABLE note_tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  note_id UUID NOT NULL REFERENCES notes(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  tag VARCHAR(50) NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(note_id, tag)
);
```

### AI 프롬프트 설계:
```
다음 노트 내용을 분석하여:
1. 핵심 내용을 3-6개 불릿 포인트로 요약해주세요
2. 관련된 태그를 최대 6개까지 생성해주세요

응답 형식:
{
  "summary": ["불릿1", "불릿2", "불릿3"],
  "tags": ["태그1", "태그2", "태그3"]
}
```

### 성능 요구사항:
- AI 요약 생성 시간 < 10초
- 태그 생성 시간 < 5초
- 대용량 노트(8k 토큰) 처리 지원
- 동시 요청 처리 최적화

## Definition of Done

- [ ] 모든 스토리의 승인 기준이 충족됨
- [ ] 노트 저장 시 자동 AI 요약/태깅이 생성됨
- [ ] AI 결과가 데이터베이스에 올바르게 저장됨
- [ ] 사용자가 요약과 태그를 편집할 수 있음
- [ ] AI 처리 중 적절한 로딩 상태가 표시됨
- [ ] 에러 상황에 대한 적절한 처리가 구현됨
- [ ] 성능 요구사항이 충족됨
- [ ] API 사용량이 최적화됨

## Dependencies

### 선행 조건:
- Epic 2 (기본 노트 관리) 완료 필수

### 기술 의존성:
- Google Gemini API 계정 및 API 키
- 서버사이드 환경 변수 설정
- 인터넷 연결 (API 호출용)

### 내부 의존성:
- notes 테이블 구조
- 사용자 인증 시스템

## Risk Mitigation

**주요 위험요소:** Google Gemini API 할당량 초과
**완화 방안:** 사용량 모니터링 및 사용자 알림, 프리미엄 플랜 고려

**주요 위험요소:** AI 응답 품질 일관성 부족
**완화 방안:** 프롬프트 최적화 및 응답 검증 로직 구현

**주요 위험요소:** API 응답 시간 지연
**완화 방안:** 타임아웃 설정 및 비동기 처리, 사용자 피드백

**주요 위험요소:** 개인정보 보호 우려
**완화 방안:** 최소한의 데이터만 API로 전송, 개인정보 정책 명시

## Success Metrics

- AI 요약 품질 만족도 4.0/5 이상
- 태그 관련성 정확도 85% 이상
- AI 기능 사용률 60% 이상
- 요약 생성 성공률 95% 이상
- 평균 응답 시간 < 8초

## AI 품질 기준

### 요약 품질:
- 핵심 내용을 놓치지 않음
- 3-6개 불릿으로 적절히 압축
- 명확하고 이해하기 쉬운 문장
- 중복되지 않는 내용

### 태그 품질:
- 노트 내용과 관련성 높음
- 검색에 유용한 키워드
- 너무 일반적이지 않음
- 적절한 추상화 수준

## Future Considerations

이 에픽 완료 후 고려할 확장 기능:
- 사용자 맞춤 태그 학습
- 다양한 요약 스타일 선택
- 태그 자동완성 기능
- AI 모델 업그레이드 (Gemini Pro → Ultra)
- 다국어 요약 지원
- 노트 간 연관성 분석
