# **Tost_Server**
#### base url: http://13.124.234.226:8080
### 📍복습하기📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|POST|/addBookmark|[북마크 설정]()|[효원](https://github.com/Jeong-Hyowon)|
|DELETE|/deleteBookmark|[북마크 해제]()|[효원](https://github.com/Jeong-Hyowon)|
|GET|/reviewList?part=#{part}|[복습하기 뷰]()|[효원](https://github.com/Jeong-Hyowon)|


### 📍로그인📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|POST|/login/google|[구글 로그인](https://github.com/teamTost/Tost_API/wiki/%EA%B5%AC%EA%B8%80-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|[영은](https://github.com/yesfordev)|
|POST|/login/apple|[애플 로그인]()|[영은](https://github.com/yesfordev)|


### 📍회원 목표📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/target|[목표일, 목표레벨, 목표문제수 조회]()|[영은](https://github.com/yesfordev)|
|POST|/target|[목표일, 목표 레벨 저장]()|[영은](https://github.com/yesfordev)|
|PUT|/target|[목표일, 목표 레벨 수정]()|[영은](https://github.com/yesfordev)|
|PUT|/target/solve|[목표 문제수 저장(row update)]()|[영은](https://github.com/yesfordev)|

### 📍회원이 푼 문제, 목표📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/achieveRate?part={part}|[해당 파트 주차 달성률 조회]()|[영은](https://github.com/yesfordev)|
|POST|/solved|[푼 문제 저장 및 주차에 해당 회원이 푼 문제 저장]()|[영은](https://github.com/yesfordev)|
|DELETE|서버내에서 처리|[매주 월요일 오전 12시에 해당 주차에 푼 문제 전체 삭제]()|[영은](https://github.com/yesfordev)|