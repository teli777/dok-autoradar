# AutoRadar 10.1

Jedna strona do szukania małych furgonów. Otwórz plik `AutoRadar_10_1.html` w przeglądarce. Nie trzeba niczego instalować.

Szuka tylko furgonów: Fiorino, Nemo, Bipper oraz krótkich L1 Partner, Berlingo, Combo, Doblò, ProAce City, Kangoo i Citan. Pomija osobowe Qubo i długie XL, Maxi, L2. Widełki ceny to 28–33 tys. zł, obszar to cała Polska.

![Ekran startowy AutoRadar](images/autoradar.png)

## Jak z tego korzystać

1. W zakładce **Portale** wybierz model i otwórz jeden portal: OTOMOTO, OLX, Allegro, Autoplac, Gratka, Sprzedajemy albo Allegro Lokalnie. Każdy przycisk otwiera tylko ten portal.
2. Gdy trafisz na konkretne ogłoszenie, skopiuj jego adres i dodaj auto do **Bazy aut**.
3. **Poleasingowe** to 11 źródeł aukcji. Do bazy wklejaj link konkretnej licytacji, nie strony głównej.
4. **Salony i komisy** to lista z arkusza. Jeśli salon ma konkretne auto, dodaj adres ogłoszenia do bazy.
5. W **Bazie aut** filtrujesz: wszystkie, nowe z ostatnich 24 h, spełniające kryteria, do sprawdzenia, polubione, dodane przez ciebie.
6. Serduszko oznacza auto do wysłania. Przycisk WhatsApp otwiera gotową wiadomość. Wysyłkę i tak potwierdzasz w WhatsAppie. Dłuższa lista dzieli się na kilka wiadomości.
7. Kilka aut można zaznaczyć i złożyć z nich trasę w Mapach Google.

## Co zostaje zapisane

Polubione, notatki i własne auta siedzą w pamięci tej przeglądarki. Inny telefon ich nie widzi. Przed wyczyszczeniem danych pobierz kopię JSON i trzymaj ją obok pliku. Notatki przy serduszku nie wchodzą do wiadomości WhatsApp.

## Czego strona nie robi sama

Lista konkretnych ogłoszeń to migawka ze skanu 12 listopada 2026, godz. 16:00. Plik nie pobiera nowych ofert, bo przeglądarka nie pozwala lokalnej stronie czytać innych portali. Po czasie karty ze skanu oznaczają się jako starsze niż 24 h. Linki „od najnowszych” działają dalej i otwierają aktualne wyniki portalu.

Allegro często blokuje automatyczne sprawdzenie. Część portali nie przyjmuje sortowania ani regionu w adresie. Przy fakturze VAT trzeba dopytać, czy cena jest brutto. „Bezwypadkowy” to deklaracja sprzedawcy.

## Pliki

- `AutoRadar_10_1.html` — cała aplikacja.
- `salony_male_dostawcze_uzywane.xlsx` — arkusz salonów, z którego pochodzi zakładka komisów.
- `LINKI_oferty_14_dni.md` — oferty sprawdzone 12 listopada 2026, które wtedy mieściły się w kryteriach.
- `AUDYT_AutoRadar_10_1.md` — co zostało poprawione względem poprzedniej wersji.
