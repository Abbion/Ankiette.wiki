### Prerequirements
* Docker installed
* docker-compose installed

## Rozpoczęcie pracy

Po sklonowaniu repozytorium wykonujemy następujące polecenia w katalogu głównym projektu
    
    $ docker-compose build
    $ docker-compose up

Aplikacja Reactowa jest dostępna pod `localhost:3000`, natomiast PHP API pod `localhost:8080`.

### Uwaga
Zalecane jest korzystanie z Ubuntu 20.04. Jeśli korzystasz z WSL trzeba sklonować projekt do folderu w systemie plików linuxa. Aby to zrobić najlepiej uruchomić konsolę WSL i przejść do katalogu domowego `cd /home/<USERNAME>` i sklonować repozytorium do katalogu domowego. Ma to duże znaczenie, ponieważ aplikacja Reacta nie odświeża się na bieżąco jeśli jej kod znajduje się w Windowsowym systemie plików.

W WSL polecenia `docker-compose` należy wykonywać z uprawnieniami roota: `sudo docker-compose build/up`. W przeciwnym wypadku mogą wystąpić problemy z budowaniem kontenerów.

Aby edytować kod źródłowy np. za pomocą VSC z poziomu systemu plików WSL należy wykonać polecenie `$ code .` w katalogu głównym projektu. Wówczas uruchomi się Visual Studio Code z poziomu WSL.

Ważne, żeby np. w VSC pojawiło się coś takiego:

![Przechwytywanie](https://user-images.githubusercontent.com/77672649/160242749-5258d9d3-f7d9-4a38-81ee-d7212a7a03ce.JPG)

W tym przypadku wszystkie polecenia wykonujemy z poziomu systemu plików WSL.

Nie znalazłem alternatywnego rozwiązania na hot-reload projektów reactowych w WSLu, ale metoda opisana powyżej działa. Na zwykłym Ubuntu 20.04 nie ma problemów, więc zalecane jest korzystanie z VM.

## Instalowanie nowych bibliotek.

Dla przykładu zostanie omówione instalowanie biblioteki `react-bootstrap`.

Aby zainstalować nową bibliotekę należy:
1. Wejść do kontenera reactowego w trybie interaktywnym
```bash
    $ docker exec -it ankiette-app-1 /bin/sh
```

2. Doinstalować nową bibliotekę
```bash
    # $ npm install <nazwa_biblioteki>
    # w tym przypadki
    $ npm install react-bootstrap
```
To polecenie doda nowe zależności i edytuje pliki `package-lock.json` oraz `package.json`.

3. Zatrzymać działającego docker-composa
4. Przebudować projekt
```bash
    $ docker-compose build
```
Nowe zależności z plików `package-lock.json` oraz `package.json` kolejnym razem będą doinstalowywane podczas budowania projektu.

5. Uruchomić projekt
```bash
    $ docker-compose up
````

W razie jakichkolwiek problemów śmiało pytać.
