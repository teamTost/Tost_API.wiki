# **Tost_Server**
#### base url: https://teamtost.com
#### https://13.124.234.226:8080 로 하면 https 적용 안될거야

### ❗️[application.properties 설정 참고!](https://github.com/teamTost/Tost_API/wiki/application.properties-%EC%84%A4%EC%A0%95-%EC%B0%B8%EA%B3%A0!)
<br>

### 📍복습하기📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|POST|/addBookmark|[북마크 설정](https://github.com/teamTost/Tost_API/wiki/%EB%B6%81%EB%A7%88%ED%81%AC-%EC%84%A4%EC%A0%95)|[효원](https://github.com/Jeong-Hyowon)|
|DELETE|/deleteBookmark|[북마크 해제](https://github.com/teamTost/Tost_API/wiki/%EB%B6%81%EB%A7%88%ED%81%AC-%ED%95%B4%EC%A0%9C)|[효원](https://github.com/Jeong-Hyowon)|
|GET|/reviewList?part=#{part}|[복습하기 북마크 뷰](https://github.com/teamTost/Tost_API/wiki/%EB%B3%B5%EC%8A%B5%ED%95%98%EA%B8%B0-%EB%B6%81%EB%A7%88%ED%81%AC-%EB%B7%B0)|[효원](https://github.com/Jeong-Hyowon)|

### 📍PUSH 알림📍
| Info| Manager|
|-----|-----|
|시험접수 마감 D-1|[효원](https://github.com/Jeong-Hyowon)|
|목표 달성률|[효원](https://github.com/Jeong-Hyowon)|
|목표 설정|[효원](https://github.com/Jeong-Hyowon)|
|목표 초기화 알림|[효원](https://github.com/Jeong-Hyowon)|
|2일동안 접속안 한 유저|[효원](https://github.com/Jeong-Hyowon)|

### 📍로그인📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|POST|/login/google|[구글 로그인](https://github.com/teamTost/Tost_API/wiki/%EA%B5%AC%EA%B8%80-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|[영은](https://github.com/yesfordev)|
|POST|/login/apple|[애플 로그인](https://github.com/teamTost/Tost_API/wiki/%EC%95%A0%ED%94%8C-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|[효원](https://github.com/Jeong-Hyowon)|

### 📍회원 정보📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/users|[회원 정보 조회](https://github.com/teamTost/Tost_API/wiki/%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|DELETE|/users/deleteUser|[회원탈퇴](https://github.com/teamTost/Tost_API/wiki/%ED%9A%8C%EC%9B%90%ED%83%88%ED%87%B4)|[효원](https://github.com/Jeong-Hyowon)|
|PUT|/users/nickname|[회원 닉네임 저장 및 수정](https://github.com/teamTost/Tost_API/wiki/%ED%9A%8C%EC%9B%90-%EB%8B%89%EB%84%A4%EC%9E%84-%EC%A0%80%EC%9E%A5-%EB%B0%8F-%EC%88%98%EC%A0%95)|[영은](https://github.com/yesfordev)|

### 📍회원 목표📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/target|[목표일, 목표레벨, 목표문제수 조회](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A9%ED%91%9C%EC%9D%BC,-%EB%AA%A9%ED%91%9C%EB%A0%88%EB%B2%A8,-%EB%AA%A9%ED%91%9C%EB%AC%B8%EC%A0%9C%EC%88%98-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|POST|/target|[목표일, 목표 레벨 저장 및 수정](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A9%ED%91%9C%EC%9D%BC,-%EB%AA%A9%ED%91%9C-%EB%A0%88%EB%B2%A8-%EC%A0%80%EC%9E%A5-%EB%B0%8F-%EC%88%98%EC%A0%95)|[영은](https://github.com/yesfordev)|
|PUT|/target|[목표날짜 지난 후에 목표일, 목표 레벨 수정](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A9%ED%91%9C%EB%82%A0%EC%A7%9C-%EC%A7%80%EB%82%9C-%ED%9B%84%EC%97%90-%EB%AA%A9%ED%91%9C%EC%9D%BC,-%EB%AA%A9%ED%91%9C-%EB%A0%88%EB%B2%A8-%EC%88%98%EC%A0%95)|[영은](https://github.com/yesfordev)|
|PUT|/target/solve|[목표 문제수 저장(row update)](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A9%ED%91%9C-%EB%AC%B8%EC%A0%9C%EC%88%98-%EC%A0%80%EC%9E%A5(row-update))|[영은](https://github.com/yesfordev)|
|GET|/target/isUpdate|[해당 회원의 목표문제수가 업데이트 되어있는지 조회](https://github.com/teamTost/Tost_API/wiki/%ED%95%B4%EB%8B%B9-%ED%9A%8C%EC%9B%90%EC%9D%98-%EB%AA%A9%ED%91%9C%EB%AC%B8%EC%A0%9C%EC%88%98%EA%B0%80-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-%EB%90%98%EC%96%B4%EC%9E%88%EB%8A%94%EC%A7%80-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|

### 📍회원이 푼 문제, 달성률, 현황📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|POST|/solved|[푼 문제 저장 및 주차에 푼 문제 저장](https://github.com/teamTost/Tost_API/wiki/%ED%91%BC-%EB%AC%B8%EC%A0%9C-%EC%A0%80%EC%9E%A5-%EB%B0%8F-%EC%A3%BC%EC%B0%A8%EC%97%90-%ED%91%BC-%EB%AC%B8%EC%A0%9C-%EC%A0%80%EC%9E%A5)|[효원](https://github.com/Jeong-Hyowon), [영은](https://github.com/yesfordev)|
|GET|/part/{part}|[해당 파트 목표 문제, 완료 문제, 남은 문제 + 해당 파트 주차 달성률 + 주차별 푼 문제 + 이어서하기 문제 조회](https://github.com/teamTost/Tost_API/wiki/%ED%95%B4%EB%8B%B9-%ED%8C%8C%ED%8A%B8-%EB%AA%A9%ED%91%9C-%EB%AC%B8%EC%A0%9C,-%EC%99%84%EB%A3%8C-%EB%AC%B8%EC%A0%9C,-%EB%82%A8%EC%9D%80-%EB%AC%B8%EC%A0%9C-%7C-%ED%95%B4%EB%8B%B9-%ED%8C%8C%ED%8A%B8-%EC%A3%BC%EC%B0%A8-%EB%8B%AC%EC%84%B1%EB%A5%A0-%7C-%EC%A3%BC%EC%B0%A8%EB%B3%84-%ED%91%BC-%EB%AC%B8%EC%A0%9C-%7C-%EC%9D%B4%EC%96%B4%EC%84%9C%ED%95%98%EA%B8%B0-%EB%AC%B8%EC%A0%9C-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|DELETE|서버내에서 처리|[매주 월요일 오전 12시에 해당 주차에 푼 문제 전체 삭제]()|[영은](https://github.com/yesfordev)|

### 📍문제 및 시험📍
|Method | Route | Info| Manager|
|-------|-------|-----|-----|
|GET|/test/{testNum}/part/{partNum}|[모의고사 번호로 시험 문제 조회](https://github.com/teamTost/Tost_API/wiki/%EB%AA%A8%EC%9D%98%EA%B3%A0%EC%82%AC-%EB%B2%88%ED%98%B8%EB%A1%9C-%EC%8B%9C%ED%97%98-%EB%AC%B8%EC%A0%9C-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|GET|/experience/part/{part}|[해당 파트 체험하기 문제 조회](https://github.com/teamTost/Tost_API/wiki/%ED%95%B4%EB%8B%B9-%ED%8C%8C%ED%8A%B8-%EC%B2%B4%ED%97%98%ED%95%98%EA%B8%B0-%EB%AC%B8%EC%A0%9C-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|
|GET|/part/{part}/question/{questionNum}|[해당 파트의 해당 문제 정보 조회](https://github.com/teamTost/Tost_API/wiki/%ED%95%B4%EB%8B%B9-%ED%8C%8C%ED%8A%B8%EC%9D%98-%ED%95%B4%EB%8B%B9-%EB%AC%B8%EC%A0%9C-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C)|[영은](https://github.com/yesfordev)|

