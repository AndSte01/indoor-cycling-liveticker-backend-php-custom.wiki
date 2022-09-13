# 1. Api
This document contains a brief introduction to the api

- [1. Api](#1-api)
  - [1.1. using setup_db](#11-using-setup_db)
    - [1.1.1. parameters](#111-parameters)
    - [1.1.2. behavior](#112-behavior)

## 1.1. using setup_db
This script is used for creating and resetting database tables. It should only be used during setup or testing, in all other cases it is strongly recommended (must) to prevent access through the internet, otherwise predators might misuse it and cause data loss.

### 1.1.1. parameters
| name     | values | meaning                                     | possible errors |
| -------- | ------ | ------------------------------------------- | --------------- |
| `create` | none   | creates the required tables in the database | other           |
| `drop`   | none   | drops (deletes) all the database tables     | other           |

Only the first parameter is evaluated

### 1.1.2. behavior
Here are some behaviors in edge cases.

| case                                                      | behavior                                                 |
| --------------------------------------------------------- | -------------------------------------------------------- |
| `empty($params) \|\| !in_array($paras, ["create", drop"]` | error `MISSING_INFORMATION` returned                     |
| action succeeded                                          | error `SUCCESS` returned                                 |
| action failed                                             | php error, probably with `500` http responds status code |
