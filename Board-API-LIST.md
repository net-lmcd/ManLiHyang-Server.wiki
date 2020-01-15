## 식별자
Board의 식별자는 Randomly Generated 되어진 UUID이며 이를 "bsn" 이라 칭한다. (ex. e4cb6892-4184-4b41-a784-a06e70746ae2)

1. 게시물 생성, POST /board/{service-code}/

## REQUEST HEADER
-- multipart/form-data

## REQUEST Body
-- form-data

param | type | 상세 
-----|------|-------
writer_id | String | 글 작성자 아이디 (usn),
title | String | 글 제목, 50자 이내 
content | String | 글 내용 255글자 이내
file | Multipart | 책 이미지 
group_seq | int | 게시물 댓글에서 순서를 위한 변수
group_depth | int | 게시물 댓글의 들여쓰기를 위한 변수

## REQUEST EXAMPLE 
```
{
	"writer_id": "18ba6562-ec55-4deb-9ef3-8b42f5733c93", // user테이블의 usn
	"title": "게시물 테스트",
	"content": "게시물 입니다.!,
	"img_url": "http://imgs",
        "file" : 파일 업로드
	"group_seq" : 0,
        "group_depth" : 0,
}
```

## RESPONSE 

### 정상, status code [201, created] 
```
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
6. 게시물 좋아요 누르기             POST /board/{service-code}/like/{board_id}/{liker_id}/{like_cnt}
 -- board_id 는 bsn, liker_id는 usn을 의미함
 -- like_cnt는 현재 게시물의 좋아요 갯수

7. 게시물 좋아요 취소               DELETE /board/{service-code}/like/{board_id}/{liker_id}/{like_cnt}
8. 게시물 좋아요 횟수 및 누른 유저 확인                 GET /board/{service-code}/like/{board_id}
9. 게시물 신고하기                 PUT /board/{service-code}/report/{bsn}/{report_cnt}
 -- report_cnt는 현재 게시물의 신고횟수
10. 배경 이미지 리스트             GET /board/{service-code}/bg-img
    - default 배경 이미지 리스트
11. 책 리스트                    GET /board/{service-code}/book-img
    - default 책 이미지 리스트
12. 카카오 책 리스트 GET /board/{service-code}/Kakao/book?book_name=토비의 스프링&page=1
    -- Parameter : book_name (책이름), page(검색할 페이지 번호)
    -- 결과 값으로 나오는 is_end 값이 true일 경우 다음 페이지 조회 가능. false일 경우 마지막 페이지임. (최초에는 page=1로 조회를 하고 다음 페이지를 조회할때는 is_end 값을 보고 조회 가능한지 판별 필요 )
