# API 목록

## Auth
- 이메일 중복 체크
  - URL: `GET` `/api/auth/email`
  - Header: `Content-Type: application/x-www-form-urlencoded`
  - Param: `email=이메일@닷.컴`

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

- 내 정보
  - URL: `GET` `/api/users`
  - Header: None
  - Param: None
  - Cookie: access-token 필요

## Characters

- 닉네임 중복 체크
  - URL: `GET` `/api/characters/nickname`
  - Header: `Content-Type: application/x-www-form-urlencoded`
  - Param: `nickname=닉네임`

- 케릭터 목록 가져오기
  - URL: `GET` `/api/characters`
  - Header: `Content-Type: application/x-www-form-urlencoded`
  - Param: `page=0` (page 0이상 정수)

- 내 케릭터 가져오기
  - URL: `GET` `/api/characters`
  - Header: None
  - Param: `me=true&page=0` (page 0이상 정수, me 파라미터를 줘야 내 케릭터 정보를 내려준다.)
  - Cookie: access-token 필요

- 내 케릭터 생성하기
  - URL: `POST` `/api/characters`
  - Header: `Content-Type: application/json`
  - Param: None
  - Body: 
    ```json
      {
        "nickname": "nickname",
        "link": "링크 (optional)",
        "skill_list": [
          {
            "title": "js",
            "description": "조금 잘함",
            "progress": 3
          }
        ]
      }
    ```
  - Cookie: access-token 필요

- 내 케릭터 업데이트하기
  - URL: `PUT` `/api/characters`
  - Header: `Content-Type: application/json`
  - Param: None
  - Body: 
    ```json
      {
        "nickname": "nickname",
        "link": "링크 (optional)",
        "skill_list": [
          {
            "title": "js",
            "description": "잘함",
            "progress": 4
          },
          {
            "title": "ts",
            "description": "엄청 잘함",
            "progress": 5
          }
        ]
      }
    ```
  - Cookie: access-token 필요

- 내 케릭터 삭제하기
  - URL: `DELETE` `/api/characters`
  - Header: None
  - Param: None
  - Cookie: access-token 필요
