
# Założenia konkursowe

Założenia projektu znajdują się [tutaj][zalozenia].

## Generalne założenia.

- [obiekty do zestrzelenia odbijają się od brzegów planszy i przeszkód](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.BallBody.html)
- [piłki po zestrzeleniu dzielą się na mniejsze](https://nikodemmarek.github.io/pang-motorola/classes/game_game.default.html#update)
- [gracz traci życia po zetknięciu z piłką, w zależności od wielkości piłki](https://nikodemmarek.github.io/pang-motorola/classes/game_game.default.html#update)

## Wersja podstawowa

- [gracz może grać na 1 z 15 przygotowanych plansz](https://github.com/NikodemMarek/pang-motorola/tree/main/static/levels/reg)
- gracz może wybrać losowy poziom z 1 z 3 poziomów trudności, lub konkretny poziom
- zestrzeliwanie piłek jest punktowane

## Wersja rozszerzona

- gracz dokonuje wyboru modułu, w głównym menu, po wejściu do gry
- gracz wybiera poziom, od którego rozpoczyna rozgrywkę
- [gracz przechodzi do kolejnych poziomów po wygraniu obecnego poziomu](https://nikodemmarek.github.io/pang-motorola/classes/views_GameComponent.GameComponent.html#nextLevel)
- [gracz może grać na 1 z 15 przygotowanych plansz](https://github.com/NikodemMarek/pang-motorola/tree/main/static/levels/reg)
- zestrzeliwanie piłek jest punktowane
- zbieranie [punktów leżących na planszy](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.PointBody.html) dodaje się do wyniku
- gracz dostaje dodatkowe punkty za poziom
- punkty z poziomów sumują się
- [zebrany wynik może zostać zapisany przez gracza do tabeli wyników](https://nikodemmarek.github.io/pang-motorola/modules/scoreboard.html)
- [punkty są widoczne w czasie rozgrywki](https://nikodemmarek.github.io/pang-motorola/interfaces/views_Stats.StatsProps.html#score)
- gracz ma do dyspozycji [4 rodzaje broni](https://nikodemmarek.github.io/pang-motorola/modules/game_physics_bullets.html), dostępne w postaci [bonusów](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_power_ups.default.html)
- [na planszy są drabiny](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.LadderBody.html)
- [pocisk może zniszczyć przeszkody na planszy](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.PlatformBody.html#isBreakable)
- gracz może [zapisać](https://nikodemmarek.github.io/pang-motorola/modules/levels_provider.html#saveGame) oraz [wczytać](https://nikodemmarek.github.io/pang-motorola/modules/levels_provider.html#readGame) rozgrywkę
- [gracz może zakończyć rozgrywkę w dowolnym momencie](https://nikodemmarek.github.io/pang-motorola/classes/views_GameComponent.GameComponent.html#finish) i [zapisać wynik](https://nikodemmarek.github.io/pang-motorola/classes/views_GameComponent.GameComponent.html#saveScore)
- [gracz może sprawdzić 10 najlepszych wyników w rankingu, który wyświetla się jeśli jest przynajmniej 1 zapisany wynik](https://nikodemmarek.github.io/pang-motorola/classes/views_Scoreboard.Scoreboard.html)

## Operacje dodatkowe

- gracz dokonuje wyboru modułu, w głównym menu, po wejściu do gry
- [gracz może wybrać 1 z 5 specjalnych, przygotowanych plansz](https://github.com/NikodemMarek/pang-motorola/tree/main/static/levels/bonus)
- zestrzeliwanie piłek jest punktowane
- zbieranie [punktów leżących na planszy](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.PointBody.html) dodaje się do wyniku
- gracz dostaje dodatkowe punkty za poziom
- [punkty są widoczne w czasie rozgrywki](https://nikodemmarek.github.io/pang-motorola/interfaces/views_Stats.StatsProps.html#score)
- [gracz może zebrać bonusy dodające życie, chroniące, niszczące punkty, spowalniające czas i zatrzymujące czas](https://nikodemmarek.github.io/pang-motorola/enums/const.PowerUp.html)
- [postać ślizga się po śliskich platformach \(lodzie\)](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.PlatformBody.html#isIcy)
- [bohater może teleportować się, wchodząc w portal](https://nikodemmarek.github.io/pang-motorola/classes/game_physics_objects.PortalBody.html)
- [gracz może zakończyć rozgrywkę w dowolnym momencie](https://nikodemmarek.github.io/pang-motorola/classes/views_GameComponent.GameComponent.html#finish)
- gracz może [zapisać](https://nikodemmarek.github.io/pang-motorola/modules/levels_provider.html#saveGame) oraz [wczytać](https://nikodemmarek.github.io/pang-motorola/modules/levels_provider.html#readGame) rozgrywkę
- [gracz może usuwać zapisane stany gry](https://nikodemmarek.github.io/pang-motorola/modules/levels_provider.html#removeGame)

[zalozenia]: <https://science-cup.pl/wp-content/uploads/2021/11/MSC_2021_Pang.pdf>