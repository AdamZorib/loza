# Kronika Łoży

Strona w języku polskim o Łoży, gm. Czarne, pow. człuchowski. Obejmuje sześć rozdziałów, mapę schematyczną, kalendarium, indeks osób, streszczenie niemieckie, 36 materiałów w czytelni, wykaz tropów do sprawdzenia i bibliografię z 77 pozycji. Przy każdej pozycji zaznaczono, jak źródło odczytano. Działa bez instalowania pakietów. Do czytania lokalnego otwórz plik `index.html` w przeglądarce. Połączenie z internetem jest potrzebne tylko do otwierania zewnętrznych źródeł.

## Publikacja na GitHub Pages

1. Rozpakuj archiwum. Utwórz na GitHubie repozytorium o nazwie np. `loza`. Jeżeli korzystasz z bezpłatnego konta GitHub Free, wybierz publiczne repozytorium.
2. Prześlij zawartość rozpakowanego katalogu do głównego katalogu repozytorium. Obok siebie powinny się znaleźć `index.html`, `script.js`, `style.css` i katalog `assets`. Zatwierdź pliki w gałęzi `main`.
3. Otwórz **Settings → Pages**. W sekcji **Build and deployment** wybierz **Source → Deploy from a branch**. Ustaw **main** i **/ (root)**, po czym kliknij **Save**.
4. Adres opublikowanej strony znajdziesz w zakładce Pages po zakończeniu wdrożenia. Sprawdź, czy widać ilustrację i czy otwierają się skany.

[Instrukcja GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Rozbudowa kroniki

- Główna treść i przypisy znajdują się w `index.html`. Każdy rozdział ma własny element `article` z identyfikatorem. Zachowuj identyfikatory źródeł przy korektach. Odesłania w tekście mają atrybut `data-ref`.
- Wyszukiwarka, mapa i przeglądarka skanów działają w `script.js`. Wygląd na telefonach, komputerach i wydrukach reguluje `style.css`.
- Dołączono kopię tekstu w pliku `Kronika.md` oraz spis źródeł w `Zrodla.csv` z separatorem średnikowym i kodowaniem UTF-8. To materiały redakcyjne. Zmiany w nich trzeba też wprowadzić w HTML.
- W dokumencie z 1360 r. użyto nazwy Bircholcze. W spisach z lat 1885, 1905 i 1910 wieś i obszar dworski mają oddzielne wiersze. Informację o spisie z 1925 r. zaczerpnięto z wydania z 1930 r. z uwzględnieniem późniejszych zmian granic.
- Przy pozycjach oznaczonych „AKTA” sprawdzono opisy katalogowe. Wskazane teczki i zespół archiwalny to materiał do dalszych badań.
- Podstronę o Biernatce przywołano w bibliografii oraz na mapie. Nie trzeba zmieniać ustawień obecnej strony. Aby odesłać z niej do kroniki Łoży, po publikacji osobnego repozytorium `loza` można dodać w jej nawigacji odnośnik `<a href="../loza/">Kronika Łoży</a>`.
- Ilustracja z aleją klonową jest współczesną wizją wykonaną z użyciem AI. Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Pliki krojów Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.

Wydanie drugie, grudzień 2026 r. Numery źródeł 1–77 są stałe. Nowe pozycje dopisuj na końcu. `Kronika.md` i `Zrodla.csv` odtwarza polecenie `python3 narzedzia/eksport.py`.

Plik index.html umieszczony poza archiwum ZIP zawiera osadzone skany, kroje pisma i kod. Działa samodzielnie. W archiwum ZIP te elementy są rozdzielone do dalszej edycji.
- `opowiesc.html` to narracyjna wersja kroniki do czytania ciągiem. Powtarza fakty z `index.html` i odsyła do jego przypisów (`index.html#ref-…`) i skanów (`index.html#doc-…`). Po każdej poprawce merytorycznej w kronice sprawdź, czy nie trzeba poprawić także opowieści.
