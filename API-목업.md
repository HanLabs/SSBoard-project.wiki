## 기획 문서
[HanSJin](https://github.com/HanSJin) 개인 보관, 문의

## API 명세

### 유저 User
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|유저 정보 조회 | GET | | | |유저(나&타인) 정보 조회|
|유저 정보 수정 | PUT | | | |유저 정보 수정|

##### 유저정보 조회
* path: `/users`
* method: `GET`
* query: 
    * page
    * size
* result:
    > ```json
    >{
    >    ...
    >}
    >```
* 참고사항
    > page, size를 입력하지 않으면 전체 유저 조회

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
|게시물 삭제 | POST | | | |게시물 삭제(내꺼만)|

### 게시물 댓글 Comment
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|게시물 댓글 등록 | POST | | | |댓글 추가|
|게시물 댓글 리스트 조회 | GET | | | |댓글 리스트 조회(페이징 x)|
|게시물 댓글 신고하기 | POST | | | |댓글 신고하기 이벤트|
|게시물 댓글 삭제 | POST | | | |댓글 삭제(내꺼만)|

### 채팅방 ChatRoom
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|채팅방 리스트 조회 | GET | | | |채팅방 리스트 조회(+페이징)|
|채팅방 생성 | POST | | | |채팅방 생성(기존것이 있을 수도 있음)|
|채팅방 상세 조회 | GET | | | |채팅방 상세 조회(기존것이 있을 수도 있음)|
|채팅방 나가기 | POST | | | |내 채팅방 리스트 조회 시 나간 채팅방은 내려주지 않음<br>(참고로 채팅방 나간다고 db가 삭제되지 않음.)|

### 쪽지 ChatMessage
|Name|Mothod|Path|Param|Result|Desc|
|:---|:---|:---|:---|:---|:---|
|쪽지 리스트 조회 | GET | | | |대화 쪽지 리스트 조회(+페이징)|
|쪽지 보내기 | POST | | | |대화 쪽지 리스트 조회(+페이징)|