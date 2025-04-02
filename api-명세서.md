# 일반 API 명세
 
![](https://img.shields.io/static/v1?label=&message=GET&color=blue)
![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen)
![](https://img.shields.io/static/v1?label=&message=PUT&color=orange)
![](https://img.shields.io/static/v1?label=&message=DELETE&color=red)
 
### API Description
 
> ![](https://img.shields.io/static/v1?label=&message=GET&color=blue) <br>
> code.seholee.com:8082/**example**
 
<details markdown="1">
<summary>Operational Summary</summary>
 
Operational description
 
#### Parameters
 
##### Path
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| id | type | parameter description(optional) | Optional or Required |
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| id | type | parameter description(optional) | Optional or Required |
 
##### Cookies
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| id | type | parameter description(optional) | Optional or Required |
 
##### Body
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| id | type | parameter description(optional) | Optional or Required |
 
#### Response
 
  <details markdown="1">
  <summary>200 OK : description</summary>
 
  ```
  {
    // Response
  }
  ```
  </details>
 
  <details markdown="1">
  <summary>201 Created: description</summary>
 
  ```
  {
    // Response
  }
  ```
  </details>
 
</details>
<br>
 
 
 
 
 ### **AUTH: 로그인**
> ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen) <br>
> `/v1/auth/login`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | 카카오 엑세스 토큰 | **✅ Required** |

#### **Response**

  <details markdown="1">
  <summary>✅ 200 OK : 성공적으로 로그인 된 경우</summary>

  ```json
{
  "code": 2202,
  "message": "login_success",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MTEs..",
    "isUser": true
  }
}
```

  ```json
{
  "code": 2202,
  "message": "login_success",
  "data": {
    "accessToken": null,
    "isUser": false
  }
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패</summary>

```json
{
  "code": 2401,
  "message": "kakao_access_token_expired"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 
 
 ### **AUTH: 회원가입**
> ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen) <br>
> `/v1/auth/register`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | 카카오 엑세스 토큰 | **✅ Required** |

##### Body
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| agreedTermIds | List<Long> | 동의한 약관 ID 내역 | **✅ Required** |

#### **Response**

  <details markdown="1">
  <summary>✅ 201 Created : 성공적으로 회원가입 된 경우</summary>

  ```json
{
  "code": 2203,
  "message": "register_success",
  "data": {
    "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MTEs.."
  }
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패</summary>

```json
{
  "code": 2401,
  "message": "kakao_access_token_expired"
}
```

</details> <details markdown="1"> <summary>❌ 403 Forbidden : 필수 약관을 동의 안 한 경우 </summary>

```json
{
  "code": 2407,
  "message": "required_terms_not_agreed"
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 약관을 찾을 수 없는 경우 </summary>

```json
{
  "code": 2405,
  "message": "terms_id_not_found"
}
```


</details> <details markdown="1"> <summary>❌ 409 Conflict : 유저가 이미 존재할 경우, 유저의 약관 동의 내역이 이미 존재할 경우 </summary>

```json
{
  "code": 2409,
  "message": "user_already_exists"
}
```

```json
{
  "code": 2406,
  "message": "user_agreed_terms_id_already_exists"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 

 ### **AUTH: 약관 동의 불러오기**
> ![](https://img.shields.io/static/v1?label=&message=GET&color=blue) <br>
> `/v1/auth/terms`

<details markdown="1">
<summary>detail</summary>

#### **Response**

  <details markdown="1">
  <summary>✅ 200 OK : 성공적으로 약관 동의를 불러 온 경우</summary>

  ```json
{
  "code": 2201,
  "message": "get_terms_success",
  "data": [
    {
      "termsId": 1,
      "termsTitle": "서비스 이용약관 (필수)",
      "termsContent": "서비스 이용약관\n\n최종 업데이트: 2025-03-13\n\n본 약관은 시운공..."
    },
    {
      "termsId": 2,
      "termsTitle": "개인정보 이용약관 (필수)",
      "termsContent": "개인정보 처리방침\n\n최종 업데이트: 2025-03-13\n\n시운..."
    }
  ]
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 약관이 없을 경우 </summary>

```json
{
  "code": 2403,
  "message": "terms_not_found"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 

 ### **AUTH: 회원탈퇴**
> ![](https://img.shields.io/static/v1?label=&message=DELETE&color=red) <br>
> `/v1/auth/withdraw`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | JWT 토큰 | **✅ Required** |

#### **Response**

  <details markdown="1">
  <summary>✅ 200 OK : 성공적으로 회원탈퇴 된 경우</summary>

  ```json
{
  "code": 2200,
  "message": "withdraw_user_success"
}
```

</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 토큰 넣을 경우(필터) </summary>

```json
{
  "code": 2409,
  "message": "access_token_missing"
}
```

```json
{
  "code": 2410,
  "message": "access_token_malformed"
}
```

```json
{
  "code": 2411,
  "message": "access_token_unsupported"
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패(필터)</summary>

```json
{
  "code": 2400,
  "message": "required_authorization"
}
```

```json
{
  "code": 2408,
  "message": "access_token_expired"
}
```

```json
{
  "code": 2412,
  "message": "access_token_invalid_signature"
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 유저를 찾을 수 없는 경우 </summary>

```json
{
  "code": 2402,
  "message": "user_not_found"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 


 ### **COMPANIES: 기업 검색**
> ![](https://img.shields.io/static/v1?label=&message=GET&color=blue) <br>
> `/v1/companies/name?keyword={keyword}`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Param
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| keyword | String | 키워드 | **✅ Required** |

#### **Response**

  <details markdown="1">
  <summary>✅ 200 OK : 성공적으로 기업을 불러 온 경우</summary>

  ```json
{
  "code": 4200,
  "message": "get_company_name_list_success",
  "data": {
    "companyNameListSize": 5,
    "companyNameList": [
      {
        "companyId": 4,
        "companyName": "삼성SDI"
      },
      {
        "companyId": 5,
        "companyName": "삼성전기"
      },
      {
        "companyId": 19,
        "companyName": "삼성물산"
      },
      {
        "companyId": 20,
        "companyName": "삼성화재해상보험"
      },
      {
        "companyId": 21,
        "companyName": "신한지주"
      }
    ]
  }
}
```

</details> <details markdown="1"> <summary>❌ 400 Bad Request : 키워드 길이가 잘못 된 경우 </summary>

```json
{
  "code": 4400,
  "message": "invalid_keyword_length"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 



 ### **NOTIFICATIONS: 알림 추가**
> ![](https://img.shields.io/static/v1?label=&message=POST&color=brightgreen) <br>
> `/v1/notifications`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | JWT 토큰 | **✅ Required** |

#### **Response**

  <details markdown="1"> <summary>✅ 201 Created : 성공적으로 알림 추가를 한 경우</summary>

  ```json
{
  "code": 5201,
  "message": "notification_subscription_success"
}
```

</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 토큰 넣을 경우(필터) </summary>

```json
{
  "code": 2409,
  "message": "access_token_missing"
}
```

```json
{
  "code": 2410,
  "message": "access_token_malformed"
}
```

```json
{
  "code": 2411,
  "message": "access_token_unsupported"
}
```


</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 값을 넣을 경우 </summary>

```json
{
  "code": 5401,
  "message": "invalid_company_id"
}
```

```json
{
  "code": 700,
  "message": "api_bad_request"
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패(필터)</summary>

```json
{
  "code": 2400,
  "message": "required_authorization"
}
```

```json
{
  "code": 2408,
  "message": "access_token_expired"
}
```

```json
{
  "code": 2412,
  "message": "access_token_invalid_signature"
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 유저를 찾을 수 없는 경우 </summary>

```json
{
  "code": 2402,
  "message": "user_not_found"
}
```

</details> <details markdown="1"> <summary>❌ 409 Conflict : 이미 알림이 존재 할 경우, 알림 미허용 한 경우 </summary>

```json
{
  "code": 5402,
  "message": "notifications_already_exist"
}
```

```json
{
  "code": 5403,
  "message": "required_notification_status"
}
```

</details> <details markdown="1"> <summary>❌ 429 Too_Many_Requests : 최대 알림 기업 개수를 초과할 경우  </summary>

```json
{
  "code": 5405,
  "message": "maximum_number_of_notifications_exceeded"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 
 

 ### **NOTIFICATIONS: 알림 제거**
> ![](https://img.shields.io/static/v1?label=&message=DELETE&color=red) <br>
> `/v1/notifications/{companyId}`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | JWT 토큰 | **✅ Required** |

#### **Response**

  <details markdown="1"> <summary>✅ 200 OK : 성공적으로 알림 제거를 한 경우</summary>

  ```json
{
  "code": 5202,
  "message": "unsubscribe_notification_success"
}
```

</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 토큰 넣을 경우(필터) </summary>

```json
{
  "code": 2409,
  "message": "access_token_missing"
}
```

```json
{
  "code": 2410,
  "message": "access_token_malformed"
}
```

```json
{
  "code": 2411,
  "message": "access_token_unsupported"
}
```


</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 값을 넣을 경우 </summary>

```json
{
  "code": 5401,
  "message": "invalid_company_id"
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패(필터)</summary>

```json
{
  "code": 2400,
  "message": "required_authorization"
}
```

```json
{
  "code": 2408,
  "message": "access_token_expired"
}
```

```json
{
  "code": 2412,
  "message": "access_token_invalid_signature"
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 알림 및 유저를 찾을 수 없는 경우 </summary>

```json
{
  "code": 5404,
  "message": "notification_not_found"
}
```

```json
{
  "code": 5407,
  "message": "user_not_found"
}
```

</details> <details markdown="1"> <summary>❌ 409 Conflict : 알림 미허용 한 경우 </summary>

```json
{
  "code": 5403,
  "message": "required_notification_status"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 1500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 


 ### **NOTIFICATIONS: 추천 알림 기업**
> ![](https://img.shields.io/static/v1?label=&message=GET&color=blue) <br>
> `/v1/notifications/recommended-companies`

<details markdown="1">
<summary>detail</summary>

#### **Parameters**
 
##### Headers
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| Authorization | String | JWT 토큰 | **✅ Required** |

#### **Response**

  <details markdown="1"> <summary>✅ 200 Ok : 성공적으로 추천 알림 기업을 불러 온 경우</summary>

  ```json
{
  "code": 5200,
  "message": "get_recommended_company_success"
}
```

</details> <details markdown="1"> <summary>❌ 400 Bad Request : 잘못된 토큰 넣을 경우(필터) </summary>

```json
{
  "code": 2409,
  "message": "access_token_missing"
}
```

```json
{
  "code": 2410,
  "message": "access_token_malformed"
}
```

```json
{
  "code": 2411,
  "message": "access_token_unsupported"
}
```

</details> <details markdown="1"> <summary>❌ 401 Unauthorized : 인증 실패(필터)</summary>

```json
{
  "code": 2400,
  "message": "required_authorization"
}
```

```json
{
  "code": 2408,
  "message": "access_token_expired"
}
```

```json
{
  "code": 2412,
  "message": "access_token_invalid_signature"
}
```

</details> <details markdown="1"> <summary>❌ 404 Not_Found : 유저를 찾을 수 없는 경우 </summary>

```json
{
  "code": 5407,
  "message": "user_not_found"
}
```

</details> <details markdown="1"> <summary>❌ 500 Internal Server Error : 서버 내부 오류</summary>

```json
{
  "code": 5500,
  "message": "internal_server_error"
}
```

</details> </details> <br> 
 
 
 
# Socket Event Specification
 
## Authentication
 
token 문제로 연결되지 않는 경우 connect_error를 전송.
 
-   invalid token인 경우 Wrong authentication token
-   token이 없는 경우 Authentication token missing
 
socket event는 [발송자]:[이벤트 명] 형식으로 만듭니다.
 
## Server-side
 
### Initial Connection
 
<details markdown="1">
<summary>detail</summary>
 
#### Connect Option
 
| namespace | path | transports | reconnectionAttempts | auth |
| :---: | :---: | :---: | :---: | :---: |
| /chat | /socket.io | ['websocket'] | 2 | {token: [사용자 토큰]} |
 
 
  <details markdown="1">
  <summary>example</summary>
 
  ```
    io(env.prod.apiBaseUrl + '/chat', {
      path: '/socket.io',
      transports: ['websocket'],
      reconnectionAttempts: 2,
      auth: { token: userToken },
    });
  ```
  </details>
 
</details>
<br>
 
 
 
 
 
 
### API Description
 
> ![](https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen)  <br>
> [SENDER]:[EVENTNAME]
 
<details markdown="1">
<summary>Operational Summary</summary>
 
Operational description
 
#### Message Object
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| attribute name | type of attribute | Attribute description(optional) | Optional or Required |
 
 
  <details markdown="1">
  <summary>example</summary>
 
  ```
    // example
  ```
  </details>
 
</details>
<br>
 
 
 
 
 
 
### 예제: 속해있는 모든 채팅방 소켓 room들에 접속 요청
 
> ![](https://img.shields.io/static/v1?label=&message=EMIT&color=brightgreen)  
> client:joinAllChatrooms
 
<details markdown="1">
<summary>detail</summary>
 
해당 사용자가 속해있는 모든 room에 접속 요청을 보냄.
 
#### Message Object
 
| name | type | description | required |
| :---: | :---: | :---: | :---: |
| chatroomIds | integer | 사용자가 속해있는 room id 리스트 | Required |
 
 
  <details markdown="1">
  <summary>example</summary>
 
  ```
    socket.emit("client:joinAllChatrooms", [1, 2]);
  ```
  </details>
<br>