Tutaj dokumentujemy przygotowane endpointy API.

### `GET /test`

* RESPONSE
    ```json
    "Dziaa"
    ```
    `STATUS_CODE: 200`

### `POST /login`
* **REQUEST**
    ```json
    {
        "email" : "mail@mail.com",
        "password" : "12345"
    }
    ```

* **RESPONSE** on success
    ```json
    {
        "email": "mail@mail.com",
        "name": "Jan",
        "surname": "Kowalski",
        "picture": "http://localhost:8080/public/img/profiles/default_picture.png"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - User not found or wrong password.
    ```json
    "Wrong email or password"
    ````
    `STATUS_CODE: 404`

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

* **RESPONSE** on failure - empty JSON, no JSON body sent or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - server-side email failure.
    ```json
    "Email could not be send."
    ````
    `STATUS_CODE: 500`

### `POST /recoverAccount`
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

* **RESPONSE** on failure - empty JSON, no JSON body sent or bad request type.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`