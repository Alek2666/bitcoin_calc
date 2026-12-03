# WebCameraSki: pełny kontekst projektu

Stan na 3 grudnia 2026. Ten plik zbiera wszystko, co powstało: brief, decyzje, dane, sprawdzone fakty,
pliki i sposób odtworzenia każdego elementu. Repozytorium jest prywatne (widzi je tylko właściciel),
a surowe materiały klienta (nagrania, logotypy, muzyka) nie trafiają do gita (`.gitignore`).

---

## 1. Zawartość paczki

```
pakiet/
  KONTEKST.md                      ten plik
  filmy/
    WebCameraSki_App_Preview_9x16_886x1920.mp4   master pionowy, App Store App Preview
    WebCameraSki_16x9_1920x1080.mp4              master poziomy (YouTube, social, strona)
    web/promo-9x16.mp4, promo-16x9.mp4           lekkie wersje z landing page (600 px bez dźwięku, 1280 px z dźwiękiem)
    petle-z-kamer/loop-*.mp4                     pętle z 4 kamer, 1280x720
  audio/
    WebCameraSki-muzyka-20s.m4a      ścieżka użyta w filmach (Winter Horizon, przycięta do 20 s)
    AUDIO.md                         prompty Suno i ElevenLabs, efekty, cue sheet, lektor
  grafika/
    ekrany-aplikacji/                9 ekranów PNG 1179x2556 (pion) lub 2556x1179 (poziom), przezroczyste rogi
    kadry-z-kamer/                   kadry z 4 kamer: PNG (kadr użyty w filmie) i JPG (drugi kadr)
    logotypy/webcameraski/           oficjalne pliki z aplikacji (APK) + wektor SVG logo WebCameraSki
    logotypy/webcamera-pl/           logo WebCamera.pl: SVG kolor, SVG białe, PNG białe 2000 px
    logotypy/osrodki/                logo Kasina SKI, Kotelnica, Master-Ski, Kasprowy Wierch (z API, 360 px)
    aplikacja/                       home_hero.jpg i splash.jpg z aplikacji (APK)
    elementy-ui-ze-screenow/         wycinki ze screenów aplikacji (hero, ski pass, aktualności, miniatury)
    ikony-material/                  29 ikon Material Icons w 3 kolorach (biały, czerwony, granat), SVG
    landing/                         grafiki nowego landing page (webp) + zrzuty/ (desktop i telefon)
    strona-na-webcamera-pl/          zrzut obecnej strony na webcamera.pl (3.12.2026)
  dane/
    api-webcameraski-2026-12-03.json  pełny zrzut API aplikacji z dzisiaj
    ANALIZA-PRAWDY.md                 analiza prawdziwości starej strony (19.10.2026)
  zrodla/
    webcameraski-zrodla.zip           kod animacji (HTML/CSS/JS, render) i landing page
```

---

## 2. Brief (wymagania)

Reklama aplikacji WebCameraSki do App Store, zrobiona w HTML, CSS i JavaScript i nagrana jako film.

- Wygląd 1:1 z aplikacją: style, kolory, fonty, ikony i układ ekranów jak na screenach.
- Pokazać: kamery na żywo z niemal wszystkich stoków w Polsce, warunki na żywo, kamery pogodowe, kanał dla narciarzy.
- Bateria 100%, reklama w aplikacji usunięta.
- Motion design z tekstem pisanym na maszynie, kilka haseł.
- Płynne fade in i fade out, easy ease (najważniejsze), ładne ruchy kamery.
- Maksymalnie 20 sekund.
- Tylko zima, bez błędów merytorycznych (film powstawał latem, więc dane i nagrania podał klient).
- Muzyka: prompty do Suno i ElevenLabs; ostatecznie użyta gotowa ścieżka klienta „Winter Horizon”.
- Na końcu białe logo WebCamera.pl (plik klienta `alpha_webcamera_white.png`).
- Druga wersja 16:9 z dwoma innymi ośrodkami, żeby było mniej monotematycznie.
- Landing page: odświeżony, lekki, biały, bez myślników typu em dash; logotypy tylko w oryginalnych kolorach albo białe.

### Ośrodki i liczby z briefu (stan sezonowy, podany przez klienta)

| Film | Ośrodek | Trasy | Wyciągi | Śnieg | Logo |
|---|---|---|---|---|---|
| 9:16 | Kasina SKI (Kasina Wielka) | 4/4 | 2/2 | 75 cm | 20.png |
| 9:16 | Kotelnica Białczańska (Białka Tatrzańska) | 18/18 | 11/11 | 65 cm | resortlogo-21.png |
| 16:9 | Master-Ski (Tylicz) | 11/11 | 6/6 | 80 cm | logo klienta |
| 16:9 | Kasprowy Wierch - PKL (Zakopane) | 3/3 | 3/3 | 110 cm | resort-logo-22.png |

---

## 3. Filmy

### Parametry techniczne (oba mastery)

- H.264 High, poziom 4.0, yuv420p, BT.709, 30 kl./s, dokładnie 20,0 s.
- Dźwięk AAC 256 kb/s, 48 kHz, stereo; na końcu wyciszenie 0,5 s.
- `+faststart` (odtwarzanie od razu w przeglądarce).
- 9:16: 886x1920, zgodny ze specyfikacją App Preview dla iPhone 6.5", 6.7" i 6.9".
- 16:9: 1920x1080.

### Scenariusz (wspólny dla obu formatów, czasy w sekundach)

| Czas | Obraz | Hasło (pisane na maszynie) |
|---|---|---|
| 0,0 do 0,6 | fade in, telefon wjeżdża w 3D, ekran główny | |
| 0,35 do 3,05 | 1,15 tap w wyszukiwarkę, 1,3 lista ośrodków, od 1,95 wpisywanie nazwy, 2,85 tap w wynik | **Znajdź swój stok** / ponad 100 ośrodków w jednej aplikacji |
| 3,0 do 6,45 | ekran ośrodka, liczniki śniegu, tras i wyciągów, przewinięcie, 5,72 zakładka „Kamery”, 6,64 tap ▶ | **Warunki na żywo** / śnieg, trasy i wyciągi |
| 6,78 do 7,65 | telefon obraca się do poziomu, kamera na żywo na pełnym ekranie | |
| 7,05 do 10,1 | obraz z kamery, pod telefonem przesuwają się nazwy ośrodków, 8,85 do 9,4 przesunięcie na kamerę drugiego ośrodka | **Kamery na żywo** / z niemal wszystkich stoków w Polsce |
| 10,3 do 14,0 | powrót do pionu, ekran drugiego ośrodka, liczniki, przewinięcie do pogody | **Pogoda na stoku** / prognoza i kamery pogodowe |
| 14,28 do 17,2 | tap „Start”, aktualności, „W liczbach”, przesunięcie aktualności | **Kanał dla narciarzy** / aktualności prosto ze stoków |
| 17,25 do 19,45 | telefon odjeżdża, białe logo WebCamera.pl, czerwona kreska | **Zawsze bliżej gór** / OŚRODKI • TRASY • WYCIĄGI • KAMERY • POGODA |
| 19,45 do 20,0 | fade out | |

Wersja 9:16 pokazuje Kasina SKI i Kotelnicę (wpisywane słowo: „Kasina”). Wersja 16:9 pokazuje Master-Ski i Kasprowy Wierch
(wpisywane słowo: „Master”), telefon stoi po prawej, hasła są po lewej.

### Ruch i animacja

- Easy ease jak w After Effects: `cubic-bezier(.33, 0, .67, 1)`; łagodne wejścia: `cubic-bezier(.45, 0, .15, 1)`.
- Kamera to klatki kluczowe (x, y, skala, obrót 3D) interpolowane w czasie; cały film liczy się deterministycznie z czasu `t`,
  więc każda klatka renderu jest identyczna przy każdym uruchomieniu.
- Telefon renderowany w podwójnej rozdzielczości i skalowany w dół, dzięki temu tekst w 3D jest ostry.
- Delikatny śnieg w dwóch warstwach (za telefonem i przed nim).

### Kamery w filmie

- Zakładka „Kamery” pokazuje prawdziwą liczbę kamer ośrodka z API: Kasina SKI 3, Master-Ski 7.
  Pierwsza karta to nagranie na żywo, dalsze są wygaszonymi kartami zastępczymi.
- Pasek nazw pod telefonem zawiera tylko ośrodki, które naprawdę mają kamery w aplikacji
  (Baba Korbielów usunięta, bo nie ma kamery).

---

## 4. Styl aplikacji

### Kolory

| Token | Kolor | Użycie |
|---|---|---|
| `--bg` | `#0b1c34` | tło aplikacji, granat |
| `--card` | `#122a4d` | karty |
| `--chip` | `#16345c` | chipy, pola |
| `--bar` | `#1d273d` | dolny pasek nawigacji |
| `--red` | `#e41f26` | akcent, „NA ŻYWO”, kreska pod logo |
| `--t2` | `#b4c7e5` | tekst drugorzędny |
| `--t3` | `#7890b3` | tekst trzeciorzędny |
| | `#ffffff` | tekst główny |

### Typografia i ikony

- Aplikacja (Flutter) na iOS używa systemowego SF Pro. W filmie użyty jest Inter (licencja OFL, dołączony do projektu),
  dobrany rozmiarami do SF Pro na podstawie nakładania na screeny aplikacji.
- Ikony: Material Icons (Apache 2.0), te same co w aplikacji. 29 ikon w `grafika/ikony-material/`.
- Pasek statusu: 9:41, pełny zasięg, Wi-Fi, bateria 100%.

### Logotypy (zasada: oryginalne kolory albo białe)

- WebCameraSki: `logo_full.png` (1200x243, oryginalne kolory), `wordmark_white.png`, `logo_mark_white.png`, `logo_icon.png`:
  oficjalne pliki wyciągnięte z aplikacji. Wektor `webcameraski-logo-wektor-bialy.svg` to obrys logo
  (biały z czerwoną kreską), użyty w animacji.
- WebCamera.pl: oficjalny SVG w kolorach, jego biała wersja i biały PNG 2000x407 (logo końcowe filmu).
- Ośrodki: logo z serwera aplikacji (`static.webcamera.pl/resorts_ski/resortlogo-N.png`).

---

## 5. Dane i weryfikacja

Źródło: API aplikacji `https://www.webcamera.pl/api/webcameraski_ios_android/data.json.php`
(adres znaleziony w aplikacji Android; aplikacja pobiera z niego wszystkie dane).
Odświeżenie liczb: `python3 landing/tools/sprawdz-liczby.py`.

### Liczby z API

| | 19.10.2026 | 3.12.2026 |
|---|---|---|
| Ośrodki | 111 (107 PL, 4 SK) | 111 (107 PL, 4 SK) |
| Kamery | 280 (276 aktywnych) | 282 (278 aktywnych) |
| Kamery co najmniej 720p / Full HD | 274 / 225 | 276 / 230 |
| Ośrodki z kamerą | 91 | 91 |
| Trasy | 636 | 614 |
| Długość tras | 364 km | 364 km |
| Wyciągi | ponad 460 | 511 |
| Czynne teraz | 0 (poza sezonem) | 14 ośrodków, 26 tras, 58 wyciągów |
| Ski passy w API | były | brak (lista pusta) |

### Co w filmie pochodzi z API, a co jest przykładowe

- Z API: nazwy i miejscowości ośrodków (Kasina SKI w Kasinie Wielkiej, Master-Ski, Kasprowy Wierch - PKL),
  liczby kamer, liczba ośrodków (111), lista ośrodków z kamerami.
- Z briefu klienta: śnieg, trasy i wyciągi czterech ośrodków (stan pełnego sezonu; dziś API pokazuje
  np. Kasina 1/4 tras i 50 cm, Kotelnica jeszcze zamknięta).
- Przykładowe (dobrane do nagrań): pogoda (np. Kasina -5°C bezchmurnie, Kasprowy -8°C) oraz „96 czynnych” w sekcji „W liczbach”.
  Poza sezonem API ma 0 czynnych ośrodków, więc tę liczbę trzeba było przyjąć.

### Błędy w danych aplikacji (do zgłoszenia zespołowi)

- Bachledka Ski & Sun ma kraj „Polska”, a leży w Ždiarze na Słowacji (stąd polska flaga przy niej).
- 20 ośrodków nie ma żadnej kamery, m.in. Baba Korbielów, Karpacz Ski Arena, Stożek, Pilsko Jontek.
- 4 kamery są wyłączone, ale nadal przypisane do ośrodków.
- `buy_url` jest pusty we wszystkich ośrodkach.

---

## 6. Audio

- W filmach: ścieżka klienta „Winter Horizon” (WAV), przycięta do 20 s, z wyciszeniem na końcu.
- `audio/AUDIO.md`: gotowe prompty do Suno (styl, BPM, drop na 7,65 s) i ElevenLabs (muzyka z sekcjami,
  9 efektów dźwiękowych, lektor po polsku) oraz tabela znaczników czasu.
  Uwaga: w tabeli liczniki „W liczbach” mają stare wartości (110 / 96 / 619); w filmie jest 111 / 96 / 636.

---

## 7. Landing page

### Nowa strona (folder `landing/` w repozytorium, zrzuty w `grafika/landing/zrzuty/`)

- Biała, lekka, bez em dashy. Statyczny HTML, CSS i JS, bez frameworków, font Inter wbudowany, obrazy webp,
  wideo ładowane dopiero przy przewinięciu.
- Hero: „Zawsze bliżej gór” pisane na maszynie, telefon z ekranem aplikacji i kamerą na żywo.
- Liczby z API (110+ ośrodków, 270+ kamer, 360+ km tras, 460+ wyciągów), funkcje, lista ośrodków z filtrem regionów,
  film 16:9, FAQ, linki do sklepów (App Store id1488342079, Google Play com.webcamera.webcameraski).
- Logotypy wyłącznie w oryginalnych kolorach albo białe.

### Analiza prawdziwości starej strony (pełna tabela: `dane/ANALIZA-PRAWDY.md`)

- „350 kamer”: nieprawda (było 280, 276 aktywnych).
- „Jedyna aplikacja dla narciarzy”: nieprawda (m.in. iSKI Polska ma kamery na żywo).
- „200 km tras”: zaniżone (364 km).
- „Ponad 100 ośrodków”: prawda, ale bez Słowacji (111, w tym 4 na Słowacji).
- Opisy w sklepach nadal mają „ponad 200” kamer i „200 km”.

### Obecna strona na webcamera.pl (sprawdzone 3.12.2026)

Pod adresem https://www.webcamera.pl/Lp/aplikacja-narty-snowboard-kamery jest już nowa wersja,
oparta na naszym landing page, ale ze zmienionymi tekstami. Zrzut: `grafika/strona-na-webcamera-pl/`.

| Tekst na stronie | Werdykt | Dane z API 3.12.2026 | Propozycja |
|---|---|---|---|
| „Jedyna aplikacja z kamerami na żywo ze stoków narciarskich w Polsce” | **Nieprawda** | iSKI Polska też pokazuje kamery na żywo | „Kamery na żywo ze stoków w Polsce i na Słowacji” |
| „Kamery ze 100 stoków narciarskich w Polsce i na Słowacji” | **Zawyżone** | kamery ma 91 ośrodków | „Kamery z ponad 90 ośrodków” |
| „250+ kamer na stokach” | Prawda, zaniżone | 278 aktywnych | „270+ kamer” |
| „110+ ośrodków” | Prawda | 111 | zostaje |
| „360+ km tras” | Prawda | 364 km | zostaje |
| „460+ wyciągów” | Prawda, zaniżone | 511 | „500+ wyciągów” |
| Filtr „Wszystkie 109” przy „110+ ośrodków” | Niespójne | 111 | ujednolicić |

---

## 8. Jak odtworzyć każdy element

Repozytorium: `Alek2666/bitcoin_calc` (prywatne), gałąź `claude/webcamera-ski-app-promo-aj02fv`.
Kod jest też w `zrodla/webcameraski-zrodla.zip`.

```
cd webcameraski-promo
npm install
npm run assets          # nagrania, logo, audio wg promo.config.json -> assets/
npm run render          # 9:16 -> out/webcameraski-app-preview.mp4
npm run assets:16x9
npm run render:16x9     # 16:9 -> out/webcameraski-16x9.mp4
node render/export-screens.mjs out/screens   # ekrany aplikacji PNG
node render/render.mjs --stills 1,5.2,9      # pojedyncze klatki do out/
```

- Teksty, liczby, ośrodki, pogoda: `js/data.js` (9:16) i `js/data-16x9.js` (16:9). Po zmianie wystarczy ponowny render.
- Ścieżki do plików klienta: `promo.config.json` i `promo.config.16x9.json`.
- Podgląd na żywo: otwórz `index.html` lub `index-16x9.html` w Chrome.
- Landing: `landing/index.html` (statyczny, wystarczy wgrać folder na serwer).

---

## 9. Ważne: mastery w tej paczce są odtworzone

Oryginalne pliki klienta (4 nagrania z kamer, WAV „Winter Horizon”, `alpha_webcamera_white.png`) były w poprzednim
kontenerze, który został usunięty po czasie bezczynności. Mastery w tej paczce zrenderowano ponownie z kopii w repozytorium:

- Nagrania kamer: z pętli 1280x720 z landing page (`landing/media/loop-*.mp4`), a nie z oryginałów w pełnej rozdzielczości.
  Kadr Kasiny jest zgodny co do klatki; w Kotelnicy, Master-Ski i Kasprowym obraz startuje o 1 s później niż w pierwszych masterach.
- Muzyka: wyciągnięta z wersji webowej filmu (AAC 160 kb/s), a nie z oryginalnego WAV.
- Logo końcowe: biały PNG z oficjalnego SVG WebCamera.pl zamiast pliku `alpha_webcamera_white.png`.

Animacja, teksty, czasy i dane są identyczne. Żeby dostać mastery 1:1 z pierwszego renderu, wystarczy ponownie wgrać
te 6 plików i uruchomić `npm run assets` oraz `npm run render`.

---

## 10. Otwarte kwestie

1. Hasło „z niemal wszystkich stoków w Polsce”: kamery ma 91 ze 111 ośrodków. Bezpieczniej: „z ponad 90 ośrodków”.
2. Obecna strona na webcamera.pl: usunąć „Jedyna aplikacja…” i poprawić „100 stoków” (sekcja 7).
3. Opisy w App Store i Google Play: zaktualizować „ponad 200” kamer i „200 km” tras; ujednolicić nazwę aplikacji.
4. „W liczbach” w filmie: 636 tras (październik); dziś API podaje 614. Zmiana jednej liczby w `js/data.js` i render.
5. Pogoda i „96 czynnych” w filmie są przykładowe (zimowe, dobrane do nagrań).
6. Błędy w danych aplikacji (sekcja 5) do przekazania zespołowi aplikacji.
7. Pasek ski passów (Tatry Super Ski, Wiślański Ski Pass) na ekranie „Start” pochodzi ze screenów aplikacji.
   Dziś API nie zwraca żadnych ski passów, więc warto sprawdzić, czy aplikacja nadal je pokazuje.
