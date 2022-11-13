# 1. Api
This document contains a brief introduction to the api

- [1. Api](#1-api)
  - [1.1. placeholder1](#11-placeholder1)
  - [1.2. placeholder2](#12-placeholder2)
  - [1.3. placeholder3](#13-placeholder3)
  - [1.4. working with disciplines](#14-working-with-disciplines)
    - [1.4.1. parameters](#141-parameters)
    - [1.4.2. behavior](#142-behavior)
    - [1.4.3. layout of a discipline json](#143-layout-of-a-discipline-json)
      - [1.4.3.1. type](#1431-type)
    - [1.4.4. getting disciplines](#144-getting-disciplines)
    - [1.4.5. adding a user](#145-adding-a-user)
    - [1.4.6. editing a user](#146-editing-a-user)
    - [1.4.7. remove a user](#147-remove-a-user)
    - [1.4.8. logout](#148-logout)

## 1.1. placeholder1

## 1.2. placeholder2

## 1.3. placeholder3

## 1.4. working with disciplines

id is prioritized over competition when getting an discipline.

if you want to remove or edit a discipline competition is ignored (the competition in the database is used)








### 1.4.1. parameters
| name          | values                  | meaning                                                                                                               | possible errors                             |
| ------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `method`      | `add`\|`edit`\|`remove` | chooses what to do                                                                                                    | `PARAM_OUT_OF_RANGE`                        |
| `competition` | `int`                   | the id of the competition you want to work with, note there is no distinction between Nan and not providing it at all | `MISSING_INFORMATION`, `PARAM_OUT_OF_RANGE` |
| `timestamp`   | `int`                   | timestamp after which modifications should be reported                                                                | `NAN`                                       |

### 1.4.2. behavior
Here are some behaviors in edge cases.

| case                                            | behavior                             |
| ----------------------------------------------- | ------------------------------------ |
| `!in_array($method, ["add", "edit", "remove"])` | error `PARAM_OUT_OF_RANGE` returned  |
| `!is_int($competition)`                         | error `NAN` returned                 |
| `$competition == null`                          | error `MISSING_INFORMATION` returned |
| `$competition < 1`                              | error `PARAM_OUT_OF_RANGE` returned  |
| `!is_int($timestamp)`                           | error `NAN` returned                 |

### 1.4.3. layout of a discipline json
``` json
{
  "id": 1,
  "discipline": 15,
  "start_number": 100,
  "name": "abc",
  "club": "def",
  "score_submitted": 0,
  "score_accomplished": 0,
  "time": 0,
  "finished": true
}
```
| element       | value    | description                                            |  add  | edit  | remove |
| ------------- | -------- | ------------------------------------------------------ | :---: | :---: | :----: |
| id            | `int`    | Id of the discipline                                   |   X   |   X   |        |
| competition   | `int`    | Id of the competition the discipline is assigned to    |   X   |   X   |        |
| type          | `int`    | Type of the discipline (see below)                     |
| fallback_name | `string` | Fallback name used in case type is `-1`                |
| round         | `int`    | Round of the competition the disciplines is located in |
| finished      | `bool`   | Wether the discipline is finished or not               |

`X`: required by the method naming the column, if it is missing you will get `MISSING_INFORMATION` in return.

#### 1.4.3.1. type
Type is an integer which decodes the type (meaning gender, age group etc.) of a discipline bitwise. If you can't use type you can still use the fallback name.
If you can't set the type (e. g. lack of support in application set it to **`-1`**!)

| ...                    | `000`      | `0`    | `000` |
| ---------------------- | ---------- | ------ | ----- |
| reserved (must be `0`) | Discipline | gender | age   |
      
|       | Discipline                     |
| ----- | ------------------------------ |
| `000` | Single artistic cycling        |
| `001` | Pair artistic cycling          |
| `010` | Artistic Cycling Team 4 (ACT4) |
| `011` | Artistic Cycling Team 6 (ACT6) |
| `110` | Unicycle Team 4                |
| `111` | Unicycle Team 6                |

|     | gender     |
| --- | ---------- |
| `0` | male, open |
| `1` | female     |

|       | age         |
| ----- | ----------- |
| `000` | reserved    |
| `001` | Pupils  U11 |
| `010` | Pupils  U13 |
| `011` | Pupils  U15 |
| `100` | Juniors U19 |
| `101` | Elite       |

### 1.4.4. getting disciplines
To get disciplines you make a `GET` request with parameter `competition` set to the competition you want to get the disciplines from. If you requested disciplines previously you can also set `timestamp` to the integer that was contained in the previous answer as the first array element.

The answer to the request will contain (either an error if something wasn't quiet right) or an array decoded as json. The first element is always a unix timestamp that you can later on use to get delta updates (see paragraph above), the following elements are disciplines that matched your request. A sample answer might look like:
```json

```

First element in return array is always the new timestamp



































### 1.4.5. adding a user
use `method=add` with user json containing name and password.

Possible returns:
- If a user with the same name already exists, you will get `ALREADY_EXISTING` in return.
- If your json contained invalid characters, you get `INVALID_CHARACTERS` in return.
- If you successfully added a user you will get `SUCCESS` in return.
- see above for `MISSING_INFORMATION`

### 1.4.6. editing a user
use `method=edit` with user json containing name and password. You will be asked to authenticate with your current username and password, if authentication was successful, your new username and your new password will be the ones defined in the json (yes you can change name and password at the same time).

Possible returns:
- If your json contained invalid characters, you get `INVALID_CHARACTERS` in return.
- If you successfully added a user you will get `SUCCESS` in return.
- see above for `MISSING_INFORMATION`

### 1.4.7. remove a user
use `method=remove`. You will be asked to authenticate with your current username and password, if authentication was successful, your user will be removed.

Possible returns:
- If you successfully removed the user you will get `SUCCESS` in return.

### 1.4.8. logout
use `method=logout`. You will be logged out and new credentials will be requested.