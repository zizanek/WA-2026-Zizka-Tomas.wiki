## Implementace přihlašování (Část 4: Autorizace a vlastnictví)

Nyní, když máme fungující přihlašování, musíme vyřešit dvě související záležitosti:
1. **Zabezpečení přístupu:** Zabránit nepřihlášeným uživatelům (hostům) přistupovat k formulářům pro přidání nebo editaci knihy.
2. **Propojení záznamů:** Uložit k nově vytvořené knize ID uživatele, který ji přidal.


### 1. Zabezpečení metod v BookControlleru

V souboru `app/controllers/BookController.php` musíme u metod, které mění data (`create`, `store`, `edit`, `update`, `delete`), zkontrolovat, zda je uživatel přihlášen. Pokud není, přesměrujeme ho na login.

Na začátek metod (např. `create`) přidáme tuto kontrolu:

```php
public function create() {
    // Autorizace: Pokud uživatel není přihlášen, nemá tu co dělat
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
        int $userId // NOVÝ PARAMETR PRO ID UŽIVATELE
    ): bool {
        // Přidali jsme created_by do INSERT i VALUES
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
            ':created_by' => $userId // PŘEDÁNÍ ID DO DATABÁZE
        ]);
    }
```

#### Úprava metody `store` v `BookController.php`

Nyní upravíme metodu `store` v kontroleru.  Musíme zkontrolovat, zda je uživatel přihlášen, získat jeho ID a poslat ho do výše upravené metody v modelu.

```php
public function store() {
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // --- ZDE PŘIDÁME KONTROLU PŘIHLÁŠENÍ ---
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
            
            // ZDE PŘIDÁME $userId jako poslední argument volání metody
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

#### Úprava metody `edit($id)` v `BookController.php`

