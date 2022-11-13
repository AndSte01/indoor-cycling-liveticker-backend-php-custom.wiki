# 1. Database
This file contains the documentation of the database and it's tables.

- [1. Database](#1-database)
  - [1.1. General](#11-general)
    - [1.1.1. Configuration](#111-configuration)
  - [1.2. Tables](#12-tables)
    - [1.2.1. users](#121-users)
    - [1.2.2. competitions](#122-competitions)
    - [1.2.3. disciplines](#123-disciplines)
    - [1.2.4. results](#124-results)
    - [1.2.5. scoreboard](#125-scoreboard)
  - [1.3. Behavior](#13-behavior)


## 1.1. General
This program is written and tested with a MySQL server and InnoDB engine, but MariaDB (or similar) might also work (not tested).

### 1.1.1. Configuration
To configure the database have a look at `[/src]/db/db_config.php`. You really only need to change the values grouped in `db_config`, values in `db_kwd` only should changed if really necessary (this is just a measurement to prevent bugs were internally the wrong constant was used).

Please be aware that the entries int the config file should be valid (have a look at supported characters of your database etc.).


## 1.2. Tables
A small entity-relationship-model of the tables and how their fields are interacting

![entity-relationship-model](database-liveticker-erm.svg)

For more detailed information have a look at the [phpMyAdmin report](database-liveticker.pdf)

### 1.2.1. users
| column           | typ             | not null | default | extra                        | content                                   |
| ---------------- | --------------- | :------: | ------- | ---------------------------- | ----------------------------------------- |
| ID               | `INT`           |    X     |         | `AUTO_INCREMENT PRIMARY KEY` | Id of the user                            |
| name             | `text`          |    X     |         |                              | Name of the user                          |
| role             | `INT`           |    X     | 0       |                              | Role of the user (e. g. Admin)            |
| password_hash    | `VARBINARY(64)` |    X     |         |                              | hashed password of the user               |
| password_salt    | `VARBINARY(64)` |    X     |         |                              | salt used for hashing user password       |
| binary_timestamp | `TIMESTAMP`     |          |         |                              | time the binary token was generated       |
| binary_token     | `VARBINARY(64)` |          |         |                              | binary token used as part of bearer token |

### 1.2.2. competitions
| column      | typ          | not null | default          | extra                                                                      | content                                       |
| ----------- | ------------ | :------: | ---------------- | -------------------------------------------------------------------------- | --------------------------------------------- |
| ID          | `INT`        |    X     |                  | `PRIMARY_KEY`                                                              | Id of the competition                         |
| date        | `date`       |    X     | `CURRENT_DATE()` |                                                                            | Date of the competition                       |
| name        | `text`       |          |                  |                                                                            | Name of the competition                       |
| location    | `text`       |          |                  |                                                                            | Location where the competition takes place    |
| user        | `INT`        |    ~     |                  | `FOREIGN KEY ... REFERENCES user(ID) ON DELETE SET NULL ON UPDATE CASCADE` | Id of the user the competition is assigned to |
| areas       | `TINYINT(1)` |    X     | 0                |                                                                            | Number of areas in the competition            |
| feature_set | `TINYINT(1)` |    X     | 0                |                                                                            | feature set of the competition                |
| live        | `TINYINT(1)` |    X     | 0                |                                                                            | Wether competition is live (1) or not (0)     |

`~`: The database allows null, but the adaptor (part of this software) explicitly prevents the value from being written to the database.

### 1.2.3. disciplines
| column        | typ          | not null | default               | extra                                                                            | content                                               |
| ------------- | ------------ | :------: | --------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------- |
| ID            | `INT`        |    X     |                       | `AUTO_INCREMENT PRIMARY_KEY`                                                     | The id of the discipline                              |
| timestamp     | `TIMESTAMP`  |    X     | `current_timestamp()` | `ON UPDATE current_timestamp()`                                                  | Timestamp for calculating deltas                      |
| competition   | `INT`        |    X     |                       | `FOREIGN KEY ... REFERENCES competition(ID) ON DELETE CASCADE ON UPDATE CASCADE` | Id of the competition the discipline is assigned to   |
| type          | `TINYINT(1)` |    X     | -1                    |                                                                                  | type of the discipline                                |
| fallback_name | `text`       |          |                       |                                                                                  | The name used in case type couldn't be set            |
| area          | `TINYINT(1)` |    X     | 1                     |                                                                                  | Area of the competition the discipline takes place on |
| round         | `TINYINT(1)` |    X     | 0                     | `UNSIGNED`                                                                       | Round of the competition the discipline is located in |
| finished      | `TINYINT(1)` |    X     | 1                     |                                                                                  | Wether the discipline is finished or not              |

### 1.2.4. results
| column             | typ          | not null | default               | extra                                                                           | content                                                         |
| ------------------ | ------------ | :------: | --------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| ID                 | `INT`        |    X     |                       | `AUTO_INCREMENT PRIMARY KEY`                                                    | The id of the result                                            |
| timestamp          | `TIMESTAMP`  |    X     | `current_timestamp()` | `ON UPDATE current_timestamp()`                                                 | Timestamp for calculating deltas                                |
| discipline         | `INT`        |    X     |                       | `FOREIGN KEY ... REFERENCES discipline(ID) ON DELETE CASCADE ON UPDATE CASCADE` | Id of the discipline the result is assigned to                  |
| start_number       | `SMALLINT`   |          |                       | `UNSIGNED`                                                                      | Start number of the competitor                                  |
| name               | `text`       |          |                       |                                                                                 | Name of the competitor                                          |
| club               | `text`       |          |                       |                                                                                 | NAme of the club of the competitor                              |
| score_submitted    | `float`      |          |                       |                                                                                 | The score the competitor submitted                              |
| score_accomplished | `float`      |          |                       |                                                                                 | The score the competitor accomplished                           |
| time               | `SMALLINT`   |          | 0                     | `UNSIGNED`                                                                      | The current of the program (the competitor presents) in seconds |
| finished           | `TINYINT(1)` |    X     | 1                     |                                                                                 | Wether the competitor finished or not                           |

### 1.2.5. scoreboard
| column      | typ          | not null | default               | extra                                                                            | content                                                                                      |
| ----------- | ------------ | :------: | --------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| ID          | `INT`        |    X     |                       | `AUTO_INCREMENT PRIMARY KEY`                                                     | The id of the scoreboard                                                                     |
| external_id | `TINYINT(1)` |    X     |                       |                                                                                  | The id used by the client to access the scoreboard (is predictable by client)                |
| timestamp   | `TIMESTAMP`  |    X     | `current_timestamp()` | `ON UPDATE current_timestamp()`                                                  | Timestamp for calculating deltas                                                             |
| competition | `INT`        |    X     |                       | `FOREIGN KEY ... REFERENCES competition(ID) ON DELETE CASCADE ON UPDATE CASCADE` | Id of the competition the scoreboard is assigned to                                          |
| content     | `INT`        |    X     | 0                     |                                                                                  | integer describing the content of the scoreboard                                             |
| custom_text | `text`       |          |                       |                                                                                  | custom text used in case `content == -1`                                                     |
| timer_state | `TINYINT(1)` |    X     | 0                     |                                                                                  | The current state of the timer (such as started/stopped)                                     |
| timer_value | `BIGINT`     |    X     | 0                     | `UNSIGNED`                                                                       | the current value of the timer in milliseconds (interpreted as timestamp and/or plain value) |

## 1.3. Behavior
A small overview about certain behaviors:

- If you delete a user in all competitions assigned to the user id will be set to `null`.
- If you delete a result only the single result is gone.
- If you delete a discipline all results assigned to it get deleted.
- If you delete a competition all disciplines assigned to it get deleted (and also all results, see above).