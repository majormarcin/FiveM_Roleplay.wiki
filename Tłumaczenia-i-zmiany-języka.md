Tłumaczenia przechowywane są w plikach lua z kodem językowym w nazwie dla przykładu tłumaczenia języka polskiego znajdują się w pliku 

`pl.lua`

każdy plik tłumaczenia zaczyna się od deklaracji języka

`Locales ['pl'] = {`

potem zawiera stringi z tłumaczeniami gdzie wartość wyświetlana w grze to ta po prawej 

`['valid_purchase'] = 'potwierdzić ten zakup?',`

koniec z racji że na początku otworzyliśmy nawias wygląda następująco 

`}`


`Locales ['pl'] = {
	['valid_purchase'] = 'czy napewno chcesz to zakupić?',
	['yes'] = 'tak (<span style="color: green;">%s $</span>)',
	['no'] = 'nie',
	['helmet'] = 'hełm / Czapka',
	['glasses'] = 'okulary',
	['mask'] = 'maska',
	['ears'] = 'akcesoria uszu',
	['shop'] = 'sklep %s ',
	['set_unset'] = 'załóż / Zdejmij',
	['not_enough_money'] = 'nie masz wystarczająco pieniędzy',
	['press_access'] = 'wciśnij ~INPUT_CONTEXT~ aby otworzyć menu',
	['accessories_blip'] = 'akcesoria',
	['no_ears'] = 'nie posiadasz akcesorii uszu',
	['no_glasses'] = 'nie posiadasz okularów',
['no_helmet'] = 'nie posiadasz nakrycia głowy',
['no_mask'] = 'nie posiadasz maski',
['you_paid'] = 'płacisz ~g~%s $~s~',
}
`


### Uwaga! Ostatni string powinien również zawierać przecinek

## Znaki specjalne i wyrażenia 

### Kolorowanie


