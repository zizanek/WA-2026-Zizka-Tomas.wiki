# Implementace předem definovaný kategorií

## Výběr kategorie ze seznamu (koncepce a návrh)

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

```php
<?php

class Category {
    private $db;

    public function __construct($db) {
        $this->db = $db;
    }

    // Metoda pro získání všech kategorií seřazených podle názvu
    public function getAllCategories() {
        $stmt = $this->db->prepare("SELECT * FROM categories ORDER BY name ASC");
        $stmt->execute();
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }
}
```

### Krok 3: Propojení dat v Kontroleru

Abychom mohli v HTML šabloně formuláře vypsat nabídku kategorií, musíme je nejprve v Kontroleru načíst a předat do View.

Otevřeme `app/controllers/BookController.php` a upravíme metodu `create`, která formulář zobrazuje. Nezapomeneme načíst nový model!

```php
// Zobrazení formuláře pro přidání knihy
    public function create() {
        // Kontrola přihlášení (pokud ji už máte zavedenou)
        if (!isset($_SESSION['user_id'])) {
            $this->addErrorMessage('Pro přidání knihy se musíte nejprve přihlásit.');
            header('Location: ' . BASE_URL . '/index.php?url=auth/login');
            exit;
        }

        // ZMĚNA: Načtení databáze a nového modelu Category
        require_once '../app/models/Database.php';
        require_once '../app/models/Category.php';

        $database = new Database();
        $db = $database->getConnection();

        // ZMĚNA: Získání seznamu kategorií
        $categoryModel = new Category($db);
        $categories = $categoryModel->getAllCategories();

        // V šabloně book_create.php nyní budeme mít k dispozici pole $categories
        require_once '../app/views/books/book_create.php';
    }
```

**Poznámka pro editaci:** Stejnou úpravu musíme provést i v metodě edit(), protože i editační formulář bude potřebovat vykreslit seznam dostupných kategorií. Zde se navíc musí zajistit, aby aktuální kategorie knihy automaticky předvybraná.

### Krok 4: Úprava HTML formuláře (`<select>`)

Nyní se přesuneme do šablony (`app/views/books/book_create.php`).

Najdeme původní textové pole pro kategorii (`<input type="text" name="category"...>`) a nahraďíme ho tagem `<select>`. Pomocí cyklu `foreach` vygenerujeme možnosti (`<option>`) z dat, která nám poslal Kontroler.

```php
<div>
    <label for="category">Kategorie *</label>
    <!-- ZMĚNA: Použití select místo input a iterace přes $categories -->
    <select id="category" name="category" required>
        <option value="">-- Vyberte kategorii --</option>
        
        <?php foreach ($categories as $cat): ?>
            <!-- Do value ukládáme ID kategorie (to se odešle do DB), ale uživateli zobrazíme název -->
            <option value="<?= htmlspecialchars($cat['id']) ?>">
                <?= htmlspecialchars($cat['name']) ?>
            </option>
        <?php endforeach; ?>
        
    </select>
</div>
```

**Specifikum pro editační formulář (`book_edit.php`)**
Ve formuláři pro úpravu knihy musíme zajistit, aby byla aktuální kategorie knihy automaticky předvybraná (tzv. atribut `selected`).

```php
<div>
    <label for="category">Kategorie *</label>
    <select id="category" name="category" required>
        <option value="">-- Vyberte kategorii --</option>
        
        <?php foreach ($categories as $cat): ?>
            <?php 
            // Zkontrolujeme, zda ID aktuálně vykreslované kategorie odpovídá ID kategorie, kterou má kniha uloženou
            $isSelected = ($book['category'] == $cat['id']) ? 'selected' : ''; 
            ?>
            
            <option value="<?= htmlspecialchars($cat['id']) ?>" <?= $isSelected ?>>
                <?= htmlspecialchars($cat['name']) ?>
            </option>
        <?php endforeach; ?>
        
    </select>
</div>
```

### Krok 5: Zpracování dat při ukládání (Metody `store` a `update`)
Protože jsme změnili typ dat, která formulář odesílá (dříve posílal text např. "Beletrie", nyní posílá číslo např. **1**), musíme upravit, jak tato data čteme a validujeme v metodách `store` a `update`.

V `BookController.php` najděme místo, kde načítáme proměnnou `$category `a změňte její přetypování na číslo (**`int`**):

```php
            // ... předchozí kód
            
            $isbn = htmlspecialchars($_POST['isbn'] ?? '');
            
            // 🛡️ ZMĚNA: Kategorie k nám nyní chodí jako číslo (ID z value atributu selectu)
            $category = (int)($_POST['category'] ?? 0);
            
            // ... zbytek kódu
```

Pokud jste parametrům v modelu ponechali datové typy (např. string $category), nezapomeneme je upravit na int $category v metodách `create` a `update` uvnitř `app/models/Book.php`!

---

## Výběr subkategorie ze seznamu

**Tento úkol studenti dokončí samostatně**.

Nyní, když máme úspěšně implementovaný výběr hlavní kategorie z databáze, čeká vás úkol napojit úplně stejným způsobem i **subkategorie**. 

Zásadní rozdíl je zde ale v databázovém návrhu. Subkategorie musí patřit pod konkrétní hlavní kategorii. Proto při tvorbě nové tabulky zavádíme sloupec pro tzv. **cizí klíč (Foreign Key)**, kterým subkategorii jasně přiřadíme k její nadřazené kategorii.

### Krok 1: Příprava databáze (Nápověda)

Pro urychlení práce zde máte připravený SQL příkaz pro vytvoření správné struktury tabulky pro subkategorie. Všimněte si sloupce `category_id`, který tvoří pevnou vazbu na tabulku `categories`.

```sql
CREATE TABLE `subcategories` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `category_id` int(11) NOT NULL,
  `name` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `category_id` (`category_id`),
  CONSTRAINT `fk_subcategories_category` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_czech_ci;

-- Příklad vložení dat (čísla v prvním sloupci si upravte podle reálných ID vašich kategorií v DB)
-- Např. pokud má 'Sci-Fi a Fantasy' ID 2, vložíme k ní tyto subkategorie:
INSERT INTO `subcategories` (`category_id`, `name`) VALUES
(2, 'Sci-Fi'),
(2, 'Fantasy'),
(2, 'Cyberpunk');
``` 

**Důležité:** Nezapomeňte také v hlavní tabulce books změnit váš původní textový sloupec `subcategory` na číselný typu **INT**), naprosto stejně, jako jste to udělali před chvílí u hlavní kategorie!

### Krok 2 a dále (Váš úkol)
Zbytek implementace je plně ve vaší režii. Postupujte analogicky jako u hlavních kategorií. Jako checklist vám poslouží tyto body:!

1. Model: Vytvořte logiku pro načtení subkategorií z databáze (`models/Subcategory.php`).

2. Kontroler: V `BookController.php` načtěte subkategorie a pošlete je do šablon v metodách pro vytvoření a editaci (`create` a `edit`).

3. Pohled (View): Upravte HTML formuláře. Nahraďte textový `<input>` za `<select>` a pomocí PHP cyklu vypište subkategorie jako `<option>`. Nezapomeňte ošetřit logiku pro atribut `selected` v editačním formuláři.

4. Zpracování dat: V metodách `store` a `update` správně zachytávejte nové číselné ID subkategorie a přetypujte jej na integer.