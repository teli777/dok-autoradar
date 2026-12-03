# Audyt AutoRadar 10.1

Data audytu: 10 listopada 2026 r.
Plik poprawiony: `AutoRadar_10_1.html` (poprzednia wersja `AutoRadar_10_POPRAWIONY.html` pozostaje bez zmian).

## Wynik

Wersja 10 działała, ale miała jeden poważny błąd: przy pierwszym zapisie kasowała część danych użytkownika. Poprzedni audyt tego nie wychwycił, a jego zdanie „wersja poprawiona zachowuje dotychczasowe dane” nie było prawdziwe. Ten błąd jest już naprawiony, podobnie jak kilka mniejszych.

## Błędy znalezione i poprawione

### Krytyczne

1. **Utrata danych przy uruchomieniu.** Funkcja `sanitizeState` usuwała z pamięci:
   - auta modeli spoza obecnej listy (np. osobowe Qubo z dawnych wersji), choć strona obiecuje, że „są ukryte, nie kasowane”;
   - zapisane wyszukiwania. Przez to sekcja „Zapisane wyszukiwania” nigdy się nie pokazywała.
   Usunięcie stawało się trwałe po pierwszej zmianie filtra lub polubieniu. Teraz takie wpisy zostają w pamięci i w kopii JSON, a tylko się nie wyświetlają.

### Średnie

2. **Ukryty filtr w zakładce „Nowe 24h”.** Wyniki i licznik były filtrowane po modelu, ale pole wyboru modelu było na tej zakładce schowane. Teraz filtr modelu i regionu jest tam widoczny.
3. **Importowane i zapisane pola nie były sprawdzane.** Uszkodzona kopia JSON mogła wyświetlić „NaN zł” albo „[object Object]”. Teraz cena, rocznik, przebieg, daty i teksty są normalizowane: mają właściwy typ i limit długości. Linki inne niż http/https są nadal odrzucane.
4. **Czytniki ekranu czytały całe listy od nowa** po każdym kliknięciu ♥, bo listy miały `aria-live`. Usunięto ten atrybut; komunikat (toast) nadal jest ogłaszany.
5. **Fokus znikał po kliknięciu ♥.** Lista jest przerysowywana, więc fokus wracał na początek strony. Teraz wraca na ten sam przycisk.
6. **Panele zakładek nie miały `role="tabpanel"` ani `aria-labelledby`.** Uzupełniono.

### Drobne

7. Limit daty publikacji w formularzu był ustawiany raz, przy otwarciu strony. Po dłuższym czasie przeglądarka blokowała bieżącą godzinę. Teraz limit odświeża się przy każdym kliknięciu pola.
8. Plakietka „Bezwypadkowy” w sprawdzonych ogłoszeniach była przypisana do pozycji na liście, nie do treści. Przy braku przebiegu trafiała na złą etykietę.
9. Powtórzone zdanie we wstępie oraz stara nazwa „AutoRadar Fiorino” w funkcji Udostępnij.

## Dodane ulepszenia (z listy poprzedniego audytu)

- Przy każdym sprawdzonym ogłoszeniu widać „Sprawdzono: data (X godz./dni temu)”, a po 3 dniach ostrzeżenie o możliwej nieaktualności.
- Ostrzeżenie o budżecie: auto z ceną spoza 28–33 tys. zł dostaje plakietkę „Poza budżetem”, komunikat przy zapisie i dopisek w wiadomości WhatsApp.
- Wiadomość WhatsApp i karty aut zawierają przebieg i deklarację bezwypadkowości, jeśli są podane.

## Zgodność z arkuszem `salony_male_dostawcze_uzywane.xlsx`

Arkusz jest spójny: liczby w zakładce „Legenda” (10 / 4 / 1) zgadzają się z listą. Poprawki w aplikacji:

- **Porsche Inter Auto:** dodano link do listy ofert VW Dostawcze (piamarket.pl) i profil OTOMOTO z arkusza. Wcześniej był tylko link do strony salonu. Miasta poprawiono na „Katowice, Sosnowiec, Tychy, Rybnik”, a adres w Tychach oznaczono jako niepotwierdzony.
- **VW Bednarek:** dodano wskazówkę z arkusza (profil na OTOMOTO, wyszukaj „Bednarek”).
- **Makrocar → Auto-Gazda (Gliwice):** aplikacja podaje nowszą nazwę i numer niż arkusz. Dopisano stary numer z arkusza jako informację. **Nie sprawdziłem tego w sieci.** Warto zaktualizować wiersz 7 arkusza albo potwierdzić dane telefonicznie.

## Weryfikacja

Testy w przeglądarce (lokalny serwer, Chromium):

- Dane starego typu (auto Qubo, zapisane wyszukiwanie, uszkodzone pola, link `javascript:`) po wczytaniu i zapisie: Qubo i wyszukiwanie zostały, uszkodzone pola znormalizowano, zły link i osierocone polubienie odrzucono.
- Formularz: zapis z polubieniem działa, parametry `utm_` są usuwane z linku, data z przyszłości jest odrzucana.
- Fokus wraca na przycisk ♥ w zakładce Samochody i Sprawdzone.
- Widok 390 px: brak poziomego przewijania.
- Brak błędów JavaScript w konsoli.

## Aktualizacja 12.11.2026: nowe ogłoszenia z ostatnich 24 h

### Błąd: linki OTOMOTO nie filtrowały modelu
OTOMOTO w kategorii dostawczych ignoruje model w ścieżce adresu. Link `/dostawcze/fiat/fiorino/slaskie` pokazywał wszystkie dostawcze Fiaty (Ducato, Scudo…). Dotyczyło to wszystkich 10 modeli. Teraz używany jest format `/dostawcze/fiat/slaskie/q-fiorino`, sprawdzony dla każdego modelu.

### Błąd: przycisk „Dzisiejsze” i linki „najnowsze” nic nie zmieniały
Prowadziły do tych samych wyników co zwykłe wyszukiwanie, posortowanych po roczniku. Teraz:
- OLX: `search[order]=created_at:desc`, OTOMOTO: `search[order]=created_at_first:desc`, Allegro: `order=n` (wszystkie sprawdzone lub zgodne z formatem portalu);
- Autoplac, Gratka, Sprzedajemy i Allegro Lokalnie mają oznaczenie „ustaw sort.”, bo ich sortowania nie da się ustawić w adresie (Gratka przekierowuje na motogratka.pl i nie trzyma filtra regionu).

### Zakładka „Nowe 24h”: wszystko w jednym miejscu
Zakładka otwiera się teraz przy starcie i zawiera:
1. **Konkretne nowe ogłoszenia** ze skanu OTOMOTO i OLX (12.11.2026, 15:25): 10 modeli, cena 28–33 tys. zł, do ok. 100 km od Gliwic. Liczy się data utworzenia ogłoszenia, nie odświeżenia. Przy każdym widać, czy spełnia kryteria, a jeśli nie, to dlaczego.
2. **80 linków „od najnowszych”**: każdy model na każdym portalu.
3. **Wszystkie 11 platform poleasingowych** i **strony ofert salonów** (w tym PIA Market i profil OTOMOTO Porsche Inter Auto).
4. Auta dodane ręcznie z datą wystawienia z ostatnich 24 h. Pokazują się teraz zawsze, nawet bez deklaracji bezwypadkowości, z listą braków.

### Wynik skanu (5 ogłoszeń, żadne nie spełnia wszystkich warunków)
| Ogłoszenie | Dlaczego nie pasuje |
|---|---|
| Peugeot Partner Van 2019, 29 900 zł, Cieszyn | „tylko pełna faktura / fv + 23%” → ok. 36 800 zł brutto; brak deklaracji „bezwypadkowy” |
| Fiat Doblò 2015 blaszak, 29 500 zł, Radomsko | ok. 102 km; faktura VAT; brak deklaracji bezwypadkowości |
| Fiat Doblò 2016 Maxi chłodnia, 32 900 zł, Chyżne | wersja Maxi; ok. 121 km |
| Fiat Doblò 2019 Lounge, 29 999 zł, Grodziec | wersja osobowa |
| Citroën Berlingo Multispace 2016, 29 900 zł, Kraków | wersja osobowa |

Nie skanowano: Allegro, Autoplac, Gratka, Sprzedajemy, Allegro Lokalnie, aukcje poleasingowe, salony. Są dostępne linkami w tej samej zakładce.

**Ograniczenie:** lista konkretnych ogłoszeń to migawka. Plik HTML nie pobiera nowych ogłoszeń sam, bo przeglądarka blokuje odczyt innych stron z lokalnego pliku. Po 24 h karty dostają oznaczenie „już starsze niż 24 h”. Linki „od najnowszych” działają zawsze.

## Co dalej (bez zmian względem poprzedniego audytu)

- Automatyczne pobieranie nowych ofert wymaga serwera lub oficjalnych API. Plik HTML pokazuje stan z chwili sprawdzenia.
- Synchronizacja między urządzeniami wymaga konta lub backendu.
- Edycja zapisanego auta, sortowanie, pole VIN, testy automatyczne.
- Adresy wyszukiwań na portalach (OLX, Allegro, Autoplac, Gratka itd.) nie zostały sprawdzone w sieci w tym audycie. Portale mogą zmienić format adresów.
