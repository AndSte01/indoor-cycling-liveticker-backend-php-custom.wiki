# 1. Errors
This file contains a list of errors, and where there are common to occur (not all places are listed)

| value                     | meaning                                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `SUCCESS`                 | no error occurred, action succeeded                                                                               |
| `MISSING_INFORMATION`     | some information that is required is missing (e. g. a required variable or parameter)                             |
| `PARAM_OUT_OF_RANGE`      | one of the parameters is out of range (e. g. int to big, keyword not in keyword list)                             |
| `NaN`                     | something that should be a number isn't                                                                           |
| `NOT_EXISTING`            | what you were looking for doesn't exist                                                                           |
| `INVALID_JSON`            | the json input couldn't be decoded                                                                                |
| `ACCESS_DENIED`           | access for the desired resource was denied                                                                        |
| `AUTHENTICATION_REQUIRED` | Authentication information is required but wasn't send                                                            |
| `ALREADY_EXISTS`          | the resource you're trying to add already exists                                                                  |
| `INVALID_REQUEST`         | the request made is invalid (in a very generic way)                                                               |
| `INVALID_DATA`            | the request contained invalid data                                                                                |
| `INVALID_CHARACTERS`      | your request response contained invalid characters                                                                |
| `INTERNAL_ERROR`          | the server encountered an internal error                                                                          |
| `INVALID_PARENT`          | the elements parent isn't the parent you specified, or the parent you wanted to attach the child to doesn't exist |
| `INVALID_INPUT`           | the input was invalid (for reason see documentation of the corresponding api)                                     |


## 1.1. Form of return
errors will be returned as a JSON array. e. g.:

```
["PARAM_OUT_OF_RANGE", "NaN"]
```

## 1.2. HTTP response status codes
Errors will go hand in hand with a `400` (Bad Request) http responds status code. The only exception to this rule are internal server errors (code `500`) and authentication errors (code `401`).