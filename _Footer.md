### Nazewnictwo dla branch'ów<br/>
private/[imie]/[nazwa taska]<br/>
np. private/amadeusz/dodanieCzcionek

### Tworzenie branch'y w konsoli<br/>
`$ git branch <nazwa branch'a>`<br/>

### Tworzenie nowych branch'y bazujących na innych<br/>
`$ git branch <nazwa branch'a> <baza branch'a>`<br/>

### Zmiana branch'a<br/>
Przed zmianą branch'a należy zodać zmiany i zrobić commit.<br/>
Jeśli nie chcemy wprowadzać zmian dodajemy flagę `--force` po `checkout`<br/>
`$ git checkout <nazwa branch'a>`