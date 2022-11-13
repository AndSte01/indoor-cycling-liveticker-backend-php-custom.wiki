## competitions
### uniqueness
the pair: `[date, name, location]` must be unique

## disciplines
Please use fallback name only when relay necessary, might be removed in the future.
### uniqueness
the pair: `[competition, type, fallback_name, round]` must be unique

## results
### uniqueness
the pair: `[]` must be unique

## scoreboards
whenever a competition is set live (meaning false -> true, NOT true -> true) scoreboards are provided by the api, the amount of scoreboards is determined by the amount of areas the competition (they are belonging to) has.
please by changing the amount of areas you also change the amount of scoreboards available to your competition


**to consider**: use a internal id in the scoreboard that is predictable by the client so there is no need to always request the current id's of the scoreboards


In case you change the amount of areas, no additional scoreboards are created or removed, to get additional scoreboards please set competition to not live (true -> false) and then again live (false -> true). Please note by doing so the old scoreboard id's become invalid and you must use the new ones. If you decrease the amount of areas during the competition there is no need to get rid of the excess scoreboards, just set the content field of those scoreboards to `0` and they wont be used by the frontend.

Please note, in the feature there might be cleanup scripts that automatically set you competition to not live, that means you loose access to your scoreboards, so if you're getting an `NOT_EXISTING` error
try to get the scoreboard id's currently assigned to you competition, if none are returned check wether your competition is live (if not set it live).



### content field

| value | meaning                                                                                                                                                                                                                                                            |
| :---: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `-3`  | Training                                                                                                                                                                                                                                                           |
| `-2`  | Break                                                                                                                                                                                                                                                              |
| `-1`  | Tells the frontend to use `custom_text` field in the scoreboard                                                                                                                                                                                                    |
|  `0`  | This mens the scoreboard is disabled and should be ignored by the frontend (use that instead of requesting new (and less) scoreboards)                                                                                                                             |
| `>0`  | the content filed is interpreted as an id for an result (please make sure the result you're selecting does belong to your competition). If you select an result you don't need to provide additional information, all the fields are taken form the results table. |

### timers
timers can be accessed under `competition/scoreboard/timer` you need to provide the scoreboard id (of the board the timer is located on) and the competition id. Also you always need to provide a `method` param telling the server what you want to do. Please don't forget those parameters.

#### starting a timer
make a get request in the following form: `.../timer?method=start&at=$x&...`, where `$x` is a variable that you can you to tell the server an exact timestamp (in **milliseconds** since unix epoch) at which the timer has been started (might be useful if you wan't to provide perfectly exact values). If you don't provide any timestamp, the server will use the timestamp of the moment the request has been received (meaning `$x` is optional).

You can't start a timer that already has been started (the server will ignore your request). Please reset it first.

#### stopping a timer
make a get request in the following form `.../timer?method=stop&at=$x&count=$y&...`, where `$x` and `$y` are variables. With `$x` you can provide a timestamp (in **milliseconds** since unix epoch) to the server, ath which exactly the timer has been stopped. You can also stop the timer at an specific value (lets say 1 sec (!= 1000 msec.)) this value can be provided with `$y` in milliseconds. If you provide `$x`, `$y` will be ignored. You can't stop a timer twice, but you can stop a timer with a different `$y`.

#### resetting a timer
make a get request in the following form `.../timer?method=reset&...`. You need to reset a timer before you can start it again.