```
POST:  /api/v1/login

Headers:
{
    Content-Type : application/json
}

Body: 
{
  "email": "shuvo0904@gmail.com",
  "password": "xxxxxx"
}

Validation Fail Response:
{
    "key": "VALIDATION_ERROR",
    "message": null,
    "errors": {
        "email": [
            "The email field is required."
        ],
        "password": [
            "The password field is required."
        ]
    },
    "timestamp": "2021-02-05T16:56:14.048107Z"
}

Error Response:
{
    "key": "BAD_REQUEST",
    "message": "Unauthorised",
    "errors": null,
    "timestamp": "2021-02-05T16:56:42.675089Z"
}

Success Response: 
{
    "message": "Successfully Login",
    "type": "Bearer ",
    "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJhdWQiOiIxIiwianRpIjoiNjIyZjFjNGUzZTMyYjRiODExMWU0NGY2ZjU4Y2JlMDFkMDQwN2Y3NDczMmY3YWQ5YjQxYzFiNDFlNDJlY2QyY2M0NTNmZjhiY2U5ZTgyYWQiLCJpYXQiOjE2MTI1NDQyMjMsIm5iZiI6MTYxMjU0NDIyMywiZXhwIjoxNjQ0MDgwMjIzLCJzdWIiOiIyIiwic2NvcGVzIjpbXX0.KulyscFrLBwuEo7YKB1FzURz65vlCE4t531u6R3XyMq6npyh7eNMPN1X2jFT2kGbhAFtQsravGg-I9NyiZgcVN5M79nwOiECw6BxtofrPeXlDwXVg2ywTE5dDEiprPhn2qj91MuoHufOG96DvOjlHUgHJ6ziyTww576-7W7yfNTNAFGh-oYBQSWZiWtxNrSZRPa5QLEndGG7bozLv_KAPFBg3-lpsudB54gs3W2epE7NMGRMPapAfv5s4ZhklFXnnN_oUC8kcO-GXvVrCukRI_7pCaYyRYMFNGd5y_24MvQFzt1ZaSxfnsGGwDXyXTWPuOJCy-ryQgGr8NToI1WKQR4771yjvTpSTLsYbA13iVCXeI7duXWCQbnXUpG2DmSKkJZfZCxDUbW1ecDomTpsdSqdtwT0bBkWVbS-zUVK7KtszzOj1YrUSYorN5jBIG_U76jVo8_48PsS3hGTpn42TLewx9TweGrHxxwE7-Xrh3CE_fTQdLZqtsZdfFwttlRxwaEBbDJuA60bKmzue1c4yURPc4baufiLJ-kAfsBUH6Y8XjKxh2jXKCtZu6s9ZonouYFncevjEQgVPBLvXNa6NhTikX6VcE3nS6THPGGIGqSjGRLijoREbH5GEeO2gyLBatIAMPe0-vIDjHGcBVO772XIT_pcs2WFa06wkKrATO4",
    "timestamp": "2021-02-05T16:57:03.556262Z"
}

Exception Response:
{
    "key": "BAD_REQUEST",
    "message": "System Error. Please try again later",
    "errors": null,
    "timestamp": "2021-02-05T16:57:25.312796Z"
}

```