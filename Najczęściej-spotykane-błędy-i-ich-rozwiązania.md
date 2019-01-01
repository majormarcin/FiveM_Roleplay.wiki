1. Niewczytujące się eq gracza i danych o jego postaci (np. kasy, przedmiotów, PRACY)
Błąd najczęściej wywołany przez admina idiotę który przydzielił komuś błędną pracę lub błędny stopień w danej pracy np unemployed 1 

Rozwiązanie: 

Ustawić danemu graczowi pracę poprzez wykonanie zapytania w bazie danych w tabeli users (gracz nie może znajdować się podczas tej czynności na serwerze)
przykładowe zapytanie gdzie `110000104e2f7ea` to oczywiście hex gracza który ma problem z kontem

`UPDATE `users` SET `job`="unemployed", `job_grade`=0 WHERE `identifier`="steam:110000104e2f7ea"`

2. Brakujące tłumaczenia

![](https://cdn.discordapp.com/attachments/473812054013116416/529801261885816864/unknown.png)

Rozwiązanie:
*  poprawne ustawienie tłumaczenia w pliku config danego skryptu
*  powrót do tłumaczenia EN 
*  utworzenie pliku tłumaczenia PL
