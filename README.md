# MP1 – Projekt witryny WordPress: Obsidian Auto Detailing

## 1. Opis fikcyjnej firmy
* **Nazwa firmy:** Obsidian Auto Detailing
* **Slogan:** Lakier gładki jak szkło. Profesjonalna ochrona i pielęgnacja aut
* **Branża i oferta:** Studio kosmetyki samochodowej premium. Specjalizacja w bezkompromisowej korekcie lakieru, aplikacji powłok ceramicznych i kwarcowych, montażu bezbarwnych folii ochronnych (PPF) oraz kompleksowym detailingu wnętrz.

---

## 2. Grupa docelowa i Persony

### Persona 1: Paweł (34 lata) – Manager w korporacji
* **Kontekst:** Kupił nowy samochód w leasingu i chce od razu zabezpieczyć powłoką ceramiczną lakier przed mikrorysami oraz ułatwić jego bieżące mycie.
* **Problem:** Bardzo napięty grafik, brak czasu na wizyty w punktach usługowych. Szuka konkretnych informacji o pakietach ochronnych na smartfonie.
* **Urządzenie:** Smartfon (iOS / Android)
* **Oczekiwane CTA:** „Poproś o wycenę” / „Zarezerwuj termin”

### Persona 2: Marek (48 lat) – Przedsiębiorca
* **Kontekst:** Właściciel kilkuletniego auta klasy premium, w którym chce wykonać pełną korektę lakieru i czyszczenie skórzanej tapicerki.
* **Problem:** Obawia się powierzenia wartościowego auta nieprofesjonalnemu zakładowi. Szuka sprawdzonych opinii i autentycznych zdjęć z realizacji.
* **Urządzenie:** Laptop / Komputer stacjonarny
* **Oczekiwane CTA:** „Zobacz Galerię” / „Kontakt”

---

## 3. Architektura informacji (Mapa strony / Sitemap)
Docelowa struktura witryny obejmuje 6 głównych podstron (zgodnie z finalnym wdrożeniem):
1. **Strona główna** – Sekcja hero z hasłem przewodnim, skrót oferty (*Nasze usługi*) oraz przycisk CTA kierujący do formularza kontaktowego.
2. **Oferta** – Przejrzyste pakiety usług (Korekta lakieru, Powłoki ceramiczne, Folie PPF, Detailing wnętrza) wraz z odnośnikami do kontaktu.
3. **O nas** – Opis studia, podejście do pielęgnacji aut oraz dbałość o detale.
4. **Aktualności** – Sekcja wpisów (blog) z 2 kategoriami i 3 opublikowanymi artykułami.
5. **Kontakt** – Dane teleadresowe oraz interaktywny formularz kontaktowy (Contact Form 7) z polskimi etykietami, komunikatami i zgodą RODO.
6. **Polityka prywatności** – Informacje o przetwarzaniu danych osobowych (RODO), plikach cookies oraz oznaczenie materiałów wygenerowanych przez AI.

---

## 4. Uzasadnienie wyboru technologii (WordPress)
Wybrano system WordPress (model *self-hosted*), ponieważ zapewnia pełną własność danych, elastyczność oraz niezależność od zewnętrznych platform abonamentowych SaaS (np. Wix).

Podstawowe argumenty:
* **Popularność i wsparcie:** Według danych W3Techs WordPress napędza ponad 58% rynku systemów CMS, co gwarantuje bogaty ekosystem wtyczek i motywów.
* **Rozwojowość:** Pozwala na łatwą rozbudowę witryny w kolejnych etapach projektu (MP3) o pełnoprawny sklep internetowy oparty na WooCommerce bez konieczności migracji.
* **Łatwość zarządzania treścią:** Intuicyjny panel administracyjny umożliwia szybką edycję cennika, dodawanie zdjęć czy modyfikację podstron przez obsługę studia.

---

## 5. Zmiany względem wireframe i wstępnej mapy strony
W trakcie realizacji projektu w WordPressie wprowadzono świadome uproszczenia względem wstępnego szkicu (`wireframe-mp1.pdf`):
* Pozycję menu **Usługi i Cennik** zastąpiono krótszą nazwą **Oferta**.
* Podstronę **Galeria** zastąpiono sekcją **Aktualności** (blog z 2 kategoriami i 3 wpisami).
* Przycisk CTA na stronie głównej zmieniono z *Poproś o wycenę* na *Umów wizytę* (linkujący do formularza kontaktowego).
* W stopce zamiast godzin otwarcia umieszczono pełne dane kontaktowe, nawigację oraz odnośnik do *Polityki prywatności*.

---

## 6. Środowisko i eksport projektu
Projekt został zrealizowany w środowisku **WordPress Playground** (ze względu na problemy z uruchomieniem lokalnego Dockera).

**Pliki w repozytorium:**
* **`obsidian-auto-detailing-mp1.zip` (37 MB)** – **finalny, pełny eksport projektu MP1** do zaimportowania w WordPress Playground (dostępny w głównym katalogu repozytorium oraz w zakładce **Releases** jako `obsidian-auto-detailing-mp1`).
* **`wordpress-playground.zip`** – wcześniejszy/bazowy eksport środowiska (pozostawiony poglądowo).
* **`wireframe-mp1.pdf`** – wstępny szkic witryny.
* **`docker-compose.yml`** – oryginalny plik konfiguracyjny z laboratorium (niezmodyfikowany).

Najważniejsze ustawienia WordPressa:
* **Bezpośrednie odnośniki:** *Nazwa wpisu* (`/%postname%/`).
* **Czytanie:** statyczna *Strona główna* oraz strona wpisów *Aktualności*.
* **Style globalne:** ciemna paleta kolorów (`#0d0e11`, `#f3f4f6`, `#55c8e8`, `#a5eaff`) i lokalne fonty `Manrope` oraz `Fira Code`.

---

## 7. Audyt dostępności (Lighthouse i WAVE)
* **Lighthouse (Snapshot):** Ułatwienia dostępu `22/22`, Sprawdzone metody `4/4`, SEO `5/5`, Wydajność `1/1`.
* **WAVE:** `Contrast Errors: 0`, `AIM Score: 9.7 / 10`, poprawna hierarchia nagłówków (`1× H1`) oraz tekst alternatywny.
* **Uwaga techniczna:** pojedynczy błąd `Missing form label` oraz flaga języka `en-US` zgłaszane przez WAVE wynikają z zewnętrznego paska narzędzi środowiska **WordPress Playground**, a nie z kodu samej witryny.
* **Wdrożone poprawki WCAG 2.2 / RWD:** `scroll-padding-top: 6rem`, minimalny rozmiar celów dotykowych (`24×24 px`), płynna typografia `clamp()`, poprawiony kontrast dat wpisów (`#cbd5e1`), poprawiony kontrast błędów formularza (`#ff9a9a`), reguły mobilne `@media (max-width: 600px)` oraz `overflow-x: hidden`.

---

## 8. Źródła i licencje
* **WordPress**, motyw **Twenty Twenty-Five**, wtyczka **Contact Form 7** – licencja GPLv2+.
* **Fonty (`Manrope`, `Fira Code`)** – wbudowane lokalnie w motyw *Twenty Twenty-Five* (brak zewnętrznych połączeń z Google Fonts).
* **Grafiki (ikona diamentu, tło WebP)** – materiały przygotowane na potrzeby projektu edukacyjnego (elementy wygenerowane przez AI oznaczono w *Polityce prywatności*).

---

## 9. Użycie AI
* **Narzędzie:** Gemini (czat AI).
* **Zakres użycia:** pomoc w przygotowaniu struktury kodu bloków HTML pod WordPress, stylów CSS (nawigacja, formularz kontaktowy CF7, poprawki WCAG 2.2 / RWD), szkiców treści (np. Polityka prywatności, opisy) oraz weryfikacja wyników audytu WAVE i Lighthouse.
* **Co poprawiono ręcznie:** konfiguracja panelu WordPress (*Bezpośrednie odnośniki*, *Style globalne*, *Contact Form 7* i tłumaczenie zakładki `Messages`), poprawka literówek w stopce i danych kontaktowych, wgranie i dostosowanie mediów oraz wykonanie testów i zrzutów ekranu.
* **Oznaczenie na stronie:** informacja o wykorzystaniu grafik wygenerowanych przez AI znajduje się w podstronie **Polityka prywatności** (pkt 7).
```[cite: 21, 22, 24, 25, 26, 27, 28]

Wklej to do swojego `README.md`, dorzuć do paczki zrzuty ekranu (WAVE, Lighthouse, strona), `wordpress-playground.zip`, `wireframe-mp1.pdf` i `docker-compose.yml` — i masz komplet do oddania. Powodzenia!