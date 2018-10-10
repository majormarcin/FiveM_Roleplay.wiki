Jako iz mnie ladnie Suchar poprosil (wcale mnie nie prosil ale ja tak lubie) zrobie wam tutorial jak postawic serwer testowy na swojej maszynie (localhost) ze mozesz zawsze odpalic sobie serwer tylko ty mozesz na nim grac i no testowac :D

Wszystko jest pod Windows'a jak ktos ma linux'a lub mac'a to sorry :D

SETUP:

Rzeczy ktore potrzebujemy...
Xampp - do postawienia bazy danych w pare sekund
Heidi - do podlaczenia sie do bazy danych
Visual Studio Code - Opcjonalne, do edytowania kodu itp itd

A wiec...

https://www.apachefriends.org/index.html

pobieramy Xampp'a instalujemy jest to strasznie proste wiec watpie ze potrzeba pomocy (ale jak by ktos nie umial to piszcie...)

https://www.heidisql.com/download.php

Heidi to samo instalujemy... (potem wytlumacze jak sie podlaczyc)
XAMPP Installers and Downloads for Apache Friends
XAMPP is an easy to install Apache distribution containing MariaDB, PHP and Perl.
Download HeidiSQL
Download your free copy of HeidiSQL here. Or download the sources.
Dalej...

Instalujemy Visual C++ (powinniscie miec) ale jak nie macie to
https://support.microsoft.com/en-gb/help/2977003/the-latest-supported-visual-c-downloads

robimy nowy folder na dysku np "FiveMServer" (bez spacji zrobcie  zmiast spacji)

pobieramy najnowszy artefact i wypakowywujemy go do naszego "FiveM_Server"
https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/

nastepnie pobieramy cfx-server-data, robimy to samo co wyzej
https://github.com/citizenfx/cfx-server-data

tworzymy plik "server.cfg" (do ktorego jeszcze rocimy"

tworzymy klucz do serwera z naszym IP
https://keymaster.fivem.net/
https://www.myip.com/
tworzym plik tekstowy do ktorego wklejamy

`@echo off
cls

TIMEOUT /T 1
cd C:\FiveM_Server
TIMEOUT /T 1
run.cmd +exec server.cfg
pause >nul`
(zmiencie lokalizacje jezeli jest inna OBVIOUSLY)
teraz server.cfg
`# You probably don't want to change these!
# Only change them if you're using a server with multiple network interfaces.
endpoint_add_tcp "0.0.0.0:30120"
endpoint_add_udp "0.0.0.0:30120"

.
..
...
..
.

# Server player slot limit (must be between 1 and 32)
sv_maxclients 32

# License key for your server (https://keymaster.fivem.net)
sv_licenseKey changeme`

Wypelniamy informacje to powinniscie juz umiec... IP , skrypty ID admina... klucz licencji itp itd
skrocilem to bo sie nie miesci w post jak macie problemy z konfiguracja to piszcie to pomoge
Dobra lecimy dalej
Wszystko mamy gotowe, Otwieramy XAMPP i wlaczamy

Apache
MySQL



