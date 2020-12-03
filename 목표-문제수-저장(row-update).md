## 목표 문제수 저장(row update)

| 메소드 | 경로   | 짧은 설명 |
| ------ | ------ | --------- |
| PUT   | /target/solve | 목표 문제수 저장(row update) |

### 요청 헤더

```
Content-Type: application/json
token: token
```

### 요청 바디

```json
{
    "partOne": "5",
    "partTwo": "6",
    "partThree": "8",
    "partFour": "3",
    "partFive": "4",
    "partSix": "6"
}
```

### 응답 바디


#### 수정 성공

- Status Code: 200 OK
<br>

#### 바디값 오류, 토큰 없을 때

- Status Code: 400 Bad Request
<br>

#### 해당 회원의 목표가 저장되어있지 않을 때
- Status Code: 404 Not Found
<br>

#### 인증 실패

- Status Code: 401 Unauthorized
<br>

#### INTERNAL SERVER ERROR

- Status Code: 500 Internal Server Error

