### `POST /register`
* **REQUEST**
    ```json
    {
        "name" : "jakub"
        "surname" : "usyk"
        "email" : "mail@mail.com"
        "password" : "123456789"
    }
    ```
* **RESPONSE** on success - user is added to the database.
    ```json
    {
        "User added"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - if incorrect number of fields or fields values are empty (or have only white characters).
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - name or surname consits of non-alphabetic characters.
    ```json
    "Bad name or surname"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - if email format is incorrect.
    ```json
    "Wrong email"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - when email is already present in the database.
    ```json
    "Email in use"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - password has less than 8 characters (after removing white characters).
    ```json
    "Password too short"
    ````
    `STATUS_CODE: 400`