# JWT (JSON Web Token) 정리
 
---
 
## 1. JWT란?
 
> 인증 정보를 JSON 형태로 담아 **서명(Signature)** 한 토큰
 
서버가 유저 정보를 DB나 세션에 저장하지 않고,  
토큰 자체에 정보를 담아서 검증하는 방식
 
---
 
## 2. JWT 구조
 
```
eyJhbGciOiJIUzI1NiJ9  .  eyJ1c2VySWQiOjF9  .  SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
        Header                  Payload              Signature
```
 
### Header
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
어떤 알고리즘으로 서명했는지
 
### Payload (Claims)
```json
{
  "sub": "1",          // userId (subject)
  "role": "USER",      // 권한
  "iat": 1710000000,   // 발급 시각 (issued at)
  "exp": 1710003600    // 만료 시각 (expiration)
}
```
토큰에 담을 실제 데이터 → **민감정보 넣으면 안됨** (Base64 인코딩이라 누구나 디코딩 가능)
 
### Signature
```
HMACSHA256(
  Base64(Header) + "." + Base64(Payload),
  secretKey
)
```
위변조 방지 → secretKey 없으면 서명 불가
 
---
 
## 3. 세션 vs JWT 비교
 
| | 세션 | JWT |
|---|---|---|
| 저장 위치 | 서버 메모리 / DB | 클라이언트 (토큰 자체) |
| 서버 상태 | Stateful | Stateless |
| 확장성 | 서버 늘어나면 세션 공유 문제 | 서버 어디서든 검증 가능 |
| 로그아웃 처리 | 세션 삭제하면 즉시 | 토큰 만료 전까지 유효 → 블랙리스트 필요 |
 
---
 
## 4. Access Token vs Refresh Token
 
```
Access Token  → 짧은 유효기간 (30분 ~ 1시간)
                API 요청 시 사용
                탈취돼도 금방 만료됨
 
Refresh Token → 긴 유효기간 (7일 ~ 30일)
                Access Token 재발급 시 사용
                Redis에 저장 → 로그아웃 시 삭제
```
 
---
 
## 5. 기본 동작 흐름
 
### 로그인
```
클라이언트                          서버
    │                                │
    │── POST /auth/login ──────────>│
    │   { email, password }          │
    │                                │── DB에서 유저 조회
    │                                │── 비밀번호 검증 (BCrypt)
    │                                │── Access Token 생성
    │                                │── Refresh Token 생성
    │                                │── Refresh Token → Redis 저장
    │<── { accessToken, refreshToken }│
    │                                │
```
 
### API 요청 (인증)
```
클라이언트                          서버
    │                                │
    │── GET /api/stores ───────────>│
    │   Authorization: Bearer {AT}   │
    │                                │── JwtFilter 실행
    │                                │── 토큰 추출
    │                                │── 서명 검증
    │                                │── 만료 여부 확인
    │                                │── Redis 블랙리스트 확인
    │                                │── SecurityContext에 유저 저장
    │<── 200 OK { data }             │
    │                                │
```
 
### Access Token 재발급
```
클라이언트                          서버
    │                                │
    │── POST /auth/reissue ────────>│
    │   { refreshToken }             │
    │                                │── Redis에 RT 존재 확인
    │                                │── RT 서명/만료 검증
    │                                │── 새 Access Token 발급
    │<── { accessToken }             │
    │                                │
```
 
### 로그아웃
```
클라이언트                          서버
    │                                │
    │── POST /auth/logout ─────────>│
    │   Authorization: Bearer {AT}   │
    │                                │── Redis에서 RT 삭제
    │                                │── AT → 블랙리스트 등록 (남은 TTL)
    │<── 200 OK                      │
    │                                │
```
 
---
 
## 6. Redis 역할 (이번 프로젝트 핵심)
 
```
전에 구현 (DB 저장)       이번 구현 (Redis 저장)
──────────────────        ──────────────────────
RefreshToken → MySQL(스케줄러로 삭제)      RefreshToken → Redis (TTL 자동 만료)
로그아웃 → DB 삭제(RT)         블랙리스트 → Redis (TTL = AT 남은 시간)
```
 
### Redis Key 설계
```
RT 저장:       "RT:{userId}"          value: refreshToken   TTL: 7일
블랙리스트:    "BL:{accessToken}"     value: "logout"       TTL: AT 남은 만료시간
```
 
---
 
## 7. JwtProvider 역할
 
```java
generateAccessToken(userId, role)   // AT 생성
generateRefreshToken(userId)        // RT 생성
validateToken(token)                // 서명 + 만료 검증
getUserId(token)                    // payload에서 userId 추출
getRole(token)                      // payload에서 role 추출
getRemainingExpiration(token)       // 남은 만료시간 (블랙리스트 TTL용)
```
 
---
 
## 8. JwtFilter 역할
 
```
모든 요청 → JwtFilter 실행
    ↓
헤더에서 "Bearer {token}" 추출
    ↓
validateToken() 검증
    ↓
Redis 블랙리스트 확인
    ↓
SecurityContext에 인증 정보 저장
    ↓
다음 필터로 진행
```
 
---
 
## 9. 구현 파일 목록
 
```
jwt/
├── JwtProvider.java         ← 토큰 생성/검증
└── JwtFilter.java           ← 요청마다 토큰 검사
 
config/
└── SecurityConfig.java      ← 필터체인, URL 권한 설정
 
auth/
├── AuthController.java      ← /auth/login, /reissue, /logout
├── AuthService.java         ← 비즈니스 로직
└── dto/
    ├── LoginRequest.java
    └── TokenResponse.java
 
redis/
└── RedisService.java        ← RT 저장/조회/삭제, 블랙리스트
 
user/
├── User.java                ← 엔티티
└── UserRepository.java
```
 ---
 
## 10. 구현 순서
 
```
1. build.gradle 의존성 추가
2. application.yml (JWT secret, Redis 설정)
3. User 엔티티 + UserRepository
4. JwtProvider
5. JwtFilter
6. SecurityConfig
7. RedisService
8. AuthService + AuthController
```
 