## Implementace přihlašování (Část 4: Autorizace a vlastnictví)

Nyní, když máme fungující přihlašování, musíme vyřešit dvě související záležitosti:
1. **Zabezpečení přístupu:** Zabránit nepřihlášeným uživatelům (hostům) přistupovat k formulářům pro přidání nebo editaci knihy.
2. **Propojení záznamů:** Uložit k nově vytvořené knize ID uživatele, který ji přidal.


### 1. Zabezpečení metod v BookControlleru

V souboru `app/controllers/BookController.php` musíme u metod, které mění data (`create`, `store`, `edit`, `update`, `delete`), zkontrolovat, zda je uživatel přihlášen. Pokud není, přesměrujeme ho na login.

Na začátek metod (např. `create`) přidáme tuto kontrolu:

```php
public function create() {
    // !!! ZMĚNA: Autorizace: Pokud uživatel není přihlášen, nemá tu co dělat
    if (!isset($_SESSION['user_id'])) {
        $this->addErrorMessage('Pro přidání knihy se musíte nejprve přihlásit.');
        header('Location: ' . BASE_URL . '/index.php?url=auth/login');
        exit;
    }
    
    require_once '../app/views/books/book_create.php';
}
```
### 2. Ukládání autora (created_by)

Abychom v databázi evidovali, kdo knihu vložil, musíme ID přihlášeného uživatele předat z kontroleru (ze Session) až do modelu, který provádí SQL dotaz. 
Do databáze se předá ID aktuálně přihlášeného uživatele a zapíše se do připraveného sloupce `created_by`.

#### Úprava metody `create` v modelu `Book.php`

Nejprve upravíme metodu `create` v modelu tak, aby přijímala jeden parametr navíc (`$userId`) a ukládala ho do sloupce `created_by`.

**V modelu `app/models/Book.php` upravíme naši metodu `create`:**

```php
    public function create(
        string $title,
        string $author,
        string $category,
        string $subcategory,
        int $year,
        float $price,
        string $isbn,
        string $description,
        string $link,
        array $images,
        int $userId // !!! ZMĚNA: NOVÝ PARAMETR PRO ID UŽIVATELE
    ): bool {
        // !!! ZMĚNA: Přidali jsme created_by do INSERT i VALUES
        $sql = "INSERT INTO books (title, author, category, subcategory, year, price, isbn, description, link, images, created_by)
                VALUES (:title, :author, :category, :subcategory, :year, :price, :isbn, :description, :link, :images, :created_by)";
        
        $stmt = $this->db->prepare($sql);

        return $stmt->execute([
            ':title' => $title,
            ':author' => $author,
            ':category' => $category,
            ':subcategory' => $subcategory ?: null,
            ':year' => $year,
            ':price' => $price,
            ':isbn' => $isbn,
            ':description' => $description,
            ':link' => $link,
            ':images' => json_encode($images),
            ':created_by' => $userId // !!! ZMĚNA: Předání ID do databáze
        ]);
    }
```

#### Úprava metody `store` v kontroleru `BookController.php`

Nyní upravíme metodu `store` v kontroleru.  Musíme zkontrolovat, zda je uživatel přihlášen, získat jeho ID a poslat ho do výše upravené metody v modelu.

```php
public function store() {
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // !!! ZMĚNA: ZDE PŘIDÁME KONTROLU PŘIHLÁŠENÍ ---
            if (!isset($_SESSION['user_id'])) {
                $this->addErrorMessage('Pro uložení knihy musíte být přihlášeni.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/login');
                exit;
            }
            $userId = $_SESSION['user_id'];
            // ---------------------------------------

            // 1. Získání a očištění textových dat
            $title = htmlspecialchars($_POST['title'] ?? '');
            $author = htmlspecialchars($_POST['author'] ?? '');
            $isbn = htmlspecialchars($_POST['isbn'] ?? '');
            $category = htmlspecialchars($_POST['category'] ?? '');
            $subcategory = htmlspecialchars($_POST['subcategory'] ?? '');
            $year = (int)($_POST['year'] ?? 0);
            $price = (float)($_POST['price'] ?? 0);
            $link = htmlspecialchars($_POST['link'] ?? '');
            $description = htmlspecialchars($_POST['description'] ?? '');

            // Zpracování nahraných souborů
            $uploadedImages = $this->processImageUploads();

            // 2. Komunikace s databází a modelem
            require_once '../app/models/Database.php';
            require_once '../app/models/Book.php';

            $database = new Database();
            $db = $database->getConnection();

            $bookModel = new Book($db);
            
            // !!! ZMĚNA: ZDE PŘIDÁME $userId jako poslední argument volání metody
            $isSaved = $bookModel->create(
                $title, $author, $category, $subcategory, 
                $year, $price, $isbn, $description, $link, $uploadedImages,
                $userId // PŘEDÁVÁME ID UŽIVATELE
            );

            // 3. Vyhodnocení výsledku a přesměrování
            if ($isSaved) {
                $this->addSuccessMessage('Kniha byla úspěšně uložena.');
                header('Location: ' . BASE_URL . '/index.php');
                exit;
            } else {
                $this->addErrorMessage('Nepodařilo se uložit knihu do databáze.');
            }
            
        } else {
            $this->addNoticeMessage('Pro přidání knihy je nutné odeslat formulář.');
        }
    }
```

Tímto jsme zajistili, že:
1. Pokud by někdo zkusil poslat data na tuhle adresu "napřímo" (třeba přes Postmana nebo upravený formulář) bez přihlášení, server ho zastaví (červená zpráva).
2. Každá nová kniha bude mít v databázi nesmazatelný podpis svého autora.

### 3. Kontrola vlastnictví při editaci a mazání

Vrcholem autorizace je pravidlo: "Svou knihu si můžeme upravit, cizí knihu jen prohlížet."

V předchozím kroku jsme zajistili, že se u každé knihy ukládá její autor (`created_by`). Nyní tuto informaci využijeme k tomu, abychom omezili práva na úpravu a mazání pouze pro majitele daného záznamu.

#### Úprava metody `edit($id)` v kontroleru `BookController.php`

Tato metoda se stará o zobrazení formuláře pro editaci. Musíme v ní ověřit, zda je uživatel přihlášen a zda mu kniha patří.

```php
    // 4. Zobrazení formuláře pro úpravu existující knihy
    public function edit($id = null) {
        // !!! ZMĚNA: Kontrola, zda je uživatel přihlášen. 
        // Pokud není, nepustíme ho ani k načítání dat z DB.
        if (!isset($_SESSION['user_id'])) {
            $this->addErrorMessage('Pro úpravu knihy se musíte nejprve přihlásit.');
            header('Location: ' . BASE_URL . '/index.php?url=auth/login');
            exit;
        }
        
        
        // Kontrola, zda bylo v URL vůbec předáno nějaké ID
        if (!$id) {
            // Vyvolání červené notifikace pro kritickou chybu
            $this->addErrorMessage('Nebylo zadáno ID knihy k úpravě.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // Načtení potřebných tříd a spojení s databází
        require_once '../app/models/Database.php';
        require_once '../app/models/Book.php';

        $database = new Database();
        $db = $database->getConnection();

        // Získání dat o konkrétní knize
        $bookModel = new Book($db);
        $book = $bookModel->getById($id); // Proměnná $book nyní obsahuje asociativní pole dat

        // Bezpečnostní kontrola: Zda kniha s daným ID vůbec existuje
        if (!$book) {
            // Pokud knihu někdo mezitím smazal, nebo uživatel zadal do URL neexistující ID
            $this->addErrorMessage('Požadovaná kniha nebyla v databázi nalezena.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // !!! ZMĚNA: Kontrola vlastnictví (Autorizace).
        // Ověříme, zda ID přihlášeného uživatele odpovídá ID autora uloženého u knihy.
        if ($book['created_by'] !== $_SESSION['user_id']) {
            $this->addErrorMessage('Nemáte oprávnění upravovat tuto knihu, protože nejste jejím autorem.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // Pokud je vše v pořádku, načte se připravený soubor s HTML formulářem pro úpravy.
        // Šablona bude mít automaticky přístup k proměnné $book.
        require_once '../app/views/books/book_edit.php';
    }
```

