# 📁내가 분리수거 왕이 될 상인가 Wiki

쓰레기 이미지 판별을 통해 분리수거 시뮬레이션을 하여 올바른 분리수거를 장려하는 프로그램
<br>

## 👨‍👩‍👧‍👧구성원

### 무민과 아이들

|윤소현|박재영|이병준|이용헌|한장원|
|:---:|:---:|:---:|:---:|:---:|
|팀장,백엔드,프론트엔드 담당 ✨|프론트엔드 담당🎢|AI 담당 ✨|백엔드 담당 ✨|AI 담당🎢|

<br>
<br>

## 📅개발기간
![image](https://user-images.githubusercontent.com/56148289/149086656-0aafac18-9da6-4997-a24b-0f2e05db1587.png)

<br>
<br>

## 🤙팀 약속!
1. 매일 저녁 8시에 회의해서 진행상황과 연동시도
2. 핵심기능을 중심으로 다른 부가기능들은 무리해서 잡지말고 완성도에 집중하기
<br>
<br>

## 📰와이어프레임
![image](https://user-images.githubusercontent.com/56148289/149083236-794571a9-0431-4bbc-bae3-ad5e92e5dc49.png)

<br>
<br>

## 📍기능
### 로그인
- ID,PW 입력 > 로그인 클릭 > DB 데이터와 비교
1. `성공` > recycle 화면으로 이동
2. `실패` > 'ID가 틀렸습니다.' or 'PW가 틀렸습니다.' 경고창

### 회원 가입
- 회원가입 클릭 > 회원가입 화면으로 이동 > id(동+호수) 입력 > 중복확인 > DB 데이터와 비교
1. `중복` > '중복입니다.' 알림창
2. `중복 X` > 비밀번호, 비밀번호 확인 입력 > 일치확인 > 가입버튼 클릭 > DB에 등록

### 분리수거
- 자신이 버릴 쓰레기 이미지를 분리수거 쓰레기통에 선택해서 업로드 > 쓰레기 이미지가 적절한 쓰레기통으로 들어갔는지 확인
1. `적절` > 알림창 > 점수 +1
2. `적절 X` > 알림창 > 점수 -1
- 제출버튼 클릭 > 결과페이지로 이동

### 결과
- 분리수거를 통해 적립된 점수들로 회원들의 분리수거 랭킹을 보여줌

<br>
<br>

## 🔧아키텍처
![image](https://user-images.githubusercontent.com/56148289/149078041-f5da0cd8-f796-473c-80b0-d0aca7015de8.png)

<br>
<br>

## 🧰기술 스택
- Front-End
  + HTML, CSS, JavaScript, Ajax
- Back-End
  + Python, Flask, MongoDB
- AI
  + Google Colab, tensorflow
- 협업
  + github, Figma

<br>
<br>

## 🗄️DB 스키마  
|기능|method|url|request|response|
|---|---|---|---|---|
|로그인 기능|POST|/api/login|{'id':id,'pw':'pw'}|/index.html {True(토큰), False}|
|회원가입 기능|GET|/sign_up|.|회원가입 페이지 로드|
|.|POST|/api/sign_up|{'id':id,'pw':'pw'}|sign_up{token}|
|분리수거 기능|GET|/recycle|.|recycle 페이지 로드|
|.|POST|/api/recycle_check|{'trash_image':trash_image}|url:recycle{True/False}|
|분리수거 제출기능|POST|/api/submit|{'id':id,'score':score}|url:result{ranking list}|
|결과|GET|/result|.|result 페이지 로드|

<br>
<br>

## + 추가 결정내용 
### 용어정리
- 배터리 쓰레기통 - e_waste
- 플라스틱 쓰레기통 - plastic
- 고철 쓰레기통 - metal
- 유리 쓰레기통 - glass
- 종이 쓰레기통 - paper
- 음식물 쓰레기통 - organic
- 일반쓰레기 - trash
### mongoDB 저장소
- user : id, pw, count
- trash : trash_image
