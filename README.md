# Dekoder kodu Morse'a na STM32

Program w C na mikrokontroler **STM32F411** (STM32CubeIDE, HAL). Znaki nadaje się przyciskiem, a odczytana litera lub cyfra pojawia się na kolorowym wyświetlaczu ST7735 (SPI) i w konsoli debuggera.

## Jak to działa

1. Program mierzy czas wciśnięcia przycisku: 1-200 ms to kropka, 201-500 ms to kreska.
2. Drgania styków są filtrowane programowo (50 ms).
3. Po sekundzie ciszy sekwencja jest porównywana z tablicą 36 znaków (A-Z, 0-9).
4. Wynik trafia na ekran i, przez semihosting, do konsoli.

Główna logika: [`dekoder-morsea/Core/Src/main.c`](dekoder-morsea/Core/Src/main.c).

## Czego nas nauczył

Dekoder działał w konsoli, ale ekran pozostawał pusty mimo poprawnego połączenia. Przyczyną był zbyt szybki zegar SPI. Po ustawieniu preskalera na 256 wyświetlacz zaczął działać.

## Podłączenie wyświetlacza

| ST7735 | STM32 |
|---|---|
| DIN | PA7 |
| CLK | PA5 |
| RST | PB12 |
| DC | PB13 |
| CS | PB14 |
| BL | PB15 |

## Uruchomienie

W STM32CubeIDE: *File → Import → Existing Projects into Workspace*, katalog `dekoder-morsea`. Program korzysta z semihostingu, więc uruchamiaj go z podłączonym debuggerem.

## Zawartość

- `dekoder-morsea` - projekt
- `docs/dokumentacja.pdf` - dokumentacja (część progów czasowych różni się od kodu; aktualne są te powyżej)
- `laboratoria` - ćwiczenia i sprawozdania z tego samego przedmiotu

## O projekcie

Dwuosobowy projekt studencki, Politechnika Warszawska. Biblioteki HAL i CMSIS pochodzą od STMicroelectronics i Arm.
