1. 유저 가입                       POST /users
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