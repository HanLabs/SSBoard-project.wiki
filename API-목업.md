## 기획 문서
[HanSJin](https://github.com/HanSJin) 개인 보관, 문의

## API 명세

### 유저 User
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|유저 정보 조회 | GET | | | |유저(나&타인) 정보 조회|
|유저 정보 수정 | PUT | | | |유저 정보 수정|


### 인증 Authorization
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|Sign In | POST | | | |로그인|
|Sign Out | POST | | | |회원가입|
|Token Refresh | POST | | | |토큰 갱신|

### 게시물 Feed
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|게시물 등록 | POST | | | |게시물 등록|
|게시물 리스트 조회 | GET | | | |게시물 리스트 조회(+페이징)|
|게시물 상세 조회 | GET | | | |게시물 상세 조회|
|게시글 좋아요 | POST | | | |게시물 좋아요 이벤트|
|게시글 싫어요 | POST | | | |게시물 싫어요 이벤트|
|게시글 신고하기 | POST | | | |게시물 신고하기 이벤트|

### 게시물 댓글 Comment
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|게시물 댓글 조회 | GET | | | |댓글 리스트 조회(페이징 x)|
|게시물 댓글 등록 | POST | | | |댓글 추가|
|게시물 댓글 신고하기 | POST | | | |댓글 신고하기 이벤트|