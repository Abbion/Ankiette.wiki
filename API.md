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


* **Przykładowe dodanie usera.**

![275793147_354090973341824_2404746974410104060_n](https://user-images.githubusercontent.com/79663818/163289354-66809520-aa55-4cd8-9424-38629717bbf1.png)

### `GET /getUserDetails`
This endpoint is used to get all user details using it's email.
* **REQUEST**
    ```json
    {
        "email" : "mail@mail.com"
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

* **RESPONSE** on failure - User not found.
    ```json
    "User not found"
    ````
    `STATUS_CODE: 404`

### `POST /setUserDetails`
Zmienia dane użytkownika tj. imię i nazwisko, ale może również zmienić hasło.
Kiedy użytkownik chce zmienić swoje dane, przechodzi do widoku `Account`. Pola formularza tj. imię i nazwisko są domyślnie uzupełnione aktualnymi danymi. Jeśli użytkownik chce je zmienić, podaje nowe dane i klika przycisk `Confirm changes`. Aby zmiany zostały zapisane, użytkownik musi podać hasło. Użytkownik może również ustawić nowe hasło. Wówczas uzupełnia również inputy dotyczące nowego hasła. Walidacja, czy `New password` i `Confirm new password` są zgodne odbywa się po stronie frontendu.

* **REQUEST** - minimalny request. Zmienia tylko imię i nazwisko użytkownika. 
    ```json
    {
        "email": "mail@mail.com",
        "password": "tajnehaslo",
        "name": "Jan",
        "surname": "Kowalski"
    }
    ```

* **REQUEST** - zmienia również hasło użytkownika. 
    ```json
    {
        "email": "mail@mail.com",
        "password": "tajnehaslo",
        "name": "Jan",
        "surname": "Kowalski",
        "new_password" : "noweTajneHaslo"
    }
    ```
* **RESPONSE** on success - User's details or password changed. Returns new user's data.
    ```json
    {
        "email": "mail@mail.com",
        "name": "Jan",
        "surname": "Kowalski",
        "picture": "http://localhost:8080/public/img/profiles/default_picture.png"
    }
    ```
    `STATUS_CODE: 200`

* **RESPONSE** on failure - Bad request. Empty or wrong request JSON fields.
    ```json
    "Bad request"
    ````
    `STATUS_CODE: 404`

* **RESPONSE** on failure - Wrong email or password. E.g. when user provides wrong password.
    ```json
    "Wrong email or password"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - Wrong name or surname. Name or surname contains inappropriate characters.
    ```json
    "Wrong name or surname"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - New password is too short. At least 8 chars.
    ```json
    "Password too short"
    ````
    `STATUS_CODE: 400`

* **RESPONSE** on failure - user not found.
    ```json
    "User not found"
    ````
    `STATUS_CODE: 400`


