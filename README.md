# 🚗 Simple Cars Detector

Aplikacja webowa w [Streamlit](https://streamlit.io/), która wczytuje ortofotomapę w formacie GeoTIFF, wykrywa na niej pojazdy modelem **YOLO11n-obb** i zaznacza je obróconymi ramkami na interaktywnym podglądzie. Dla każdego pojazdu podaje też położenie we współrzędnych układu mapy.

Sprawozdanie z ćwiczeń: budowa aplikacji krok po kroku (etapy 1–4).

## Spis treści

1. [Funkcje](#funkcje)
2. [Uruchomienie](#uruchomienie)
3. [Struktura projektu](#struktura-projektu)
4. [Przebieg ćwiczenia](#przebieg-ćwiczenia)
5. [Wyniki](#wyniki)
6. [Odpowiedzi na pytania](#odpowiedzi-na-pytania)
7. [Wnioski](#wnioski)
8. [Źródło danych](#źródło-danych)

## Funkcje

- wczytywanie plików GeoTIFF (dowolna liczba pasm, także obrazy 16-bitowe i zmiennoprzecinkowe),
- metadane w panelu bocznym: rozmiar, liczba pasm, układ współrzędnych, rozmiar piksela, współrzędne narożników,
- interaktywny podgląd z przybliżaniem kółkiem myszy i przesuwaniem,
- wykrywanie pojazdów (`small vehicle`, `large vehicle`) na zachodzących na siebie kafelkach 1024 × 1024 px,
- suwak progu pewności działający bez ponownego uruchamiania modelu,
- tabela wyników: klasa, pewność, położenie w pikselach i we współrzędnych mapy.

## Uruchomienie

Wymagany Python 3.9 lub nowszy. W terminalu (np. w VS Code), w katalogu projektu:

**Windows (PowerShell)**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
streamlit run app.py
```

Jeśli PowerShell zablokuje aktywację („running scripts is disabled”), wpisz:
`Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`.

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Aplikacja otworzy się pod adresem http://localhost:8501. Przy pierwszym wykrywaniu model `yolo11n-obb.pt` (ok. 6 MB) pobierze się automatycznie.

Instalacja `torch` z indeksu `cpu` jest opcjonalna. Pobiera wersję bez obsługi CUDA, która ma kilkaset MB zamiast ok. 2,5 GB.

## Struktura projektu

```
simple_cars_detector/
├── app.py              ← aplikacja
├── requirements.txt    ← biblioteki
├── .gitignore
└── data/               ← tu umieść ortofotomapę (nie jest w repozytorium)
    └── centrum_10cm.tif
```

Pliku ortofotomapy nie ma w repozytorium. Obraz 8000 × 8000 px RGB to ok. 192 MB, a GitHub odrzuca pliki większe niż 100 MB. Dane można pobrać bezpłatnie z Geoportalu (patrz [Źródło danych](#źródło-danych)).

## Przebieg ćwiczenia

| Etap | Co dodano | Najważniejsze zagadnienia |
|---|---|---|
| 1 | Pusta strona w Streamlit | skrypt wykonywany od nowa przy każdej interakcji |
| 2 | Wczytywanie obrazów i GeoTIFF | `rasterio`, `MemoryFile`, CRS, transformacja afiniczna, `@st.cache_data`, podgląd w Plotly |
| 3 | Model YOLO | `@st.cache_resource`, predykcja, klasy zbioru DOTA, kolejność kanałów BGR |
| 4 | Wykrywanie i zaznaczanie pojazdów | kafelki z zakładką, usuwanie duplikatów, `st.session_state`, próg pewności, współrzędne mapy |

### Etap 1: Streamlit

Najważniejsza cecha Streamlit: przy każdej interakcji (kliknięcie, suwak, wgranie pliku) cały skrypt `app.py` wykonuje się od nowa. Dlatego kosztowne operacje trzeba buforować, a wyniki przechowywać w `st.session_state`.

### Etap 2: obrazy geoprzestrzenne

Plik z `st.file_uploader` jest w pamięci jako bajty, dlatego otwieramy go przez `rasterio.io.MemoryFile`. Oprócz pikseli odczytujemy metadane:

- **CRS**: układ współrzędnych (dla danych testowych EPSG:2180, PL-1992, w metrach),
- **transform**: transformacja afiniczna zamieniająca (kolumna, wiersz) piksela na (x, y) na mapie,
- **res**: rozmiar piksela w terenie.

Obrazy inne niż 8-bitowe są rozciągane do zakresu 0–255 według 2. i 98. percentyla (funkcja `to_uint8`). Do podglądu obraz jest zmniejszany do maks. 3000 px i kompresowany do JPEG, a osie wykresu pozostają w pikselach oryginału. Analiza zawsze działa na pełnej rozdzielczości.

**Zadanie (współrzędne narożników).** W panelu bocznym dodano współrzędne lewego górnego i prawego dolnego narożnika obrazu:

```python
left, top = meta["transform"] * (0, 0)
right, bottom = meta["transform"] * (meta["width"], meta["height"])
```

### Etap 3: model YOLO11n-obb

- **YOLO** wykrywa wszystkie obiekty w jednym przejściu sieci.
- **n (nano)** to najmniejsza wersja, wystarczająco szybka na CPU.
- **obb** (oriented bounding box) zwraca obrócone prostokąty, które lepiej przylegają do samochodów ustawionych pod różnymi kątami.
- Model trenowano na zbiorze **DOTA** (zdjęcia lotnicze i satelitarne, 15 klas). Interesują nas klasy `small vehicle` i `large vehicle`.

Model ładowany jest przez `@st.cache_resource`, czyli raz na cały czas działania aplikacji. Ultralytics oczekuje kanałów w kolejności BGR, więc obraz jest odwracany (`image[..., ::-1]`).

**Obserwacja.** Predykcja na całym obrazie 8000 × 8000 px znajduje tylko kilkadziesiąt obiektów. Model skaluje wejście do `imgsz` (rzędu 640–1024 px), więc samochód o długości ok. 45 px kurczy się do 5–6 px i staje się nierozpoznawalny.

### Etap 4: wykrywanie na kafelkach

- Obraz dzielony jest na kafelki 1024 × 1024 px z krokiem 896 px (zakładka 128 px), więc samochód leżący na granicy kafelków mieści się w całości w co najmniej jednym z nich.
- Każdy kafelek trafia do modelu bez zmniejszania (`imgsz=1024`).
- `agnostic_nms=True` usuwa duplikaty niezależnie od klasy, więc jeden samochód nie wraca jednocześnie jako `small vehicle` i `large vehicle`.
- Duplikaty z zakładek usuwane są regułą środka: pojazd zostaje tylko w tym kafelku, w którego wewnętrznej części (64 px od brzegu) leży środek ramki.
- Wykrycia zbierane są od pewności 0,1. Suwak filtruje gotową listę z `st.session_state` bez ponownego uruchamiania modelu.
- Wszystkie ramki rysowane są jedną serią Plotly (linie przerywane wartością `None`), więc nawet tysiące ramek wyświetlają się płynnie.
- Środek każdej ramki przeliczany jest na współrzędne mapy przez `transform`. Obliczenia idą w `float64`, bo `float32` (ok. 7 cyfr znaczących) nie wystarcza do dokładności centymetrowej w PL-1992.

## Wyniki

Dane testowe: `centrum_10cm.tif`, fragment centrum Opola, 8000 × 8000 px, 3 pasma (uint8), EPSG:2180, piksel 0,10 × 0,10 m.

| Metoda | Próg pewności | Wykryte pojazdy |
|---|---|---|
| Etap 3: cały obraz naraz | 0,25 | kilkadziesiąt (w instrukcji: 50) |
| Etap 4: 81 kafelków 1024 px | 0,25 | **1422** (w instrukcji: 1423) |

Różnica jednego pojazdu względem instrukcji wynika z drobnych różnic numerycznych (wersje `torch` i `ultralytics`, CPU a GPU). Jedna ramka ma pewność bardzo bliską progu 0,25 i w zależności od środowiska wypada tuż nad nim albo tuż pod nim.

Wpływ progu pewności:

- przy niskim progu (0,1) pojawiają się fałszywe wykrycia, np. fragmenty dachów, kontenery, elementy małej architektury,
- przy wysokim progu (0,5 i więcej) znikają pojazdy częściowo zasłonięte lub stojące w cieniu.

<!-- Zrzut ekranu: zapisz go jako docs/screenshot.png i odkomentuj linię poniżej.
![Wykryte pojazdy](docs/screenshot.png)
-->

## Odpowiedzi na pytania

**Jaki obszar obejmuje obraz 8000 px przy pikselu 10 cm? Ile pikseli ma samochód?**
8000 px × 0,1 m = 800 m, czyli obraz obejmuje 800 m × 800 m = 0,64 km². Samochód osobowy o długości ok. 4,5 m ma 4,5 / 0,1 = **ok. 45 px** długości.

**Ile kafelków powstanie dla obrazu 8000 × 8000 px?**
Krok wynosi 1024 − 128 = 896 px. Lewe górne narożniki kafelków to 0, 896, …, 7168, czyli 9 pozycji w każdym kierunku, łącznie **9 × 9 = 81 kafelków**.

**Dlaczego wynik etapu 3 znikał po kliknięciu czegokolwiek?**
Streamlit wykonuje skrypt od nowa, a wynik był zapisany tylko w zmiennej lokalnej. W etapie 4 wyniki trafiają do `st.session_state`, który przetrwa kolejne uruchomienia skryptu w ramach sesji.

**`@st.cache_data` czy `@st.cache_resource`?**
`cache_data` służy do danych (tablice, tabele) i przy każdym wywołaniu zwraca kopię wyniku. `cache_resource` służy do obiektów współdzielonych w jednej instancji, takich jak model czy połączenie z bazą danych.

## Wnioski

1. Model wytrenowany na zdjęciach lotniczych (DOTA) dobrze wykrywa pojazdy na polskich ortofotomapach o rozdzielczości 10 cm bez dodatkowego douczania.
2. Kluczowe znaczenie ma skala: model musi widzieć obiekty w rozdzielczości zbliżonej do tej, na której był trenowany. Podział na kafelki zwiększył liczbę wykryć z kilkudziesięciu do ponad 1400.
3. Zakładka kafelków jest potrzebna, żeby nie gubić pojazdów na granicach. Wymaga jednak usuwania duplikatów.
4. Georeferencja (CRS i transformacja) pozwala przeliczyć wynik z pikseli na rzeczywiste współrzędne, więc wyniki można dalej analizować w GIS.
5. Streamlit pozwala szybko zbudować interfejs, ale wymaga świadomego użycia cache i `session_state`, bo skrypt wykonuje się od nowa przy każdej interakcji.

## Źródło danych

Ortofotomapa: [Geoportal.gov.pl](https://www.geoportal.gov.pl/) (Główny Urząd Geodezji i Kartografii), moduł „Pobierz dane”, warstwa ortofotomapy. Dane są udostępniane bezpłatnie.

Model: [Ultralytics YOLO11](https://docs.ultralytics.com/), wariant `yolo11n-obb` trenowany na zbiorze [DOTA](https://captain-whu.github.io/DOTA/).
