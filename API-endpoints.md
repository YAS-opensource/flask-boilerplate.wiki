# API Endpoints #

## Description ##

The API endpoints, how to use them and their responses.

## Usage ##

### 1. `/auth/register` ###

#### Post ####

##### Request #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `username`
2. `password`
3. `account_type`

###### Format ######

```bash
curl --header "Content-Type: application/json" \
    --request POST \
    --data '{"username":"username","password":"password","account_type":"1"}' \
    http://localhost:5000/auth/register
```

##### 1. Response: 200 #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `auth_token`
2. `message`
3. `status`

###### Format ######

```bash
{
  "auth_token": a_token, 
  "message": "Successfully registered.", 
  "status": "success"
}
```

##### 2. Response: 409 #####

If the user already exits.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "User already exists. Please Log in.", 
  "status": "fail"
}
```

##### 3. Response: 401 #####

Any type of errors.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Some error occurred. Please try again.", 
  "status": "fail"
}
```

### 2. `/auth/login` ###

#### Post ####

##### Request #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `username`
2. `password`

###### Format ######

```bash
curl --header "Content-Type: application/json" \
    --request POST \
    --data '{"username":"username","password":"password"}' \
    http://localhost:5000/auth/login
```

##### 1. Response: 200 #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `auth_token`
2. `message`
3. `status`

###### Format ######

```bash
{
  "auth_token": a_token, 
  "message": "Successfully logged in.", 
  "status": "success"
}
```

##### 2. Response: 404 #####

If the user does not exits.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "User does not exist.", 
  "status": "fail"
}
```

##### 3. Response: 500 #####

Any type of errors.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Try again", 
  "status": "fail"
}
```

### 3. `/auth/status` ###

#### GET ####

##### Request #####

###### Headers ######

1. `Authorization`: a token

###### Format ######

```bash
curl --header "Authorization: Bearer your_token" \
     --request GET \
     http://localhost:5000/auth/status
```

##### 1. Response: 200 #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `data`
	- `registered_on`
	- `user_id`
	- `username`
2. `status`

###### Format ######

```bash
{
  "data": {
    "registered_on": date_time, 
    "user_id": id, 
    "username": "username"
  }, 
  "status": "success"
}
```

##### 2. Response: 401 #####

Malformed token.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Bearer token malformed.", 
  "status": "fail"
}
```

##### 3. Response: 401 #####

Expired Token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "You are logged out. Please log in again.", 
  "status": "fail"
}
```

##### 4. Response: 401 #####

Blacklisted token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Token blacklisted. Please log in again.", 
  "status": "fail"
}
```

##### 5. Response: 401 #####

Invalid or missing token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Invalid token. Please log in again.", 
  "status": "fail"
}
```

### 4. `/auth/logout` ###

#### POST ####

##### Request #####

###### Headers ######

1. `Authorization`: a token

###### Format ######

```bash
curl --header "Authorization: Bearer your_token" \
     --request GET \
     http://localhost:5000/auth/status
```

##### 1. Response: 200 #####

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Successfully logged out.", 
  "status": "success"
}
```

##### 2. Response: 401 #####

Malformed token.

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Bearer token malformed.", 
  "status": "fail"
}
```

##### 3. Response: 401 #####

Expired Token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "You are logged out. Please log in again.", 
  "status": "fail"
}
```

##### 4. Response: 401 #####

Blacklisted token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Token blacklisted. Please log in again.", 
  "status": "fail"
}
```

##### 5. Response: 401 #####

Invalid token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Invalid token. Please log in again.", 
  "status": "fail"
}
```

##### 6. Response: 403 #####

Missing token

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": "Provide a valid auth token.", 
  "status": "fail"
}
```

##### 7. Response: 500 #####

Database errors

###### Headers ######

1. `content-type`: application/json

###### Body ######

1. `message`
2. `status`

###### Format ######

```bash
{
  "message": database_error, 
  "status": "fail"
}
```