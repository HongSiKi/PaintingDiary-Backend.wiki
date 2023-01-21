# API 목록

## Auth
- 회원가입  
  - URL: `POST` `/api/auth/join`
  - Header: `Content-Type: application/x-www-form-urlencoded`
  - param: `email=이메일@이메일.com&password=비밀번호&nickname=닉네임`

- 로그인
  - URL: `POST` `/api/auth/login`
  - Header: None
  - Param: `email=이메일@이메일.com&password=비밀번호`

- 로그아웃
  - URL: `POST` `/api/auth/logout`
  - Header: None
  - Param: None

- 소셜 로그인
  - URL: `POST` `/api/auth/social/{kakao|naver}`
  - Header: None
  - Param: None

## User
- 닉네임 중복 체크
  - URL: `GET` `/api/users/nickname
  - Header: `Content-Type: application/x-www-form-urlencoded`
  - Param: `nickname=닉네임`

- 내 정보
  - URL: `GET` `/api/users`
  - Header: None
  - Param: None
  - Cookie: access-token 필요
