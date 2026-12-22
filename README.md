# Łoża. Kronika wsi

Wydanie trzecie z 20 grudnia 2026 roku. Kompletna aktualizacja [strony Łoży](https://adamzorib.github.io/loza/) z repozytorium `adamzorib/loza`. Punktem wyjścia była rewizja `ae5685bd2bb6ed42d983436b3b3feb88826b8587`. Przed zmianami porównano strony główną i narracyjną z publicznym wydaniem.

## Publikacja przez Claude Code

Rozpakuj ZIP obok lokalnego repozytorium. Otwórz Claude Code w repozytorium Łoży i przekaż mu poniższe polecenie.

> Sprawdź remote, gałąź publikacji GitHub Pages, status katalogu i historię zmian od rewizji podanej w README aktualizacji. Porównaj pliki z sąsiednim folderem Loza-Kronika-2026-12-20. Scal jego zawartość w katalogu publikacji, tak by index.html pozostał na dotychczasowym poziomie. Uwzględnij .nojekyll, assets i narzedzia. Zachowaj nowsze i niezwiązane zmiany. Uruchom python3 narzedzia/sprawdz.py oraz node --check script.js. Obejrzyj git diff i sprawdź liczbę materiałów. Zatwierdź wyłącznie aktualizację kroniki i wypchnij na właściwą gałąź bez force push. Po wdrożeniu sprawdź stronę, opowiesc.html#obory, #trakt, #doc-spis164, #grodzisko i wyszukiwanie numeru 93 w bibliografii. Podaj adres i identyfikator commitu.

## Zawartość wydania

- Sześć części kroniki, 46 pozycji w czytelni, 108 wpisów bibliografii (stan z 22 grudnia 2026 roku, po uzupełnieniu wiadomości o parafii, okręgu i rodzinie Gause). Źródła 1–77 zachowały numery. Zachowano wszystkie dotychczasowe adresy sekcji oraz oryginalne grafiki. Sześć nowych plików JPG to pełne strony wydawnictw. W tekście wyświetlane są też fragmenty tych stron.
- Opowieść liczy 16 rozdziałów, prolog i epilog, około 6500 słów. Przy tempie 190–215 słów na minutę daje to około 30–35 minut cichej lektury. Opowieści można też posłuchać: odtwarzacz na stronie czyta nagrania z katalogu `audio/` (18 plików); po zmianie tekstu rozdziału jego nagranie trzeba wykonać ponownie.
- Dwie mapy. Przy schemacie okolicy jest fragment dawnego arkusza z czterema punktami. W czytelni można powiększyć go bez oznaczeń. Działa wyszukiwanie w kronice pod Ctrl+K lub Cmd+K, osobno w źródłach po numerze, fragmencie opisu albo roku.

## Zmiany w kronice

- Spis z 1885 roku na czterech stronach, statystyka szkoły z 1927 roku i pełna strona leksykonu z 1930 roku. Czytelnia pokazuje wybrane fragmenty tabel. Powiększenie korzysta z całej strony.
- Weryfikacja pozycji 13, 19, 22, 33, 40, 42 i 43 oraz uzupełnienia w pozycjach 14, 49 i 73. Pozycje 78–82 dotyczą szkół w Łoży i Raciniewie oraz obowiązków gospodarzy z Wyczech. Pozycje 83–85 prowadzą do spisów powojennej gminy z siedzibą w Biskupnicy.
- Prasa lokalna, wykaz dróg i ogłoszenia z lat 1974–2002, fundusz sołecki z grudnia 2026 roku oraz wypisy Bära z ksiąg sąsiedniego Raciniewa. Przy domniemanej transakcji z 1804 roku rozdzielono relację z późniejszego opracowania i nazwiska spotykane w wypisach.
- Mapa ze wskazaniem młyna, dworu, grobowca i strzelnicy. Nowe rozdziały o osadnikach, oborach, doręczycielu, gruntach trzech wsi i uczniach chodzących na przystanek.

## Granice ustaleń

W aktach udostępnionych wyłącznie w formie opisów sprawdzono sygnatury i daty. Nie zidentyfikowano nazwisk pierwszych osadników w samej Łoży. Nie znaleziono relacji naocznego świadka z Łoży z 1945 roku. Prasowe ogłoszenia z 2000 roku nie potwierdzają sprzedaży. Plan funduszu sołeckiego nie potwierdza wykonania zadania. Katalog mapy pod numerem 37 pozostaje do weryfikacji. Fragment arkusza znajduje się w katalogu assets, opis kopii jest pod numerem 38.

## Podgląd i aktualizacje

Otwórz `index.html` lokalnie lub uruchom w katalogu strony `python3 -m http.server 8000`. Zasoby są lokalne. Internet jest potrzebny do otwierania zewnętrznych źródeł i sąsiednich kronik. Po zmianie faktów zaktualizuj obie wersje tekstu. Nowe pozycje bibliografii dopisuj na końcu.

```sh
python3 narzedzia/eksport.py
python3 narzedzia/sprawdz.py
node --check script.js
```

Pierwszy skrypt odświeża `Kronika.md` oraz `Zrodla.csv`. Drugi porównuje je ze stroną, kontroluje przypisy, łącza wewnętrzne, spis rozdziałów i galerię. Nie sprawdza działania obcych serwisów.

## Autorstwo i materiały

- Ilustracja z aleją klonową jest współczesną wizją wykonaną z użyciem AI. Mapa jest schematem. Pod każdym skanem umieszczono odesłanie do publikacji źródłowej. Zachowaj te podpisy przy dalszej redakcji.
- Pliki krojów Cormorant Garamond, Lora i DM Sans są dostarczane z odpowiednimi licencjami OFL w katalogu `assets`.
