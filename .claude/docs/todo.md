# TODO List

## Feature: 로그인/회원가입 시스템

### DB (데이터베이스)
- [ ] User 모델 생성
  - [ ] 테이블 스키마 정의 (id, username, email, password_hash, created_at)
  - [ ] 유니크 제약조건 설정 (username, email)
- [ ] User CRUD 함수 작성
  - [ ] create_user (회원가입용)
  - [ ] get_user_by_username (로그인용)
  - [ ] get_user_by_email (중복 체크용)
- [ ] 데이터베이스 테스트 작성
  - [ ] User 생성 테스트
  - [ ] 유니크 제약조건 테스트

### BE (백엔드)
- [ ] 인증 관련 스키마 정의
  - [ ] UserCreate (회원가입 요청)
  - [ ] UserLogin (로그인 요청)
  - [ ] Token (토큰 응답)
  - [ ] UserResponse (사용자 정보 응답)
- [ ] 비밀번호 해싱 유틸리티 구현
  - [ ] password hashing 함수
  - [ ] password verification 함수
- [ ] JWT 토큰 처리 구현
  - [ ] 토큰 생성 함수
  - [ ] 토큰 검증 함수
  - [ ] 현재 사용자 추출 의존성
- [ ] 인증 API 엔드포인트 구현
  - [ ] POST /api/auth/register (회원가입)
  - [ ] POST /api/auth/login (로그인)
  - [ ] GET /api/auth/me (현재 사용자 정보)
- [ ] API 테스트 작성
  - [ ] 회원가입 테스트
  - [ ] 로그인 테스트
  - [ ] 인증된 요청 테스트

### FE (프론트엔드)
- [ ] 인증 관련 타입 정의
  - [ ] User 인터페이스
  - [ ] LoginForm 인터페이스
  - [ ] RegisterForm 인터페이스
- [ ] 인증 API 클라이언트 작성
  - [ ] register API 함수
  - [ ] login API 함수
  - [ ] getCurrentUser API 함수
- [ ] 인증 상태 관리
  - [ ] Context 또는 전역 상태 설정
  - [ ] 로컬 스토리지에 토큰 저장/불러오기
- [ ] 회원가입 페이지 구현
  - [ ] 회원가입 폼 컴포넌트
  - [ ] 유효성 검증 (이메일, 비밀번호 강도)
  - [ ] 에러 처리 UI
- [ ] 로그인 페이지 구현
  - [ ] 로그인 폼 컴포넌트
  - [ ] 에러 처리 UI
  - [ ] 로그인 성공 시 리다이렉트
- [ ] 인증 보호 컴포넌트
  - [ ] PrivateRoute 또는 인증 확인 HOC
  - [ ] 네비게이션에 로그인/로그아웃 버튼
- [ ] 프론트엔드 테스트 작성
  - [ ] 로그인 폼 렌더링 테스트
  - [ ] 회원가입 폼 렌더링 테스트

---

## 작업 순서 권장
1. DB 모델 및 CRUD 작성
2. BE API 엔드포인트 구현
3. FE 페이지 및 API 연동

각 체크박스는 작업 완료 시 `[x]`로 변경하세요.
