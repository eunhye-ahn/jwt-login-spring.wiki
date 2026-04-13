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
 