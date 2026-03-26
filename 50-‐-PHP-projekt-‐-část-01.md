## Struktura projektu:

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

## Routování (Routing)

## Proč vůbec řešit routování (směrování)?

V úplných začátcích tvorby webů se často používá přístup, kdy každá stránka odpovídá jednomu konkrétnímu fyzickému souboru. Pro seznam knih se vytvoří `knihy.php`, pro přidání knihy `pridat.php` a uživatelé k nim přistupují napřímo (např. `mujweb.cz/pridat.php`). 

S rostoucí aplikací se ale tento přístup stává nepřehledným a hůře udržovatelným. Moderní webové aplikace proto využívají **Routování** (neboli směrování) ve spojení s návrhovým vzorem MVC (Model-View-Controller).

### Jaký je v tom rozdíl?

Místo toho, aby uživatel otevíral konkrétní soubory, posílají se **veškeré požadavky na jediné místo** – do hlavního souboru `index.php` (takzvaný Front Controller). Tento soubor (za pomoci Routeru) následně zkontroluje zadanou URL adresu a podle ní se sám rozhodne, jaký kus kódu se má reálně spustit.

### Hlavní výhody routování:

* **Čisté a přehledné URL adresy:** Místo odkazů s parametry typu `index.php?sekce=knihy&akce=pridat` lze používat srozumitelné adresy typu `/book/create`. To je přívětivější pro uživatele i pro internetové vyhledávače (SEO).
* **Jedno centrální vstupní místo:** Vzhledem k tomu, že každý požadavek prochází přes `index.php`, lze snadno na jednom jediném místě vyřešit startování *sessions*, připojení k databázi nebo kontrolu zabezpečení (např. plošné ověření, zda je uživatel vůbec přihlášený).
* **Zvýšená bezpečnost:** Fyzické soubory s logikou aplikace (kontrolery, modely, přístupové údaje k databázi) leží v bezpečí, odděleně od veřejné části webu. Uživatel s nimi vůbec nepřijde do přímého styku.
* **Oddělení logiky od vzhledu:** Kód je mnohem lépe strukturovaný a je snazší se v něm vyznat. 

### Jak to funguje v praxi (princip recepce)

Lze si to představit jako práci recepčního ve velké administrativní budově:
1.  **Požadavek:** Z prohlížeče dorazí dotaz: *„Chci otevřít formulář pro novou knihu na adrese `/book/create`.“*
2.  **Zachycení:** Skrytá pravidla (soubor `.htaccess`) tento požadavek zachytí a nasměrují k hlavnímu vstupu budovy – do souboru `index.php`.
3.  **Recepce:** Zde úřaduje **Router** (naše třída `App.php`). Ten se podívá na požadovanou adresu.
4.  **Rozhodnutí:** Router si URL přečte a odvodí z ní pravidlo: *„První slovo 'book' znamená, že musím zavolat oddělení `BookController`. Druhé slovo 'create' znamená, že se tam má spustit proces `create()`.“*
5.  **Vykonání:** Spustí se příslušná metoda v kontroleru, která následně zařídí zobrazení HTML formuláře.

---

### `.htaccess`
```apache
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
```apache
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


---



### Základní Router (`/core/App.php`)
#### Proč nestačí jen `index.php` a tvoří se třída `App`?

Nabízí se otázka, proč veškerou logiku pro rozsekání URL adresy a volání kontrolerů nenapsat rovnou do hlavního souboru `index.php`. Důvodem je základní programátorské pravidlo zvané **Single Responsibility** (jedna zodpovědnost pro každý soubor/třídu):

* **`index.php` (Startér):** Jeho úkolem je pouze "nastartovat" aplikaci. Zapíná zobrazování chyb, startuje *sessions* (přihlášení uživatele), načítá konfigurační soubory a na samém konci pouze řekne: *"Aplikace, spusť se."* Zůstává tak velmi krátký a přehledný.
* **`core/App.php` (Mozek routování):** Jeho jediným úkolem je vzít URL adresu, pochopit ji a zavolat správný kód. Jde o samostatný nástroj (třídu), který se soustředí čistě na směrování (routing). 

Kdyby se vše psalo do `index.php`, vznikl by z něj obrovský a nepřehledný soubor, ve kterém by se míchalo nastavování serveru s logikou aplikace. Oddělením do `App.php` se udržuje čistá a profesionální struktura.

Tento soubor je umístěn ve složce `core/` a obsahuje logiku, která z URL adresy `kontroler/metoda/parametr` vybere správný soubor a spustí ho.

```php
<?php

class App {
    // Výchozí nastavení, pokud uživatel přijde na hlavní stránku bez parametrů v URL
    protected $controller = 'BookController';
    protected $method = 'index'; // Výchozí metoda typicky zobrazuje seznam (např. seznam knih)
    protected $params = [];

    public function __construct() {
        // Získání a rozsekání URL adresy na jednotlivá slova
        $url = $this->parseUrl();

        // 1. KONTROLER: Existuje pro první část URL příslušný soubor?
        // Příklad: Pokud je URL "book/create", hledá se "BookController.php"
        if (isset($url[0]) && file_exists('../app/controllers/' . ucfirst($url[0]) . 'Controller.php')) {
            $this->controller = ucfirst($url[0]) . 'Controller';
            unset($url[0]); // Odstranění použité části z pole
        }

        // Načtení souboru s kontrolerem a vytvoření jeho instance (objektu)
        require_once '../app/controllers/' . $this->controller . '.php';
        $this->controller = new $this->controller;

        // 2. METODA: Existuje pro druhou část URL funkce uvnitř kontroleru?
        // Příklad: Pokud je URL "book/create", hledá se funkce "create()" uvnitř BookControlleru
        if (isset($url[1])) {
            if (method_exists($this->controller, $url[1])) {
                $this->method = $url[1];
                unset($url[1]); // Odstranění použité části z pole
            }
        }

        // 3. PARAMETRY: Vše, co v URL zbylo, se bere jako parametry (např. ID knihy)
        $this->params = $url ? array_values($url) : [];

        // FINÁLE: Spuštění vybrané metody ve vybraném kontroleru a předání parametrů
        call_user_func_array([$this->controller, $this->method], $this->params);
    }

    // Pomocná metoda pro bezpečné rozsekání URL adresy
    public function parseUrl() {
        if (isset($_GET['url'])) {
            // Odstraní lomítko na konci, vyčistí nebezpečné znaky a rozdělí text podle lomítek do pole
            return explode('/', filter_var(rtrim($_GET['url'], '/'), FILTER_SANITIZE_URL));
        }
        return [];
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