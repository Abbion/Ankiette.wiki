### Jak dokonać reabse<br/>
Gdy ktoś z zespołu poprosi o rebase oznacza to prośbę o zmianę brancha startowego. Gdy tworzymy nowego brancha musimy wybrać dla niego bazę, a taka baza w trakcie pisania naszego kodu może być zaktualizowana i już nie aktualna. Trzeba w takim przypadku zmienić bazę, by zgadzała się z bieżącą wersją. Aby dokonać rebase wystarczy wprowadzić następujące komendy<br/>
1. Zapisać zmiany poprzez `$ git add` i `$ git commit`,
2. Zmienić branch na <develop> `$ git checkout <develop>`
3. Pobrać najnowszego developa `$ git pull`,
4. Wrócić z powrotem na naszego brancha,
5. Wpisać komendę $ git rebase <develop>
