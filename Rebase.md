### Jak dokonać reabse<br/>
Gdy ktoś z zespołu poprosi o rebase oznacza to prośbę o zmianę brancha startowego. Gdy tworzymy nowego brancha musimy wybrać dla niego bazę, a taka baza w trakcie pisania naszego kodu może być zaktualizowana i już nie aktualna. Trzeba w takim przypadku zmienić bazę, by zgadzała się z bieżącą wersją. Aby dokonać rebase wystarczy wprowadzić następujące komendy<br/>
1. Zapisać zmiany poprzez `$ git add` i `$ git commit`,
2. Zmienić branch na <develop> `$ git checkout <develop>`
3. Pobrać najnowszego developa `$ git pull`,
4. Wrócić z powrotem na naszego brancha,
5. Wpisać komendę $ git rebase <develop>

### Możliwe konflikty<br/>
Jeśli wszystko pójdzie dobrze rebase wykona się bez zająknięcia. Jeśli jednak wyskoczą komunikaty `conflict` to trzeba je rozwiązać. Najlepszym programem do rozwiązywania takich konfliktów jest visual studio, który zaznacza i pokazuje operacje konfliktów.<br/><br/>

#### Kiedy powstaje konflikt?<br/>
Konflikt powstaje gdy użyjemy bazy A z linią kodu B, ktoś zmieni linię B, ta zmiana zostanie wprowadzona do developa. Następnie my dokonamy zmiany tej samej linii B na starej wersji developa. Teraz podczas rebase program się nas zapyta, która linia B jest tą właściwą. Czy ta z nowego developa, nasza, a może jakaś kombinacja obu.<br/>

Po naprawieniu wszystkich konfliktów z danego etapu(a może ich być wiele) wpisujemy komendę.

`$ git reabse --continue`