- 개발 진행
     - [김 효진](https://github.com/hyozkim)
     
- 기능
    0. 회원가입에 필요한 정보 입력(이름,이메일,패스워드) 
    1. 이메일 중복 확인
    2. 회원가입
    
- API
    1. POST /user/exists
        - Request
       ```
       {    
            "email":"test@gmail.com"
       }
       ```
       - Response
       ```
       {
            boolean
       }
       ```
    
    2. POST /user/join
        - Request 
        ```
        {    
            "name":"이순신",
            "email":"test@gmail.com"
            "password":"test1234"
        }
       ```
       
       - Response
        ```
        {
            "user": {
                "seq": 1,
                "name": "이순신",
                "email": "test@gmail.com",
                "loginCount": 0,
                "lastLoginAt": null,
                "createAt": "2020-04-29T17:51:37.3157738"
            }
        }
        ```