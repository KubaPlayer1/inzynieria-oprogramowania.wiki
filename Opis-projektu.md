Projekt zakłada stworzenie aplikacji okienkowej umożliwiającej użytkownikowi skompletowanie swojego własnego zestawu PC.
W aplikacji będzie można złożyć komputer stacjonarny z podanych grup podzespołów:
- procesor,
- płyta główna
- zasilacz,
- pamięć RAM,
- obudowa,
- wybór pamięci np. dyski Mvme m2, SSD, HDD.
- chłodzenie procesora z podziałem na chłodzenie wentylatorowe lub wodne z zintegrowaną chłodnicą i blokopompką
- karta graficzna

Program będzie uwzględniał tylko nowsze podzespoły będące aktualnie w użytku np. pamięć RAM od DDR4 w górę.
Podzespoły wybierane przez użytkownika będą sprawdzane pod kątem kompatybilności no. użytkownik wybrał procesor na soket LGA 1200 i płytę główną na 1151 coffe lake, program w tym wypadku powinien zwrócić błąd kompatybilności.

KONFIGURATOR OPIS:

Strona internetowa z postawioną lokalną bazą danych za pomocą XAMPP PhPMyadmin. Napisana za pomocą języków skryptowych: HTML, CSS, JS, PHP,
oraz z pomocą zewnętrznego ORM od DOCTRINE ORM i SYMPHONY.
Pobieranie i zapisywanie oraz usuwanie danych odbywa się za pomocą ORM.

PLIKI:

Wszystkie pliki znajdują się na głównej gałęzi "nein" (przepraszam za nazwę literówka) oraz są poukładane wedłóg rozszerzeń.
- plik główny index.html zawiera logowanie;
- folder PHP:
  - zawiera wszystkie pliki o rozszeżeniu .php obsługujące działanie logowania, wyszukiarkę, konfigurację
  - zawiera wszystkie pliki ze zmapowanymi tabelami z bazy danych za pomocą DOCTRINE ORM Entity,
  - zawiera pliki obsługujące ORM, vendor, Symphony, composer
- folder HTML:
  - zawiera pliki .html będące podstronami głównej strony (informacje)
- folder database:
  - zawiera wyeksportowane tabele z bazy (tylko tabele z peryferiami mają w sobie insertowane dane)
- folder JS:
  - przechowuje sktypt .js obsugujący plik index.html
- folder CSS:
  - zawiera 2 pliki .css obsługujące wygląd i animacje strony
- folder GRAPHICS:
  - zawiera grafiki wykorzystywane na stronie
Reszta folderów i plików są to pliki systemowe dodane przez Git albo foldery dodane przeze mnie jako wcześniejsze próby/błędy pisania tego projektu.