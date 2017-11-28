# Table of Contents
1. [Sign-in](#sign-in)
1. [Sign-up](#sign-up)
1. [Change password](#change-password)
1. [Change email](#change-email)
1. [Request header](#request-header)
1. [Authorization](#authorization)
1. [Response to errors](#response-to-errors)
1. [Get user information](#get-user-information)
1. [Change ballot data](#change-ballot-data)
# API Documentation
## Sign-in
#### Target URL
`ServerURL + "/signin"`

#### Request
Method: `POST`

###### Example
```
{
  "username": "testUsername",
  "password": "testPassword"
}
```

###### Fields
| Global element | Description              | Type   | required |
|:-------------- |:------------------------ | ------ | -------- |
| username       | The username of the user. Maximum 20 characters. | string | required |
| password       | The password of the user | string | required |

#### Response
Possible status: `Code: 200, 400`

If credential is wrong, refer to response to [response to errors](#response-to-errors) section.

If credential is correct, following response will be returned.

###### Example
`Code: 200 OK`
```
{
  "JWT": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE4Njk3NTA5NTMsImlzcyI6InZvdGluZy1zeXN0ZW0iLCJyb2wiOiJ1c2VyIiwidXNyIjoidGVzdFVzZXJuYW1lIn0.IlmGRoI7Rk_hzBaQ8XNa-o65nh_hCZNN36fmrvXhssjk0-S-VVn9N3I6voGwQfhn2uwIi-u2QhL8lIsBizPn9km55r2Tiy8FjHM0uej0WvqVfavdLfkxKnOHw7onOCeee8LYP5iJNbz_-6ATOPRIfB3Pp77i3FroqCLMgLmJ9u96vL4oOEqj7EsDxwY2TfcQb1wHImZWqfOguvMT--VDOF9sWjvRIubFlWik8bffahw90wv-jySmPtbQkLHmN057IYBrE1F5T65ELbvPSfyBnT0XYqlIc72YYe6kxZCn2bR4kXmQ-y0Dm_0PGILttClPxwpzEzk99v0jr8upXFOJ8BzOBayRRUJ5BvGpsWHKgQ20TGmfCJoc9VCyWLNXCWcsh-gTg0VjFyzJZdUsYOSvnCTtR1Bck3gNRbuBGvCbmf9VnytyAht3F0uQfzi-s8nSfmjMCbIU4YcrzvHlAFxqqLGAzSSzq3E6sVoP5nIt_0470ZZUfgkZU9WHE1y_lSuNJBCrsKTOZgK-yvWHJQaBE_FKuUtQPRyNlVq1LR-FUIAEzs1TGbR2mdSwy0AVibHsj9cSgMMNd24KfIjFsT4zwlqRqrIr7Uc25WH6MDed9j6bY_wrL0n7aFL8xxUa35EW_Ql_v-wJEo5b-odZBKZ5MpGr3HYQZT9zrkUc8q6ULCE"
}
```

###### Fields
| Global element | Description                      | Type   |
|:-------------- |:-------------------------------- | ------ |
| JWT            | The newly issued json web token. | string |

## Sign-up
#### Target URL
`ServerURL + "/signup"`
#### Request
Method: `POST`

###### Example
```
{
  "firstName": "testFirstname",
  "lastName": "testLastname",
  "username": "testUsername",
  "password": "testPassword",
  "email": "test@email.com",
  "ufid": "12345678"
}
```

###### Fields
| Global element | Description                                                                     | Type   | required |
|:-------------- |:------------------------------------------------------------------------------- | ------ | -------- |
| firstName      | The first name of the user. Once assigned can't changed. Maximum 20 characters. | string | required |
| lastName       | The last name of the user. Once assigned can't changed. Maximum 20 characters.  | string | required |
| username       | The username of the user. Once assigned can't changed. Maximum 20 characters.   | string | required |
| password       | The password of the user.                                                       | string | required |
| email          | The email of the user. Maximum 255 characters.                                  | string | required |
| ufid           | The UFID of user, 8 character digit.                                             | string | required         |


#### Response
Possible status: `Code: 200, 400.`

If error occur, such as username is taken, refer to [response to errors](#response-to-errors) section.

If successful, an empty response with 200 OK will be returned.

## Change password
#### Target URL
`ServerURL + "/changePassword"`

#### Request
Method: `POST`

This request require authorization header, refer to [authorization](#authorization) section.

###### Example
```
{
  "password": "testPassword",
  "newPassword": "testPassword"
}
```

###### Fields
| Global element | Description       | Type   | required |
|:-------------- |:----------------- | ------ | -------- |
| password       | Previous password | string | required |
| newPassword    | The new password  | string | required |

#### Response
Possible status: `Code: 200, 400`

If error occur, such as wrong password, refer to [Response to errors](#response-to-errors) section.

If successful, an empty response with status 200 will be returned.

## Change email
#### Target URL
`ServerURL + "/changeEmail"`

#### Request
Method: `POST`

This request require authorization header, refer to [authorization](#authorization) section.

###### Example
```
{
  "newEmail": "test2@email.com"
}
```

###### Fields
| Global element | Description       | Type   | required |
|:-------------- |:----------------- | ------ | -------- |
| newEmail       | New email | string | required |


#### Response
Possible status: `Code: 200, 400`

If error occur, such as invalid JWT, refer to [Response to errors](#response-to-errors) section.

If successful, an empty response with status 200 will be returned.


## Request Header
To provide how request header should look like, here is an example.
Some header below may not required.

Usually, these header will automatically generated by REST API packages.

```
accept:application/json, text/plain, */*
accept-encoding:gzip, deflate, br
accept-language:en-US,en;q=0.9,ja;q=0.8,zh;q=0.7
connection:keep-alive
content-length:150
content-type:text/plain
host:localhost:5555
origin:http://localhost:4200
referer:http://localhost:4200/signup
user-agent:Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/62.0.3202.62 Safari/537.36
```

## Authorization
To request authorization, Authorization header should be added.
The JWT should be provided in Authorization header

###### Example
```
Authorization:Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE4NjkyMzI0NzAsImlzcyI6InZvdGluZy1zeXN0ZW0iLCJyb2wiOiJ1c2VyIiwidXNyIjoidGVzdFVzZXJuYW1lIn0.JTIinXTucF7OuKG7onpYLAO-e0v13CHUW5jIuJr4yWu8a9Rl9cRJcBBeUuIIOFl37GrPUgsHWn21jGLV4Ed-K-S1PHS7Hi_5ys2_mRlW-6xCHaf6AY5pCXcl6zSJfbd-RmG7FxpLYZPKyNSEo7oHtC7WtuocrI2KKyhfeIdYw9qU8o1iyEwoV-l5leaeFXQvX7Lt13cczuCA1atLPYSc8mls8rpMOzBV_0idJmCqkudeZgqeL6FwhgNU2YEE3WOx-GsztOBAl7uQZHayd1YliGjRkvwkw7gw3B1fqOirFseA6GSx-TsT_oMmOfUN2XQxlYMQdlLAfM4uAmy_u8wFoiGQzqXq8w9SXDHIUtixSo7-gt9uSp4MEfVotfnfdEZm7PMpxGeb7wUZTXY94ut-MFMaxEFAkyLwy294RUip846AklpZpxFAnP-yy71K4h9jQPF_w8yg42agvX7Z_XWO0MmwSQa6kLfPcjudXmEFTVeZFlcDYtRBU6O9zGqhiBQivGlN7Mw3JH8EgOrfU63yWn0j8DGf90E29_Z6XYPfXabKR1AKKj7Djpt0jGEz4RG_Y6wQl7KEAvYuBwGgzMZ06FEsX1FxWREraKe5zqdmeZTKZTXRdGG9PWhghTHptQ3CQvRh-GlH6xckGrLp_Fgun-EdPD4QAA9yXccnzJ5qrNw
```

## Response to errors
#### General error message.
###### Code
400, Bad request.

###### Example
```
{
  "message": "Username and password combination does not exist."
}
```

###### Fields
| Global element | Description                                     | Type   |
|:-------------- |:----------------------------------------------- | ------ |
| message        | Informative message to tell what error occurred | string |

## Get user information
#### Target URL
`ServerURL + "/whoami"`

#### Request
Method: `GET`

This request require authorization header, refer to [authorization](#authorization) section.


###### Fields
| Global element | Description       | Type   | required |
|:-------------- |:----------------- | ------ | -------- |
| newEmail       | New email | string | required |


#### Response
Possible status: `Code: 200, 400`

If error occur, such as invalid JWT, refer to [Response to errors](#response-to-errors) section.

If successful, an empty response with status 200 will be returned.

###### Example response

```
{
  "Username": "testUsername",
  "FirstName": "testFirstname",
  "LastName": "testLastname",
  "Email": "test@Email.com",
  "Ufid": "12345678"
}
```
## change-ballot-data

#### Target URL
`ServerURL + "/ballotcheck"`

#### Request
Method: `POST`

   This Method requires the front end send a JSON contains the changed answers and election ID.
###### Example response
```
{
"BallotID": 102,
"ElectionID": 1,
"Results":["Answer1","Answer2","Answer3"]
}
```