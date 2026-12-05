# Zmiany

## 1.0.6
- Bez danych osobowych w kodzie: nazwa miejsca „dom” w trasach przejazdów z HA ustawiana w konfiguracji dodatku (`home_label`), przykłady w podpowiedziach i komentarzach zastąpione zmyślonymi.
- Obraz dodatku jest prywatny (budowany z prywatnego repozytorium) – do aktualizacji Home Assistant potrzebuje dostępu do rejestru ghcr.io.

## 1.0.5
- Wpisy podane w km nie zapisują już stanu licznika na sztywno: licznik przelicza się w tabeli od poprzedniego wpisu. Wpis dodany „na przyszłość” sam dopasuje się do późniejszego odczytu licznika (np. przejazdu z Home Assistanta).
- Wpisy ze stanem licznika (także zatwierdzone przejazdy z Home Assistanta) to stałe odczyty: aplikacja pilnuje stanu początkowego i końcowego, a korekty w km ich nie przesuwają.
- „Przelicz z km”: stare wpisy w km kolidujące z nowszym odczytem można jednym kliknięciem zamienić na wpisy w km.
- Blokada wpisu (kłódka): zamraża stan licznika i km wpisu – żadna zmiana innych wpisów ich nie przesunie; edycja i usunięcie dopiero po odblokowaniu. Pilnuje tego też serwer.

## 1.0.4
- Czcionki wbudowane w aplikację (Plus Jakarta Sans z polskimi znakami) zamiast ładowania z Google Fonts; liczby w tej samej czcionce, z równą szerokością cyfr.

## 1.0.3
- Automatyczne wykrywanie przejazdów z Home Assistanta (dom → pierwszy postój → dom). Nad arkuszem ewidencji pojawiają się przejazdy „do zatwierdzenia” z datą, trasą i km; wpisujesz tylko cel wyjazdu i zatwierdzasz lub odrzucasz.
- „Nieprzypisane km” liczone jako licznik z HA minus km objęte wpisami – odrzucenie przejazdu tego nie zmienia.

## 1.0.2
- Menu boczne: usunięto blok z nazwą użytkownika i przyciskiem wylogowania (użytkownika pokazuje już Home Assistant).

## 1.0.1
- Widok ewidencji: kafelek „Nieprzypisane km” (licznik z Home Assistant minus koniec ostatniego wpisu), na czerwono z napisem „wymaga natychmiastowej ewidencji”.

## 1.0.0
- Pierwsza wersja dodatku: ingress, użytkownik z Home Assistanta, dane aut przez Supervisora.
