# Zakupy Card

Karta Home Assistant do tworzenia listy zakupów szybkimi przyciskami, jak na kasie samoobsługowej.

![Wbudowane ikony](docs/ikony.png)

## Funkcje
- kategorie lub wszystkie produkty naraz, 4 wyglądy
- warianty, ilość sztuk i opis
- edytor produktów i kategorii z własnymi ikonami (⚙️ i ✏️ na karcie)

## Wymagania
Dowolna lista `todo.` z dodawaniem, usuwaniem i edycją pozycji (np. **Local To-do**). Listę wybierasz na karcie; `entity` w konfiguracji to lista domyślna.

Szczegóły trafiają do nazwy: `Mleko (migdałowe, 2 szt., producent)`.

## Instalacja (HACS)
1. HACS → ⋮ → Niestandardowe repozytoria.
2. Wklej adres tego repozytorium, typ **Dashboard**.
3. Pobierz **Zakupy Card** i odśwież przeglądarkę.

Instalacja ręczna: skopiuj `zakupy-card.js` do `/config/www/` i dodaj zasób `/local/zakupy-card.js` (moduł JavaScript).

## Konfiguracja
```yaml
type: custom:zakupy-card
entity: todo.shopping_list
wyglad: kafelki      # kafelki | kasa | kompakt | lista
widok: kategorie     # kategorie | wszystko
tryb: strzalka       # strzalka | panel | szybki
warianty: tak        # tak | nie
opis: tak            # tak | nie
```
Produkty są zapisywane osobno dla każdego użytkownika Home Assistant. Opcje wybrane w ⚙️ pamięta przeglądarka.

## Licencje
Kod: MIT. Ikony: [Noto Emoji](https://github.com/googlefonts/noto-emoji) (Google).
