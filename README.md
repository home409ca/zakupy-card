# Zakupy Card

Karta Home Assistant do tworzenia listy zakupów szybkimi przyciskami, jak na kasie samoobsługowej.

![Wbudowane ikony](docs/ikony.png)

## Funkcje
- wszystkie produkty (układ ciągły lub w grupach) albo najpierw kategorie, 4 wyglądy
- warianty i ilość bezpośrednio pod produktem, opis przez „✎ opis”
- „Dodaj produkt” w każdej kategorii (produkt zostaje w bazie), kategorie „Wpisane ręcznie” i „Inne”
- opcjonalny koszyk; ⚙️: lista, ustawienia i edycja produktów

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
wyglad: kafelki        # kafelki | kasa | kompakt | lista
widok: wszystko        # wszystko | kategorie
uklad: ciagly          # ciagly | grupy
warianty: tak          # tak | nie
pokaz_ilosc: tak       # tak | nie
podsumowanie: nie      # tak | nie
```
Ustawienia z ⚙️ (w tym wybraną listę) i produkty Home Assistant zapisuje osobno dla każdego użytkownika.

## Licencje
Kod: MIT. Ikony: [Noto Emoji](https://github.com/googlefonts/noto-emoji) (Google).
