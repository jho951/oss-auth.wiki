## 개요
> Auth Module이 제공하는 HTTP API입니다.

#

HTTP 엔드포인트는 [starter](https://github.com/jho951/Auth-module/tree/main/starter)에서 제공하고, [contract](https://github.com/jho951/Auth-module/tree/main/contract), [core](https://github.com/jho951/Auth-module/tree/main/core), [spi](https://github.com/jho951/Auth-module/tree/main/spi), [common](https://github.com/jho951/Auth-module/tree/main/common)는 HTTP API를 직접 노출하지 않습니다.

## Starter API

`starter` 모듈의 인증 API는 `auth.endpoints-enabled=true` 일 때만 등록됩니다.
기본값은 활성화입니다.

| Method | Path | 설명 | 인증 |
|---|---|---|---|
| `POST` | `/auth/login` | 로그인 후 Access Token 발급 | 필요 없음 |
| `POST` | `/auth/refresh` | Refresh Token으로 Access Token 재발급 | Refresh 쿠키 필요 |
| `POST` | `/auth/logout` | Refresh Token 무효화 및 로그아웃 | Refresh 쿠키 필요 |

## OAuth2 Integration Endpoints

OAuth2 연동 경로는 `auth.oauth2.enabled=true` 일 때 활성화됩니다.
기본값은 활성화이며, 서비스 애플리케이션에 `spring.security.oauth2.client.registration.*` 설정과 `OAuth2PrincipalResolver` 빈이 있어야 정상 동작합니다.

| Method | Path | 설명 | 인증 |
|---|---|---|---|
| `GET` | `/oauth2/authorization/{registrationId}` | OAuth2 로그인 시작 | 필요 없음 |
| `GET` | `/login/oauth2/code/{registrationId}` | OAuth2 Provider callback 처리 | 필요 없음 |

## Request / Response

### `POST /auth/login`

요청 본문:

```json
{
  "username": "admin",
  "password": "plain-password"
}
```

성공 응답:

```json
{
  "accessToken": "..."
}
```

추가 동작:
- `auth.refresh-cookie-enabled=true`이면 Refresh Token을 HTTP-Only 쿠키로 함께 내려줍니다.

### `POST /auth/refresh`

요청:
- `auth.refresh-cookie-name` 이름의 Refresh Token 쿠키가 필요합니다.

성공 응답:

```json
{
  "accessToken": "..."
}
```

추가 동작:
- refresh rotation 정책에 따라 기존 Refresh Token을 폐기하고 새 Refresh Token 쿠키를 다시 발급합니다.

### `POST /auth/logout`

요청:
- `auth.refresh-cookie-name` 이름의 Refresh Token 쿠키가 필요합니다.

성공 응답:
- `204 No Content`

추가 동작:
- Refresh Token 저장소에서 토큰을 revoke 합니다.
- `Max-Age=0` 쿠키로 클라이언트 쿠키를 만료시킵니다.

### OAuth2 로그인 성공 응답

OAuth2 로그인 성공 시 응답 본문:

```json
{
  "accessToken": "..."
}
```

추가 동작:
- `auth.refresh-cookie-enabled=true`이면 Refresh Token 쿠키를 함께 내려줍니다.

## Authentication Notes

- Access Token은 기본적으로 다음 헤더 형식으로 사용합니다.

```http
Authorization: Bearer <access-token>
```

- 접두사는 `auth.bearer-prefix`로 변경할 수 있습니다.
- Refresh 쿠키 이름 기본값은 `refresh_token`이며 `auth.refresh-cookie-name`으로 변경할 수 있습니다.

## Error Handling

- 비즈니스 오류는 `AuthException`과 `ErrorCode`로 표현됩니다.
- 대표 에러 코드는 다음과 같습니다.

| ErrorCode | 설명 |
|---|---|
| `INVALID_REQUEST` | 필수 인자 또는 쿠키 누락 |
| `USER_NOT_FOUND` | 사용자 조회 실패 |
| `INVALID_CREDENTIALS` | 비밀번호 불일치 |
| `INVALID_TOKEN` | 토큰 서명, 형식, 타입 오류 |
| `TOKEN_REVOKED` | 이미 폐기된 Refresh Token |

## Module Boundary Notes

- 현재 코드 기준으로 REST 컨트롤러는 [`AuthController.java`](/Users/jhons/Downloads/BE/module/Auth-module/starter/src/main/java/com/auth/config/controller/AuthController.java) 하나이며 `/auth/*` 라우트를 담당합니다.
- OAuth2 callback 성공 응답은 컨트롤러가 아니라 Spring Security success handler에서 처리됩니다.
- `contract` 모듈은 모델과 예외만 제공합니다.
- `core` 모듈은 `AuthService` 중심의 인증 유즈케이스를 제공합니다.
- `spi` 모듈은 `UserFinder`, `PasswordVerifier`, `TokenService`, `RefreshTokenStore`, `OAuth2PrincipalResolver` 확장 포인트를 제공합니다.
- `common` 모듈은 공용 유틸만 제공합니다.
- 현재 코드 기준으로 별도 `Health Check`, `Admin API`, `User Management API`는 이 저장소에 없습니다.
