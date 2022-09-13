# 1. Api
This document contains a brief introduction to the api

- [1. Api](#1-api)
  - [1.1. placeholder 1](#11-placeholder-1)
  - [1.2. placeholder 2](#12-placeholder-2)
  - [1.3. working with competitions](#13-working-with-competitions)
    - [1.3.1. parameters](#131-parameters)
    - [1.3.2. behavior](#132-behavior)
    - [1.3.3. layout of a competition json](#133-layout-of-a-competition-json)
    - [1.3.4. adding a competition](#134-adding-a-competition)
    - [1.3.5. editing/removing a competition](#135-editingremoving-a-competition)
    - [1.3.6. get competitions](#136-get-competitions)

## 1.1. placeholder 1
## 1.2. placeholder 2

## 1.3. working with competitions
everything regarding a competition is done with `competition.php`. To add or update a competition the url parameter `method` must be set (values described below) and the request must be of type `POST`. If you make a GET (or POST) request with no parameters, you will get an array containing the last 10 competitions. (NOTE: don't make `method` or `days` or similar a POST parameter instead add it to the url)

### 1.3.1. parameters
| name     | values                          | meaning                                                                              | possible errors                             |
| -------- | ------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------- |
| `method` | `add`\|`edit`\|`remove`\|`null` | chooses what to do                                                                   | `PARAM_OUT_OF_RANGE`                        |
| `days`   | `int`                           | how many days back from today competition should be displayed (absolute value taken) | `NaN`, `PARAM_OUT_OF_RANGE`                 |
| `limit`  | `int` (max. 100, default 10)    | how many results you want to get                                                     | `NaN`, `PARAM_OUT_OF_RANGE`                 |
| `id`     | `int`                           | get competition with special id                                                      | `NaN`, `PARAM_OUT_OF_RANGE`, `NOT_EXISTING` |

### 1.3.2. behavior
Here are some behaviors in edge cases.

| case                                                    | behavior                                                        |
| ------------------------------------------------------- | --------------------------------------------------------------- |
| `!in_array($method, ["add", "edit", "remove", "null"])` | error `PARAM_OUT_OF_RANGE` returned                             |
| `$days<1 && $days>=0`                                   | only the competition of today is returned                       |
| `$days = null`                                          | the last `$limit` (default 10) competitions are returned        |
| `$limit<1 && $limit>=0`                                 | no competitions will be returned (behavior of `LIMIT 0` in SQL) |
| `is_nan($days) \|\| is_nan($limit) \|\| is_nan($id)`    | error `NaN` is returned                                         |
| `$days<0 \|\| $limit<0 \|\| $limit>100 \|\| $id<1`      | error `PARAM_OUT_OF_RANGE` returned                             |

If you're searching for a competition by id and it doesn't, you get an `NOT_EXISTING` error returned.

### 1.3.3. layout of a competition json
``` json
{
  "id": 12,
  "date": "2021-11-30",
  "name": "name",
  "location": "location",
  "credential": "credential",
  "areas": 3,
  "feature_set": 1,
  "live": true
}
```
| element     | value     | description                                            | `method=add` | `method=update`<br>`method=remove` | returned on request |
| ----------- | --------- | ------------------------------------------------------ | :----------: | :--------------------------------: | :-----------------: |
| id          | `integer` | the id to identify the competition (>1)                |              |                 X                  |          X          |
| date        | `string`  | date in (`YYYY-MM-DD`) (leaned on ISO 8601)            |      ~       |                 ~                  |          X          |
| name        | `string`  | Name of the Competition                                |      ~       |                 ~                  |          X          |
| location    | `string`  | Name of the place the competition is taking place      |      ~       |                 ~                  |          X          |
| credential  | `string`  | keyword used to authenticate                           |      X       |                 X                  |                     |
| areas       | `integer` | The number of areas on location (`0` is allowed)       |      ~       |                 ~                  |          X          |
| feature_set | `integer` | describing the used api level (see fronted for values) |      ~       |                 ~                  |          X          |
| live        | `boolean` | decides wether a competition is considered live or not |      ~       |                 ~                  |          X          |

only relevant if using the `method` parameter:</br>
`~`: This field is used by the method, but the desired action won't fail if it is missing.</br>
`X`: This field is required for the desired action, not providing it will lead to an error message.

### 1.3.4. adding a competition
Make a POST request with param `method=add`, add a json with required elements (see above) to the body. The return is the added competition or errors.

behavior:
- If a similar competition with same **date** and **name** and **location** exists, the error `ALREADY_EXISTS` will be returned. (Note: you can add a competition with same name and location but different date)
- If you don't provide a credential or it is empty after removing invalid characters you will get the `MISSING_INFORMATION` error.
- If your JSON is invalid you will get `INVALID_JSON`.

example:
```bash
curl -X POST -H 'Content-Type: application/json' -d '{"date":"2021-11-30", "name":"Demo Competition 1", "location":"Demo Location", "credential":"secret_password", "areas":3, "feature_set":1, "live":true}' 'http://localhost/liveticker/dev/competition.php?method=add'
```

### 1.3.5. editing/removing a competition
Make a POST request with param `method=update` (or `method=remove` if you want to remove it), add a json with required elements (see above) to the body. The return is the updated (removed) competition or errors. Don't use the `id` parameter in the request, you need to specify the id in the json.

behavior:
- If you don't specify an id in your json, you will get the `MISSING_INFORMATION` error.
- If there is no competition with the id you provided (you can't change the nonexistent), you will get the `NOT_EXISTING` error.
- If the provided id is `<1`, you will get the `PARAM_OUT_OF_RANGE` error.
- If the credentials you provided don't match the ones stored in the database, you get the `ACCESS_DENIED` error.
- If your JSON is invalid you will get `INVALID_JSON`.

example: edit competition
```bash
curl -X POST -H 'Content-Type: application/json' -d '{"id":12, "date":"2021-11-30", "name":"Demo Competition 1", "location":"Demo Location", "credential":"secret_password", "areas":3, "feature_set":1, "live":true}' 'http://localhost/liveticker/dev/competition.php?method=edit'
```

example: remove competition
```bash
curl -X POST -H 'Content-Type: application/json' -d '{"id":12, "credential":"secret_password"}' 'http://localhost/liveticker/dev/competition.php?method=remove'
```

### 1.3.6. get competitions
If you make a GET (or POST) request with no parameters, you will get an array containing the last 10 competitions. If you add the parameter `days` you can choose how many days back you wan't to get competitions. If you add the parameter `limit` you can choose how many competitions you want to get. Competitions will be sorted by date, descending.

example: get last (by Date) 10 competitions.
```bash
curl -X GET http://localhost/liveticker/dev/competition.php
```

example: get competitions of the last two days, but not more than 10
```bash
curl -X GET http://localhost/liveticker/dev/competition.php?days=2
```

example: get competitions of the last 5 days, but not more than 34
```bash
curl -X GET http://localhost/liveticker/dev/competition.php?days=5&limit=34
```

example: get competition with id=2
```bash
curl -X GET http://localhost/liveticker/dev/competition.php?id=2
```
