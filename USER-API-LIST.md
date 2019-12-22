1. 유저 가입, **POST /users**

param | type | 상세 
-----|------|-------
username | String | 유저명 (닉네임), 2글자 ~ 16글자 
email | String | E-Mail Format, 50자 이내 
password | String | 8글자 이상, 24글자 이내 
notice | int | 알림 설정 여부 (0 : off, 1 : on)
notce_chat | int | 채팅 on / off  (0 : off, 1 : on)

### REQUEST EXAMPLE 
```
{
	"username": "이름",
	"email": "smean.lee@naver.com",
	"password": "password,
	"notice": 0,
	"notice_chat" : 0
}
```

### RESPONSE 

**정상, status code 200**
```
{
    "timestamp": 0,
    "service_code": 1000,
    "message": "정상처리 되었습니다."
}
```

**실패, status code 500** 
```
{
    "timestamp": 0,
    "service_code": 1000,
    "message": "유저 생성에 실패하였습니다."
}
```

2. 유저 탈퇴                       DELETE /users/{userid}
3. 유저 정보 수정                  PUT /users/{userid}
4. 유저 비밀번호 변경              PUT /users/password
5. 아이디 찾기                     GET /users/{userid}/id
6. 비밀번호 찾기                   GET /users/{userid}/password
   (바로 변경 or 랜덤 생성 비번) &nbsp;
- 아이디 및 비밀번호 본인인증.. 

7. 아이디 중복 검사                GET /users/{userid}/confirm
8. 유저 정보 조회                  GET /users/{userid}


- USER 식별자 추가 usn
- userid를 usn으로 