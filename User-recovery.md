### `GET /sendCode`
* **REQUEST**
    ```json
    {
        "email" : "ankiette22@gmail.com"
    }
    ```

* **RESPONSE** on success - email sent to user.
    ```json
    "Email sent."
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - no user with such email.
    ```json
    "Wrong email."
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - empty or no JSON body sent.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - server-side email failure.
    ```json
    "Email could not be send."
    ````
    `STATUS_CODE: 500`

### `PUT /recoverAccount`
* **REQUEST**
    ```json
    {
        "recoveryCode" : "54568501"
    }
    ```

* **RESPONSE** on success - temporary password that can be used to login.
    ```json
    {
        "tmpPassword": "DnOApt"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - wrong or old recovery code.
    ```json
    "Wrong recovery code."
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - empty or no JSON body sent.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`