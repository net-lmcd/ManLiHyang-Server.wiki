## 식별자
Board의 식별자는 Randomly Generated 되어진 UUID이며 이를 "bsn" 이라 칭한다. (ex. e4cb6892-4184-4b41-a784-a06e70746ae2)

1. 게시물 생성, **POST /board/{service-code}/**

## REQUEST Body

param | type | 상세 
-----|------|-------
username | String | 유저명 (닉네임), 2글자 ~ 16글자 
email | String | E-Mail Format, 50자 이내 
password | String | 8글자 이상, 24글자 이내 
notice | int | 알림 설정 여부 (0 : off, 1 : on)
notce_chat | int | 채팅 on / off  (0 : off, 1 : on)

## REQUEST EXAMPLE 
```
{
	"writer_id": "18ba6562-ec55-4deb-9ef3-8b42f5733c93", // user테이블의 usn
	"title": "게시물 테스트",
	"content": "게시물 입니다.!,
	"img_url": "http://imgs",
	"group_seq" : 0,
        "group_depth" : 0,
        "created_time": "2019-12-29 16:09:00"
        "created_time": "2019-12-29 16:10:00"
}
```

## RESPONSE 

### 정상, status code [201, created] 
{
    "timestamp": 1577020382617,
    "service_code": 1001,
    "message": "정상처리 되었습니다."
}
```

### 실패, status code [500, Internal Server Error]
```
{
    "timestamp": 1577020382617,
    "service_code": 1001,
    "message": "유저 생성에 실패하였습니다."
}
```

2. 게시물 삭제                    DELETE /board/{service-code}/{bsn}
3. 게시물 수정                    PUT /board/{service-code}/{bsn}
4. 게시물 (전체)조회               GET /board/{service-code}
5. 게시물 상세조회                 GET /board/{service-code}/{bsn}
6. 게시물 좋아요 누르기             POST /board/{service-code}/like/{board_id}/{liker_id}
 - board_id 는 bsn, liker_id는 usn을 의미함

7. 게시물 좋아요 취소               DELETE /board/{service-code}/like/{board_id}/{liker_id}
8. 게시물 좋아요 횟수 및 누른 유저 확인                 GET /board/{service-code}/like/{board_id}
9. 게시물 신고하기                 PUT /board/{service-code}/report/{bsn}/{report_cnt}
 - report_cnt는 현재 게시물의 신고횟수
