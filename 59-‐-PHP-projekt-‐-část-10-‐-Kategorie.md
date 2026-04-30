## Výběr kategorie ze seznamu (Select)

## Výběr kategorie ze seznamu (Koncepce a Návrh)

Doposud jsme do pole Kategorie (a Podkategorie) mohli napsat jakýkoliv text. To ale vede k obrovskému nepořádku v datech (překlepy, různé zápisy stejné věci) a prakticky to znemožňuje spolehlivé filtrování knih. 

Řešením je omezit vstup na předem definovaný seznam možností (HTML prvek `<select>`). Jak ale takový seznam v aplikaci udržovat? Máme v zásadě dvě možnosti:

### Možnost A: Pevný seznam v kódu (Hardcoding)
Mohli bychom vytvořit pole (např. jako konstantu v modelu `Book`) s výčtem kategorií: `['Sci-Fi', 'Fantasy', 'Román']`. 
* **Výhoda:** Rychlé a jednoduché na implementaci.
* **Nevýhoda:** Pokud bude chtít budoucí administrátor aplikace přidat novou kategorii, musel by zasáhnout přímo do PHP kódu. To je z pohledu správy aplikace nevhodné či dokonce nepřípustné.

### Možnost B: Databázová tabulka (Správná cesta)
Mnohem profesionálnější a flexibilnější přístup je vytvořit pro kategorie a podkategorie **samostatné databázové tabulky**. Tím pádem se z nich stávají plnohodnotná data, která může administrátor přidávat, upravovat nebo mazat přímo přes uživatelské rozhraní, aniž by musel sáhnout do zdrojového kódu. My si zvolíme tuto cestu.

_Poznámka: tento tutoriál bude implementovat pouze hlavní kategorii. Sami si následně implementujte podobný postup pro subkategorii._