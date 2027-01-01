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
rozmiar: auto          # auto | s32 | s40 | s48 | s64 | s80 | s96 | s128
kolumny: auto          # auto | k2…k6 | k8 | k10 | k12
napis_wariantow: duzy  # duzy | bardzo | maly
# profil: kuchnia      # opcjonalnie: osobne ustawienia dla drugiej karty
```
Ustawienia z ⚙️ są osobne dla użytkownika, dashboardu i typu ekranu (telefon/tablet). Baza produktów jest wspólna dla dashboardów danego użytkownika.

## Licencje
Kod: MIT. Ikony: [Noto Emoji](https://github.com/googlefonts/noto-emoji) (Google).
