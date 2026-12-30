# vigilane.pl

Strona VIGILANE P.S.A. z portfolio aplikacji spółki – `index.html`, podstrona `dane-spolki/` (dane rejestrowe wymagane na stronie spółki, odnośnik w stopce) podstrona `relumine/` (pobieranie najnowszego `Relumine.zip` z wydań GitHuba) `kaskada/prywatnosc/` (polityka prywatności Kaskady – adres podany w Konsoli Play i w aplikacji, od 2.12.2026) `scintra/` i `scintra/en/` (od 30.12.2026 tylko przenoszą na https://scintra.app/pl/ i /en/, a `/scintra/?lang=de` na wersję niemiecką itd.; strona aplikacji jest w repozytorium Scintry, katalog `strona/`), `scintra/kody/` (opisy często szukanych kodów błędów; strony i wpisy w mapie witryny tworzy skrypt `tools/web/kody.py` z repozytorium aplikacji – nie poprawiać ich ręcznie) i `scintra/prywatnosc/` (polityka prywatności Scintry – ten sam adres w Konsoli Play i w „O aplikacji”, od 21.12.2026), bez budowania, po polsku i angielsku (domyślnie po polsku, angielski pod przyciskiem EN).

Mapa witryny: `sitemap.xml` (zgłoszona w Google Search Console, właściwość „Domena” vigilane.pl na igor.zuber@vigilane.pl) i `robots.txt` z odnośnikiem do niej. Nowa podstrona = nowy wpis w `sitemap.xml`; przy zmianie treści strony poprawić jej `lastmod`.

Hosting: GitHub Pages z gałęzi `main`, domena w pliku `CNAME` (`vigilane.pl`). DNS w OVH: rekordy A domeny na adresy GitHub Pages, `www` jako CNAME na `excursor.github.io` (do zmiany na `vigilane-psa.github.io` po przeniesieniu repozytorium do organizacji) – GitHub przekierowuje www.vigilane.pl na vigilane.pl.

Repozytorium: github.com/vigilane-psa/vigilane.pl (do 6.12.2026 na koncie `excursor`).

Repozytorium jest publiczne – tylko informacje jawne (dane z KRS, opisy aplikacji).

Logo spółki (od 28.12.2026): napis „› vigilane_” – znak zachęty, nazwa krojem JetBrains Mono SemiBold zamienionym na krzywe i kursor. Na stronie głównej jest wstawione w nagłówek jako SVG: napis w kolorze `--ink`, znak i kursor w kolorze `--accent`, więc samo zmienia się w ciemnym motywie; kursor mruga 4 razy po wejściu na stronę (bez mrugania przy „ogranicz ruch”). Ikonka karty (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png` w katalogu głównym) to „›v_” na granatowym tle – na stronach spółki; strony aplikacji (Scintra, Relumine) mają własne ikonki. Kolory: granat #14213A, bursztyn #F0A443 (na jasnym tle #B45309).
