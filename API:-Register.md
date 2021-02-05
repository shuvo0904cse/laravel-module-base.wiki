```
POST:  /api/v1/register

Headers:
{
    Content-Type : application/json
}

Body: 
{
  "name": "Shuvo",
  "email": "shuvo0904@gmail.com",
  "password": "xxxxxx",
  "confirm_password": "xxxxxx"
}

Validation Fail Response:
{
    "key": "VALIDATION_ERROR",
    "message": null,
    "errors": {
        "name": [
            "The name field is required."
        ],
        "email": [
            "The email field is required."
        ],
        "password": [
            "The password field is required."
        ],
        "confirm_password": [
            "The confirm password field is required."
        ]
    },
    "timestamp": "2021-02-05T17:00:59.061677Z"
}

Success Response: 
{
    "message": "Successfully Saved",
    "results": {
        "name": "Shuvo",
        "email": "shuvo0904@gmail.com",
        "updated_at": "2021-02-05T17:01:36.000000Z",
        "created_at": "2021-02-05T17:01:36.000000Z",
        "id": 5
    },
    "timestamp": "2021-02-05T17:01:36.537902Z"
}

Exception Response:
{
    "key": "BAD_REQUEST",
    "message": "System Error. Please try again later",
    "errors": null,
    "timestamp": "2021-02-05T16:57:25.312796Z"
}

```