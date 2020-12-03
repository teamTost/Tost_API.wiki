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

### 📍회원 정보📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/users|[회원 정보 조회]()|[영은](https://github.com/yesfordev)|

### 📍회원 목표📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/target|[목표일, 목표레벨, 목표문제수 조회]()|[영은](https://github.com/yesfordev)|
|POST|/target|[목표일, 목표 레벨 저장]()|[영은](https://github.com/yesfordev)|
|PUT|/target|[목표일, 목표 레벨 수정]()|[영은](https://github.com/yesfordev)|
|PUT|/target/solve|[목표 문제수 저장(row update)]()|[영은](https://github.com/yesfordev)|

### 📍회원이 푼 문제, 달성률, 현황📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/achieveRate?part={part}|[해당 파트 주차 달성률 조회]()|[영은](https://github.com/yesfordev)|
|POST|/solved|[푼 문제 저장 및 주차에 푼 문제 저장]()|[효원, 영은]()|
|GET|/part/{part}|[해당 파트 목표 문제, 완료 문제, 남은 문제 조회]()|[영은](https://github.com/yesfordev)|
|DELETE|서버내에서 처리|[매주 월요일 오전 12시에 해당 주차에 푼 문제 전체 삭제]()|[영은](https://github.com/yesfordev)|

### 📍문제 및 시험📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/test/{testNum}|[모의고사 번호로 시험 문제 조회](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A8%EC%9D%98%EA%B3%A0%EC%82%AC-%EB%B2%88%ED%98%B8%EB%A1%9C-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EB%AC%B8%EC%A0%9C-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|GET|/experience/part/{part}|[해당 파트 체험하기 문제 조회]()|[영은](https://github.com/yesfordev)|
|GET|/part/{part}/question/{questionNum}|[해당 파트의 해당 문제 정보 조회]()|[영은](https://github.com/yesfordev)|

