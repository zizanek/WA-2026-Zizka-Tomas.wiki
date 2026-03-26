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

### `.htaccess`
```
<IfModule mod_rewrite.c>
    RewriteEngine On
    
    # Přesměruje prázdný požadavek (např. localhost/BooksAppSkA/) do složky public/
    RewriteRule ^$ public/ [L]
    
    # Všechny ostatní požadavky (např. localhost/BooksAppSkA/book/create) přesměruje do public/...
    RewriteRule (.*) public/$1 [L]
</IfModule>
```

---

### `/public/.htaccess` Aplikační `.htaccess` (uvnitř složky `/public`)
```
<IfModule mod_rewrite.c>
    RewriteEngine On
    
    # Pokud soubor (např. obrázek, css) nebo složka fyzicky existuje, nic se nebude přesměrovávat
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    
    # Všechno ostatní se vezme a pošle do index.php do parametru "url"
    RewriteRule ^(.*)$ index.php?url=$1 [QSA,L]
</IfModule>
```


---



### `public/index.php`

Toto je hlavní vstupní bod celé aplikace. Slouží vlastně jen k nastavení prostředí a nastartování routeru.

Tento soubor představuje takzvaný Front Controller – hlavní vstupní bod aplikace. Veškeré požadavky přesměrované pomocí .htaccess končí právě zde, odkud se následně spouští samotný router.

```php
<?php

// Pro účely výuky a ladění na lokálním serveru (např. XAMPP) 
// je vhodné zapnout kompletní zobrazování chyb.
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

// Načtení třídy routeru, která se postará o zpracování URL
require_once '../core/App.php';

// Inicializace aplikace a spuštění procesu routování
$app = new App();
```

---