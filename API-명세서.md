## apis
| 멤버 | 포스트 | 댓글 | 
| :--------: | :--------: | :--------: |
| [member](#member) | [post](#post) | [comment](#comment) | 

## member
| Members | Descriptions |
|--|--|
| **POST** /api/member/signup | [회원가입](#회원가입-post-apimembersignup) | 
| **POST** /api/member/login | [로그인](#로그인-post-apimemberlogin) | 
| **POST** /api/auth/member/logout | [로그아웃](#로그아웃-post-apiauthmemberlogout) | 

### 회원가입 POST /api/member/signup
- 프론트에서 이메일, 비밀번호, 이름을 보내줍니다.

**Request parameters**
| Parameter | Type | Description
|--|--|--
| emailId | string | 유저가 사용할 이메일입니다.
| nickname | string | 유저의 닉네임 입니다.
| password | string | 유저가 사용할 비밀번호입니다.
| passwordConfirm | string | 유저의 사용할 비밀번호를 다시한번 입력 받습니다.


**Response**
```
{
    id : 3,
    username : “user1”,
    email : “user1@naver.com”,
    createdAt: “2022-10-20T19:50:30.548”
}
```
