# Pomiar charakterystyki Prądowo-Napięciowej diody Zenera 

Aplikacja desktopowa napisana w środowisku NI LabVIEW, służąca do automatycznego pomiaru charakterystyki prądowo-napięciowej diody Zenera (BZP6V8) w obszarze Zenera. Program został zrealizowany w oparciu o wzorzec projektowy **maszyny stanów** (*State Machine*) i steruje zestawem trzech przyrządów laboratoryjnych.

## Główne funkcje i założenia
- **Konfiguracja parametrów diody:** deklaracja napięcia Zenera ($U_{zener}$) oraz dopuszczalnej mocy obciążenia ($P_{max}$).
- **Zakres pomiaru:** możliwość ustawienia maksymalnej liczby punktów pomiarowych charakterystyki.
- **Bezpieczne zakończenie serii:** automatyczne wykonywanie pomiarów aż do osiągnięcia maksymalnego prądu diody.
- **Podgląd na żywo:** bieżąca prezentacja zbieranych danych oraz graficzna wizualizacja uzyskanej charakterystyki.
- **Kontrola działania:** możliwość zatrzymania samych pomiarów lub całego programu w dowolnym momencie.
- **Architektura:** podział logiki sterowania na maszynę stanów z osobnymi podprogramami (`subVI`) dla każdego urządzenia.

## Układ pomiarowy i komunikacja

Układ testowy składa się z zasilacza **BM 572** (źródło `A`), rezystora szeregowego **137 Ω**, badanej diody Zenera **BZP6V8** włączonej w kierunku zaporowym, komutatora **I201** oraz multimetru cyfrowego **HP 34401A**. Kanał `3` komutatora dołączony jest przed rezystorem (`+` zasilacza), a kanał `4` za rezystorem (na diodzie), co pozwala mierzyć napięcia na potrzeby wyznaczania charakterystyki I-V.

| Urządzenie | Rola w układzie | Komendy sterujące |
| :--- | :--- | :--- |
| **BM 572** | Zasilacz (kanał A) | `A+XX.XX>` lub `B+XX.XX>` (`XX.XX` — liczba zmiennoprzecinkowa z kropką) |
| **I201** | Komutator (kanały 3 i 4) | `X0Y3H0`, `X0Y4H0`; wyłączenie przełącznika: `H8` |
| **HP 34401A** | Multimetr cyfrowy (DVM) | `MEAS:VOLT:DC?` |

## Panel przedni (Front Panel)

![Front Panel](docs/images/FrontPanel.png)

## Struktura projektu

- `src/main_projekt_v2.vi` — główny program realizujący logikę maszyny stanów.
- `src/stany_do_projektu.ctl` — definicja stanów.
- `src/zasilacz.vi` — podprogram (`subVI`) do obsługi zasilacza BM 572.
- `src/komutator.vi` — podprogram (`subVI`) do sterowania komutatorem I201.
- `src/multimetr.vi` — podprogram (`subVI`) do odczytu pomiarów z multimetru HP 34401A.
- `docs/images/FrontPanel.png` — zrzut ekranu panelu przedniego aplikacji.

## Wymagania i uruchomienie
- Środowisko **NI LabVIEW 2026 Q3**.
- Wszystkie pliki `.vi` oraz `.ctl` muszą znajdować się razem w folderze `src/` (bez zmian nazw), aby zachować poprawne powiązania między głównym programem a podprogramami.
- Do wykonania rzeczywistego pomiaru wymagane jest podłączenie przyrządów `BM 572`, `I201` i `HP 34401A`.
