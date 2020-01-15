### USER
```sql
CREATE TABLE `user` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `usn` varchar(50) NOT NULL,
  `username` varchar(50) NOT NULL,
  `email` varchar(50) NOT NULL,
  `password` varchar(50) NOT NULL,
  `created_at` timestamp NULL DEFAULT CURRENT_TIMESTAMP,
  `notice` tinyint(1) DEFAULT '0',  // 글 추천 설정 여부 0 / 1  
  `notice_chat` tinyint(1) DEFAULT '0',  // 채팅 가능 여부  0 / 1
  `profile_url` varchar(100) DEFAULT NULL,
  `is_blocked` tinyint(1) DEFAULT '0',
  `report_cnt` int(11) DEFAULT '0',
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`),
  KEY `usn` (`usn`)
) ENGINE=InnoDB AUTO_INCREMENT=23 DEFAULT CHARSET=utf8 |
```

### BOARD
```sql
create table board (
id int not null auto_increment,
bsn varchar(50) not null,
writer_id varchar(50) not null,
title varchar(30) not null,
content varchar(255) not null,
like_cnt int(11) default 0,
img_url varchar(255),
img_name varchar(50), // s3에 있는 이미지 file을 지우려면 이름으로 지워야함
bg_img_url(255), // 게시물 배경 이미지
report_cnt int not null default 0,
is_del char(1) not null default 'N', // 댓글이 삭제됬는지 판별하는 변수
group_id varchar(50) not null, // 게시물 그룹 ( 같은 게시물의 댓글이면 같은 group_id를 갖음 )
group_seq int not null, // 게시물 댓글에서의 순서
group_depth int not null, // 게시물 댓글에서의 들여쓰기
created_time timestamp default current_timestamp,
updated_time timestamp default current_timestamp,
primary key(id),
INDEX(bsn(50)),
foreign key(writer_id) REFERENCES user(usn) ON UPDATE CASCADE ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
### LIKES
```sql
create table likes (
id int not null auto_increment,
board_id varchar(50) not null,
liker_id varchar(50) not null,
primary key(id),
foreign key(board_id) REFERENCES board(bsn) ON UPDATE CASCADE ON
DELETE CASCADE,
foreign key(liker_id) REFERENCES user(usn) ON UPDATE CASCADE ON DELETE CASCADE) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```