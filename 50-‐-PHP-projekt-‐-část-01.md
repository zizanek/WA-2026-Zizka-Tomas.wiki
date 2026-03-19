### Struktura projektu:

``` 
/BooksApp
│── /app
│   │── /controllers
│   │   │── BookController.php
│   │   │── CommentController.php
│   │   │── UserController.php
│   │
│   │── /models
│   │   │── Book.php
│   │   │── Comment.php
│   │   │── User.php
│   │   │── Database.php  (PDO připojení)
│   │
│   │── /views
│   │   │── /books
│   │   │   │── books_list.php     (Seznam knih)
│   │   │   │── book_details.php   (Detail knihy a komentáře)
│   │   │   │── book_create.php    (Přidání knihy)
│   │   │
│   │   │── /users
│   │   │   │── login.php          (Přihlášení)
│   │   │   │── register.php       (Registrace)
│
│── /public
│   │── /css
│   │   │── styles.css             (Vlastní CSS, pokud bude potřeba)
│   │── /js
│   │   │── scripts.js             (Případné JavaScriptové funkce)
│   │── /images
│   │── index.php                  (Hlavní router, směruje na kontrolery)
│
│── /config
│   │── config.php                 (Konfigurace připojení k DB)
│
│── /core
│   │── App.php                     (Jednoduchý router)
│   │── Controller.php               (Základní controller)
│   │── Model.php                    (Základní model)
│
│── .htaccess                        (Rewrite pravidla pro URL)
│── composer.json                     (Pokud bys chtěl později něco přidat přes Composer)
│── README.md                         (Popis projektu)
│── database.sql                       (Soubor s exportem struktury DB)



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

