---
### blok pro načtení souboru do formuláře
```html
<div>
                        <label class="block text-sm font-medium text-gray-700 mb-2">Obrázky (můžete nahrát více)</label>
                        <label class="flex flex-col items-center justify-center w-full p-6 border-2 border-dashed border-gray-300 rounded-2xl cursor-pointer hover:border-indigo-500 hover:bg-indigo-50 transition">
                            <span class="text-gray-600 font-medium">Klikni pro výběr souborů</span>
                            <span class="text-sm text-gray-400 mt-1">JPG / PNG / WebP – více souborů najednou</span>
                            <input type="file" id="images" name="images[]" multiple accept="image/*" class="hidden">
                        </label>
                    </div>
```

---

### Tabulka pro knihy

```sql
CREATE TABLE books (
    id INT AUTO_INCREMENT PRIMARY KEY,

    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    category VARCHAR(100) DEFAULT NULL,
    subcategory VARCHAR(100) DEFAULT NULL,
    year INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    description TEXT,
    link VARCHAR(255),
    images JSON DEFAULT NULL,

    created_by INT NULL,
    updated_by INT NULL,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```


---

### `models/Database.php`
```php
<?php

class Database {
    private $host = "localhost";
    private $db_name = "wa_2026_tz_01";
    private $username = "root";
    private $password = "";
    public $conn;

    public function getConnection() {
        
        // Odpojí připojení k databázi tím, že změní proměnnou $this->conn na null.
        // Ukončí existující PDO objekt, což může být užitečné pro správu paměti.
        $this->conn = null;
        
        try {
            
            // PDO (PHP Data Objects) – Bezpečné a univerzální připojení k databázi
            // PDO je rozhraní pro práci s databázemi v PHP.
            $this->conn = new PDO("mysql:host=" . $this->host . ";dbname=" . $this->db_name, $this->username, $this->password);
            
            $this->conn->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
            
            // Výpis informace o úspěšném připojení (pro testování)
            echo "Připojení k databázi bylo úspěšné!<br>";
            
        } catch (PDOException $exception) {
            echo "Chyba připojení: " . $exception->getMessage();
        }
        return $this->conn;
    }
}

// Pro otestování připojení stačí tento soubor spustit
// Můžete tento kód zakomentovat po ověření
//$database = new Database();

// na objektu uloženém v proměnné $database zavoláme metodu getConnection()
//$database->getConnection();

```

---

### `models/Book.php`
```php

```

---

### `controllers/BookController.php`
```php
<?php
require_once '../models/Database.php';
require_once '../models/Book.php';

class BookController {
    private $db;
    private $bookModel;

    public function __construct() {
        $database = new Database();
        $this->db = $database->getConnection();
        $this->bookModel = new Book($this->db);
    }

    public function createBook() {
        if ($_SERVER["REQUEST_METHOD"] == "POST") {
            $title = htmlspecialchars($_POST['title']);
            $author = htmlspecialchars($_POST['author']);
            $category = htmlspecialchars($_POST['category']);
            $subcategory = !empty($_POST['subcategory']) ? htmlspecialchars($_POST['subcategory']) : null;
            $year = intval($_POST['year']);
            $price = floatval($_POST['price']);
            $isbn = htmlspecialchars($_POST['isbn']);
            $description = htmlspecialchars($_POST['description']);
            $link = htmlspecialchars($_POST['link']);

            // Zpracování nahraných obrázků
            $imagePaths = [];
            if (!empty($_FILES['images']['name'][0])) {
                $uploadDir = '../public/images/';
                foreach ($_FILES['images']['tmp_name'] as $key => $tmp_name) {
                    $filename = basename($_FILES['images']['name'][$key]);
                    $targetPath = $uploadDir . $filename;

                    if (move_uploaded_file($tmp_name, $targetPath)) {
                        $imagePaths[] = '/public/images/' . $filename; // Relativní cesta
                    }
                }
            }

            // Uložení knihy do DB
            // if ($this->bookModel->create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $imagePaths)) {
            //     header("Location: /public/books_list.php");
            //     exit();
            // } else {
            //     echo "Chyba při ukládání knihy.";
            // }

            // Uložení knihy do DB - dočasné řešení, než budeme mít výpis knih
            if ($this->bookModel->create($title, $author, $category, $subcategory, $year, $price, $isbn, $description, $link, $imagePaths)) {
                header("Location: ../views/books/book_create.php");
                exit();
            } else {
                echo "Chyba při ukládání knihy.";
            }
        }
    }
}

// Volání metody při odeslání formuláře
$controller = new BookController();
$controller->createBook();
```


---

### Propojení s formulářem: `app/controllers/BookController.php`

- Kontroler slouží jako prostředník. Pro vytvoření nového záznamu potřebujeme dvě akce: jednu pro zobrazení samotného formuláře a druhou pro zpracování dat, jakmile uživatel formulář odešle.
- Tento soubor se vytváří ve složce `app/controllers/`.


 
```php
<?php

class BookController {

    // 1. Zobrazení formuláře pro přidání nové knihy
    public function create() {
        // Zde se pouze načte (vloží) připravený soubor s HTML formulářem
        require_once '../app/views/books/book_create.php';
    }

    // 2. Zpracování dat odeslaných z formuláře
    public function store() {
        // Nejdříve je nutné ověřit, zda data skutečně přišla odesláním formuláře (metoda POST)
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // Získání a základní očištění odeslaných dat (ochrana proti XSS útokům)
            $title = htmlspecialchars($_POST['title'] ?? '');
            $author = htmlspecialchars($_POST['author'] ?? '');
            // ... (zde by se načetla a zkontrolovala i další políčka z formuláře) ...

            // Zde by v reálné aplikaci proběhlo volání Modelu pro uložení do databáze
            // Například: $isSaved = Book::create($title, $author, ...);
            
            // Pro tuto ukázku budeme simulovat, že se uložení povedlo
            $isSaved = true; 

            if ($isSaved) {
                // Vyvolání zelené notifikace pro úspěšné akce
                $this->addSuccessMessage('Kniha byla úspěšně uložena do databáze.');
                
                // Po úspěšném uložení následuje přesměrování (např. zpět na úvodní stránku)
                header('Location: /BooksAppSkA/public/');
                exit;
            } else {
                // Vyvolání červené notifikace pro kritické chyby, pokud uložení selže
                $this->addErrorMessage('Nastala chyba. Nepodařilo se uložit knihu do databáze.');
            }
        } else {
            // Pokud by někdo zkusil přistoupit na URL /book/store napřímo bez odeslání formuláře
            // Vyvolání žluté notifikace pro informativní zprávy
            $this->addNoticeMessage('Pro přidání knihy je nutné odeslat formulář.');
        }
    }

    // --- Pomocné metody pro systém notifikací ---
    // (V reálném projektu by tyto metody ideálně ležely v hlavní nadřazené třídě Controller)

    protected function addSuccessMessage($message) {
        // Zde by byla logika pro uložení zelené zprávy o úspěchu (např. do $_SESSION)
    }

    protected function addNoticeMessage($message) {
        // Zde by byla logika pro uložení žluté informativní zprávy (např. do $_SESSION)
    }

    protected function addErrorMessage($message) {
        // Zde by byla logika pro uložení červené chybové zprávy (např. do $_SESSION)
    }
}
```
---
## Jak ověřit, že routování správně funguje?

Než se přistoupí k tvorbě modelu a reálnému ukládání do databáze, je klíčové si potvrdit, že aktuální mechanismus pro směrování (routing) a propojení s kontrolerem pracuje bez chyb.

Ověření lze provést ve dvou navazujících krocích přímo ve webovém prohlížeči.

### Krok 1: Test zobrazení formuláře (metoda `create`)

1. Spustí se webový prohlížeč.
2. Do adresního řádku se zadá adresa: `http://localhost/BooksAppSkA/book/create` *(Název složky `BooksAppSkA` je případně nutné upravit podle reálného pojmenování projektu v XAMPPu)*.
3. **Očekávaný výsledek:** Na obrazovce se musí zobrazit HTML formulář pro přidání knihy (načtený ze souboru `app/views/books/book_create.php`). 
4. **Co to znamená:** Pokud se formulář v pořádku načte, je to důkaz, že oba `.htaccess` soubory správně přesměrovávají provoz, `index.php` úspěšně startuje aplikaci, `App.php` správně rozsekal URL adresu a `BookController.php` úspěšně spustil metodu `create()`.

### Krok 2: Test odeslání dat (metoda `store`)

1. Ve zobrazeném formuláři se vyplní libovolná cvičná data (například název knihy a jméno autora).
2. Klikne se na tlačítko pro odeslání formuláře (uložení knihy).
3. **Očekávaný výsledek:** Prohlížeč data odešle na adresu `/book/store` (jak bylo nastaveno v atributu `action` u formuláře). Kontroler `BookController.php` požadavek zachytí ve své metodě `store()`.
4. V adresním řádku prohlížeče by se následně měla objevit adresa `http://localhost/BooksAppSkA/public/` (nebo zkráceně `http://localhost/BooksAppSkA/`). 
5. **Důležitá poznámka:** Jelikož zatím neexistuje metoda `index()` pro zobrazení hlavní stránky (seznamu knih), může po tomto přesměrování vyskočit chybová hláška o neexistující metodě nebo se zobrazí zcela prázdná stránka. To je v této fázi vývoje naprosto v pořádku. Hlavním indikátorem úspěšného testu je samotná změna URL adresy po odeslání formuláře.

---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```


---

### `cesta k souboru`
```php

```

---

### `cesta k souboru`
```php

```