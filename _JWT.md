# JWT 정리

# 서버 기반 인증

- 세션
  - 사용자 인증 정보 → 서버 측 메모리에 저장
  - 사용자 多 → 서버 확장 필요
  - 서로 다른 서버 간의 세션 동기화 필요 ⇒ 불편

# 토큰 기반 인증

- Oauth
    - Random String → 특별한 정보 X, 별도로 정보 찾기 必
- Claim
    - JWT
        - 사용자 인증 후 토큰 생성
        - 토큰에 관련한 정보를 별도로 저장하지 X
        - 토큰 자체에 필요한 정보 있음
        - 생성된 토큰을 서버가 별도로 유지할 필요 X

# JWT

- 웹 서버에서 주고받는 용도로 만든 토큰 (JSON 포맷 이용)
    - HTTP 헤더에 넣어서 전달할 수도 있고
    - URL의 파라미터로 전달할 수도 있음
        - BASE 64 인코딩을 통해 하나의 문자열로 변환한다.
- stateless
- 디코딩 시 json 형태 반환
- 디코딩이 쉽다 = 아무나 볼 수 있다
    - 정보를 숨기는 것보다 위, 변조를 막는 것이 포인트
    - verify 기능 → 안전성 있는 정보 교환
        - sign 정보 有 → 보낸 사람이 바뀌었는지, 정보가 바뀌었는지 검증 가능
- 중요한 정보인 세션은 서버에 저장, 로그인 시 비교할 원본 정보는 DB에 있음
- 서버 측에서 유저의 세션을 유지할 필요가 없음
- 세션 관리가 필요 없어서 서버 자원을 아낄 수 있음
- 수평 확장이 쉽다
    - 토큰을 클라이언트가 가지고 있음

## 구조

    aaaa.bbbb.cccc
    헤더(header).
    정보(payload).
    서명(signature)
    
    서명방식 정의한 json을 BASE64 encoding.
    JSON claim BASE64 encoding.
    JSON claim에 대한 서명
![Untitled](https://user-images.githubusercontent.com/58318786/78625766-e9873a00-78c7-11ea-8ab4-4ab31d760b9b.png)
### 헤더

    {
    		"typ" : "JWT",
    		"alg" : "HS256"
    }

- 타입
- 해시 알고리즘
- 어떤 알고리즘을 사용했는지 JSON형태로 정의 → BASE64 형태로 인코딩한 문자열 붙이기

### 정보

- key-value 쌍으로 된 정보: claim
- registered claim
![Untitled 1](https://user-images.githubusercontent.com/58318786/78625852-176c7e80-78c8-11ea-8f2f-bb759e799336.png)
- public claim
- private claim

### 서명

- 무결성 보장 → 위변조 방지
- HMAC
    - header claim 인코딩한 것 다시 비밀키 이용해서 해싱하기
    - 비밀키 모르면 새로운 HMAC 만들 수 없으며 복호화 X
---
### *사용 예시: 회원 인증*
    1. 유저 로그인
    2. 서버가 유저의 정보를 담은 토큰을 유저에게 전달
    3. 유저가 서버에 요청할 때마다 JWT 포함해서 전달
    4. 서버는 클라이언트의 토큰이 유효한지 확인
    5. 유저의 권한을 확인해 작업을 처리
