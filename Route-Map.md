-- 작성중 -- 
본 문서는 작성 중이기 때문에 실제 repository와 일치하지 않을 수 있습니다. 

# 문서 개요
본 문서는 MOANOTE의 Route Map을 설명한 문서입니다. Route Map이란, 사용자가 웹페이지에 접속했을 때 어떤 url을 접속했을 때 어떤 결과 (페이지, api 등등)를 반환하는지 정의한 문서입니다.

# 문서 관리
-- 추가바람 --
마지막 수정 : 25.03.25
`미구현` 은 아직 main branch에 적용되지 않는 경로입니다.

# /api
/api는 NEXT.js 서버 미들엔드의 api를 호출하는 경로입니다.

## /api/doc
문서와 관련된 api 호출 경로

### /api/doc/[uuid]
문서 메타데이터 + 문서 내부 내용을 uuid에 따라 호출

### /api/doc/meta/[uuid]
문서 메타데이터를 uuid에 따라 호출

## /api/auth
로그인과 인증 관련 경로입니다.

### /api/auth/login
로그인 요청

### /api/auth/me
로그인 한 사용자의 본인 정보

### /api/auth/logout
`미구현`
로그아웃

### /api/auth/register
`미구현`
회원가입

# /doc
/doc에는 문서와 관련된 api 경로

## /doc/[uuid]
uuid에 해당하는 문서를 보거나 편집할 수 있습니다.

## /doc/d/[uuid]
uuid에 해당하는 다이어그램을 보거나 편집할 수 있습니다.

# /main
메인페이지, 자신에게 할당 된 문서를 볼 수 있습니다.

# /login
로그인 페이지

# /login/fail
`미구현`
로그인 실패 페이지

