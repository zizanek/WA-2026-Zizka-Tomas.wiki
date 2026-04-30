# Implementace předem definovaný kategorií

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

---

---

## Implementace kategorií přes Databázi

Naše aplikace rozlišuje `category` (např. Beletrie) a `subcategory` (např. Detektivka). To naznačuje, že podkategorie by měla být ideálně vázána na konkrétní hlavní kategorii (abychom v "Odborné literatuře" nenabízeli podkategorii "Fantasy").

Pro dnešní cvičení to ale udržíme jednoduché: vytvoříme jednu tabulku pro Hlavní kategorie a knihy na ni napojíme.

### Krok 1: Vytvoření tabulky a vazby (Úprava v DB)

Potřebujeme novou tabulku `categories`.

```sql
CREATE TABLE `categories` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_czech_ci;

-- Vložíme si nějaká základní data
INSERT INTO `categories` (`name`) VALUES
('Beletrie'),
('Sci-Fi a Fantasy'),
('Detektivky a Thrillery'),
('Odborná literatura'),
('Pro děti a mládež');
```

Nyní musíme upravit naši tabulku `books`. Už v ní nebudeme ukládat název kategorie jako text, ale budeme ukládat pouze číselné `ID kategorie` jako cizí klíč (Foreign Key).

1. Otevřete si phpMyAdmin nebo jiný nástroj pro správu DB.
2. Upravte strukturu tabulky `books`. Změňte sloupec `category` tak, aby to bylo číslo (**INT**). 

### Krok 2: Získání kategorií v Modelu
Abychom mohli formuláři předat seznam kategorií pro výběr, potřebujeme je načíst z databáze.

Vytvoříme si nový model `Category.php` (nebo můžeme pro zjednodušení přidat metodu do stávajícího `Book.php`, i když z pohledu čistoty architektury je samostatný model lepší).

**`app/models/Category.php`**
