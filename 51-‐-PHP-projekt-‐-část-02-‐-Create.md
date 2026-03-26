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




---

### Propojení s formulářem: `app/controllers/BookController.php`

- Kontroler slouží jako prostředník. Pro vytvoření nového záznamu potřebujeme dvě akce: jednu pro zobrazení samotného formuláře a druhou pro zpracování dat, jakmile uživatel formulář odešle.
- Tento soubor se vytváří ve složce `app/controllers/`.

####  Zpracování formuláře a uložení do databáze (`BookController::store`)
- Jakmile je připraven model `Book` a zajištěno připojení k databázi, je možné dokončit metodu `store()` v souboru `app/controllers/BookController.php`.
- V této zjednodušené fázi se metoda zaměřuje na dva hlavní úkoly:
  - 1. Přijmout a vyčistit textová a číselná data z formuláře (ochrana před škodlivým kódem).
  - 2. Vytvořit instanci databáze a modelu, a následně odeslat data k uložení.

*(Poznámka: Zpracování souborů a nahrávání obrázků bude přidáno v pozdější fázi, aktuálně se do databáze ukládá prázdné pole).*


```php
<?php

class BookController {

    // 0. Výchozí metoda pro zobrazení úvodní stránky
    public function index() {
        // V dalších krocích se zde přidá komunikace s Modelem pro získání dat z databáze
        // (např. načtení všech uložených knih)
        
        // Nyní se pouze načte (vloží) připravený soubor s HTML strukturou
        require_once '../app/views/books/books_list.php';
    }

    // 1. Zobrazení formuláře pro přidání nové knihy
    public function create() {
        // Zde se pouze načte (vloží) připravený soubor s HTML formulářem
        require_once '../app/views/books/book_create.php';
    }

    // 2. Zpracování dat odeslaných z formuláře
    public function store() {
        // Kontrola, zda byl formulář odeslán metodou POST
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // 1. Získání a očištění textových dat (ochrana proti XSS)
            $title = htmlspecialchars($_POST['title'] ?? '');
            $author = htmlspecialchars($_POST['author'] ?? '');
            $isbn = htmlspecialchars($_POST['isbn'] ?? '');
            $category = htmlspecialchars($_POST['category'] ?? '');
            $subcategory = htmlspecialchars($_POST['subcategory'] ?? '');
            
            // U číselných hodnot se provádí explicitní přetypování
            $year = (int)($_POST['year'] ?? 0);
            $price = (float)($_POST['price'] ?? 0);
            
            $link = htmlspecialchars($_POST['link'] ?? '');
            $description = htmlspecialchars($_POST['description'] ?? '');

            // Prozatímní zástupce pro obrázky (bude řešeno v budoucnu)
            $uploadedImages = []; 

            // 2. Komunikace s databází a modelem
            require_once '../app/models/Database.php';
            require_once '../app/models/Book.php';

            // Vytvoření připojení k DB
            $database = new Database();
            $db = $database->getConnection();

            // Vytvoření objektu knihy a volání metody pro uložení
            $bookModel = new Book($db);
            $isSaved = $bookModel->create(
                $title, $author, $category, $subcategory, 
                $year, $price, $isbn, $description, $link, $uploadedImages
            );

            // 3. Vyhodnocení výsledku a přesměrování
            if ($isSaved) {
                // Vyvolání zelené notifikace pro úspěšnou akci
                $this->addSuccessMessage('Kniha byla úspěšně uložena do databáze.');
                
                // Přesměrování zpět na hlavní stránku s využitím dynamické BASE_URL
                header('Location: ' . BASE_URL . '/index.php');
                exit;
            } else {
                // Vyvolání červené notifikace pro kritické selhání
                $this->addErrorMessage('Nastala chyba. Nepodařilo se uložit knihu do databáze.');
            }
            
        } else {
            // Pokud je stránka navštívena napřímo bez odeslání dat, zobrazí se žlutá informativní zpráva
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