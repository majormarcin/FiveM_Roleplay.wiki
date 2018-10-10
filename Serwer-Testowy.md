Jak postawic Serwer na LocalHost (maszynie lokalnej) - Informacje moga byc przerzucone na robienie serwera na maszynie oddzielnej.

Wszystko jest pod Windows'a jak ktos ma linux'a lub mac'a to sorry :D

SETUP:

Rzeczy ktore potrzebujemy...
Xampp - do postawienia bazy danych w pare sekund
Heidi - do podlaczenia sie do bazy danych
Visual Studio Code - Opcjonalne, do edytowania kodu itp itd
Visual Studio C++ - Bo inaczej nam serwer sie nie wlaczy
Z 15min wolnego czasu i troche logiki :)

A wiec...

pobieramy [XAMPP](https://www.apachefriends.org/index.html)'a instalujemy jest to strasznie proste wiec watpie ze potrzeba pomocy.



[HEIDI](https://www.heidisql.com/download.php) to jak wyzej, instalujemy... (potem wytlumacze jak sie podlaczyc)

Dalej...

Instalujemy [Visual C++](https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads) (powinniscie miec) ale jak nie macie to pobierzcie i zainstalujcie


robimy nowy folder na dysku np "FiveMServer" (bez spacji zrobcie  zmiast spacji)

pobieramy najnowszy [FiveM Artifact](https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/) i wypakowywujemy go do naszego "FiveM_Server"

nastepnie pobieramy [cfx-server-data](https://github.com/citizenfx/cfx-server-data), robimy to samo co wyzej

tworzymy plik "server.cfg" (do ktorego jeszcze wrocimy)

tworzymy [Klucz](https://keymaster.fivem.net/) do serwera z [naszym IP](https://www.myip.com/)


tworzym plik tekstowy do ktorego wklejamy

`@echo off`
`cls`

`TIMEOUT /T 1`
`cd C:\FiveM_Server`
`TIMEOUT /T 1`
`run.cmd +exec server.cfg`
`pause >nul`

(zmiencie lokalizacje jezeli jest inna OBVIOUSLY)
i zapisujemy jako "start_server.bat"


teraz server.cfg

`# You probably don't want to change these!`
`# Only change them if you're using a server with multiple network interfaces.`
`endpoint_add_tcp "0.0.0.0:30120"`
`endpoint_add_udp "0.0.0.0:30120"`

`.`
`..`
`...`
`..`
`.`

`# Server player slot limit (must be between 1 and 32)`
`sv_maxclients 32`

`# License key for your server (https://keymaster.fivem.net)`
`sv_licenseKey changeme`

Wypelniamy informacje to powinniscie juz umiec... IP , skrypty ID admina... klucz licencji itp itd
skrocilem to bo sie nie miesci w post jak macie problemy z konfiguracja to piszcie to pomoge
Dobra lecimy dalej
Wszystko mamy gotowe, Otwieramy XAMPP i wlaczamy

Apache
MySQL

Nastepnie otwieramy Heidi i tworzymy nowe connection

> Hostname: 127.0.0.1
> User: root
> Password: PUSTE
> Port: 3306

i dodajemy nowe polaczenie

Laczymy sie z baza danych i importujemy wszystkie SQL pliki ktore sa potrzebne do ESX nie bede wam tego tlumaczyl bo to powinniscie umiec... a tez nie chce mi sie tlumaczyc...

Teraz wracajac do Server.cfg

`endpoint_add_tcp "25.5.15.218:30120"`
`endpoint_add_udp "25.5.15.218:30120"`


`set es_enableCustomData 1`
`set mysql_connection_string "server=127.0.0.1;database=server_3;userid=root"`

to jest wazne...

w IP UCP ustawiacie 127.0.0.1 (lub tak jak ja chcecie miec serwer na hamachi to IP hamachi)

a mysql string tak jak ja nazwa bazy danych to nazwa waszych

TERAZ ostatni najwazniejszy krok... jezeli wszystko jest zrobione prawidlowo... wciskamy 2 razy na Start_server.bat i otwiera nam sie Terminal (CMD) ktory wyczyta pliki wszystkie zaladuje skrypty i na koniec Powinno wyskoczyc "Sending Heartbeat" i nie powinno byc zadnego erroru


> FAQ:

> - error MYSQL SELECT itp itd
> = Zle skonfigurowana baza danych

> - Error function essentialmode itp itd
> = Error zwiazany z skryptami

POWODZENIA :smile: mozecie podlaczyc sie do serwera przez IP 127.0.0.1