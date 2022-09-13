# 1. Api
This document contains a brief introduction to the api

- [1. Api](#1-api)
  - [1.1. placeholder 1](#11-placeholder-1)
  - [1.2. doing authentication](#12-doing-authentication)
    - [1.2.1. errors](#121-errors)
    - [1.2.2. doing basic authentication](#122-doing-basic-authentication)
    - [1.2.3. doing bearer authentication](#123-doing-bearer-authentication)
    - [1.2.4. detecting required authentication and the required scheme to use](#124-detecting-required-authentication-and-the-required-scheme-to-use)
    - [1.2.5. logout](#125-logout)
  - [1.3. working with users](#13-working-with-users)
    - [1.3.1. parameters](#131-parameters)
    - [1.3.2. errors](#132-errors)
    - [1.3.3. layout of a user json](#133-layout-of-a-user-json)
    - [1.3.4. adding a user](#134-adding-a-user)
    - [1.3.5. editing a user](#135-editing-a-user)
    - [1.3.6. remove a user](#136-remove-a-user)

## 1.1. placeholder 1

## 1.2. doing authentication
Authentication is done using one of the below listed methods:

- Basic Authentication (see https://datatracker.ietf.org/doc/html/rfc7617)
- Bearer Authentication (see https://datatracker.ietf.org/doc/html/rfc6750)

Those two methods are used for a good reason, the basic authentication might bee seen as an initial *handshake*, whereas bearer authentication is used for daily business. Therefore basic authentication is only used to get yourself a bearer token (that you then use to authenticate) or in case you want to do some special things with the user account (e. g. if you want to delete the account you need to provide username and password, a bearer token is, for security reasons, not enough). The authentication information is always provided in the header of the request to the protected resource, for the exact layout of the header, have a look at the linked documentation.

Note: Bearer tokens expire after 24 hours, afterwards you need to request a new one.

In the following chapter the implementation and usage of those methods is described.

### 1.2.1. errors
Below you can see a list of all errors that might happen while dealing with users and what their meaning.

| case                                                                                       | error                     | response code |
| ------------------------------------------------------------------------------------------ | ------------------------- | :-----------: |
| authentication without providing authentication details                                    | `AUTHENTICATION_REQUIRED` |      401      |
| authentication is forced due to previous logout                                            | `AUTHENTICATION_REQUIRED` |      401      |
| authentication with wrong authentication method (e. g. using basic when bearer is desired) | `INVALID_REQUEST`         |      401      |
| somehow manage to mangle with headers in a way that makes the entire request invalid       | `INVALID_REQUEST`         |      401      |
| the username doesn't exist                                                                 | `NOT_EXISTING`            |      401      |
| incorrect password or invalid bearer token                                                 | `ACCESS_DENIED`           |      401      |
| the user you tired to use lacks privileges to the resource you tried to access             | `ACCESS_DENIED`           |      401      |

### 1.2.2. doing basic authentication
to do basic authentication follow the instructions given int he ietf standard: https://datatracker.ietf.org/doc/html/rfc7617.

Here is a short summary (that might be incorrect, follow the standard for correct implementation). You want to login the following user:
```json
{
  "name": "Radha",
  "password": "Bala"
}
```
Now you need to concatenate both fields in the following manner `name:password` and encode them with base64 in this case the result is:

`Radha:Bala` ➜ `UmFkaGE6QmFsYQ==`

This then got's packed in the http header:
```http
Authorization: Basic UmFkaGE6QmFsYQ==
```

### 1.2.3. doing bearer authentication
To do bearer authentication you need a bearer token to start with, it can be acquired by making a get request to `../user.php` and authentication using basic authentication.

The bearer token than can be used to authenticate according to https://datatracker.ietf.org/doc/html/rfc6750. A short summary of the standard (that might be incorrect) is given below:

After you received the token (e. g. `UmFkaGE=:0:sj+TMRr//WiJe6W6jdLksKDh8UJWK3VqFiSdmD5BYwYrNFhkhD5+Inx/qOpn9EM25s7ybH05Ot+yxbjvk5FrjA==`) you can use it in your http header in the following maner:
```http
Authorization: Bearer UmFkaGE=:0:sj+TMRr//WiJe6W6jdLksKDh8UJWK3VqFiSdmD5BYwYrNFhkhD5+Inx/qOpn9EM25s7ybH05Ot+yxbjvk5FrjA==
```

### 1.2.4. detecting required authentication and the required scheme to use
To spot wether authorization is required or not is rather easy, just look out for the `401` http response code, if a return contains it you need to authenticate.

To spot the right scheme just have a look at the http header and decide to the list below accordingly:
- `WWW-Authenticate: Basic ...` for basic authentication 
- `WWW-Authenticate: Bearer ...` for bearer authentication

please note that the headers can provide some additional information for example the `realm` meaning the scope the authentication is valid in, you might want to take advantage of that as well, for those details please refer to the standards themselves.

### 1.2.5. logout
Make a get request to `../user.php` with parameter `method=logout`. You need to authenticate with any authentication method. You will be logged out and new credentials will be requested (also all bearer tokens become invalid).


## 1.3. working with users
The following chapter describes how to work with users, all requests go to `../user.php`

### 1.3.1. parameters
| name     | values                            | meaning            | possible errors      |
| -------- | --------------------------------- | ------------------ | -------------------- |
| `method` | `add`\|`edit`\|`remove`\|`logout` | chooses what to do | `PARAM_OUT_OF_RANGE` |

### 1.3.2. errors
Below you can see a list of all errors that might happen while dealing with users and what their meaning.

| case                                                                  | error                     | response code |
| --------------------------------------------------------------------- | ------------------------- | :-----------: |
| `!in_array($method, ["add", "edit", "remove", "logout"])`             | `PARAM_OUT_OF_RANGE`      |      400      |
| no json provided if needed (see [below](#133-layout-of-a-user-json))  | `INVALID_JSON`            |      400      |
| some information is missing (see [below](#133-layout-of-a-user-json)) | `MISSING_INFORMATION`     |      400      |
| adding a user with a username that already exists                     | `ALREADY_EXISTS`          |      400      |
| trying to remove, edit or logout without authentication correctly     | `AUTHENTICATION_REQUIRED` |      401      |

### 1.3.3. layout of a user json
``` json
{
  "name": "name",
  "password": "secret",
}
```
| element  | value    | description          |  add  | edit  | remove |
| -------- | -------- | -------------------- | :---: | :---: | :----: |
| name     | `string` | Name of the User     |   X   |       |        |
| password | `string` | Password of the user |   X   |   X   |        |

`X`: required by the method naming the column, if it is missing you will get `MISSING_INFORMATION` in return.

### 1.3.4. adding a user
Make a **POST** request with parameter `method=add` and a body containing a json with the fields name and password (for more json details see [above](#122-layout-of-a-user-json)).

Possible returns:
- If a user with the same name already exists, you will get `ALREADY_EXISTING` in return.
- If your json contained invalid characters, you get `INVALID_CHARACTERS` in return.
- If you successfully added a user you will get `SUCCESS` in return.
- see [above](#122-layout-of-a-user-json) for `MISSING_INFORMATION`

### 1.3.5. editing a user
Make a **POST** request with parameter `method=add` and a body containing a json containing the fields you want to change (e. g. password). To edit a user you need to authenticate using the basic method (see authentication for more details). If you change any element of a user, all bearer tokens will become invalid (the did anyways since you authenticated with basic). If the editing process was successful you will get `SUCCESS` in return with a `200` response code.

Possible returns:
- If your json contained invalid characters, you get `INVALID_CHARACTERS` in return.
- If you successfully added a user you will get `SUCCESS` in return. (with 200 response code)
- see above for `MISSING_INFORMATION`

### 1.3.6. remove a user
Make a get request with parameter `method=remove`. You need to authenticate.

Possible returns:
- If you successfully removed the user you will get `SUCCESS` in return.
