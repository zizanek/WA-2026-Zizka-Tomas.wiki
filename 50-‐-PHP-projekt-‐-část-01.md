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

### Proč vůbec řešit routování (směrování)?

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

**!!! Toto zatím nebudeme aplikovat**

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

**!!! Toto zatím nebudeme aplikovat**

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

### Vytvoření základního kontroleru: `BookController.php`
- Aby bylo možné otestovat, že směrování (routing) funguje správně, je potřeba vytvořit první kontroler. Ten se postará o zobrazení hlavní stránky (v našem případě seznamu knih, navigaci, ...).
- Tento soubor se vytvoří ve složce `app/controllers/` pod názvem `BookController.php`.
- Zpočátku bude obsahovat pouze jedinou metodu `index()`. Tu náš router (`App.php`) volá jako výchozí v případě, že uživatel v URL adrese nespecifikuje žádnou konkrétní akci (tedy přistoupí přímo na základní adresu aplikace).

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
}
```

---

### Vytvoření pohledu `books_list.php`
- Vytvoříme nový soubor app/views/books/books_list.php.
- Tento soubor bude obsahovat základní kostru stránky, navigační menu a připravené místo pro budoucí výpis knih.

_(Poznámka pro vývoj na localhostu bez `.htaccess`: Odkazy v navigaci aktuálně směřují přímo na `index.php` s parametrem `url`)._

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script> -->
    <title>Knihovna - Seznam knih</title>
</head>
<body>
    <header>
        <h1>Aplikace Knihovna</h1>
        
        <nav>
            <ul>
                <!-- Poznámka: do odkazu href se musí dát reálná absolutní/úplná cesta k souboru index.php -->
                <li><a href="/BooksAppSkA/public/index.php">Seznam knih (Domů)</a></li>
                <li><a href="/BooksAppSkA/public/index.php?url=book/create">Přidat novou knihu</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <h2>Dostupné knihy</h2>
        
        <p>Zde se brzy objeví seznam knih načtený z databáze.</p>
        
        </main>

    <footer>
        <p>&copy; WA 2026 - Výukový projekt</p>
    </footer>
</body>
</html>
```

---
---

## Implementace dynamické základní adresy (BASE_URL)

- Aby byla aplikace plně přenositelná a odkazy fungovaly bez ohledu na to, do jaké složky se projekt na serveru (nebo lokálním disku) umístí, je vhodné zavést dynamické zjišťování základní adresy.
- Nejlepším místem pro tuto definici je soubor `public/index.php`, jelikož slouží jako hlavní rozcestník, přes který prochází veškerý provoz aplikace.

### Úprava souboru `public/index.php`
- Na začátek souboru, hned pod nastavení zobrazení chyb, se přidá kód pro výpočet a definici konstanty `BASE_URL`:
```php
// Dynamické zjištění základní adresy aplikace
// Vypočítá absolutní cestu ke složce, ve které běží tento index.php
$baseDir = str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME']));
define('BASE_URL', $baseDir);
```
- Celý kód soubor `public/index.php`
```php
<?php

// Pro účely výuky a ladění na lokálním serveru (např. XAMPP) 
// je vhodné zapnout kompletní zobrazování chyb.
ini_set('display_errors', 1);
ini_set('display_startup_errors', 1);
error_reporting(E_ALL);

// Dynamické zjištění základní adresy aplikace
// Vypočítá absolutní cestu ke složce, ve které běží tento index.php
$baseDir = str_replace('\\', '/', dirname($_SERVER['SCRIPT_NAME']));
define('BASE_URL', $baseDir);

// Načtení třídy routeru, která se postará o zpracování URL
require_once '../core/App.php';

// Inicializace aplikace a spuštění procesu routování
$app = new App();

```

### Použití v aplikaci
- Od tohoto okamžiku je konstanta `BASE_URL` globálně dostupná. Kdykoliv je potřeba v HTML šabloně vytvořit odkaz na jinou stránku nebo odeslat formulář, stačí tuto konstantu vypsat na začátek atributu `href` nebo `action`.
- Díky této úpravě je zajištěno, že se aplikace na jakémkoliv jiném počítači nebo serveru okamžitě přizpůsobí svému umístění bez nutnosti manuálních zásahů do kódu.

**Příklad použití v navigaci (`app/views/books/books_list.php`):**
```html
<nav>
    <ul>
        <li><a href="<?= BASE_URL ?>/index.php">Seznam knih (Domů)</a></li>
        <li><a href="<?= BASE_URL ?>/index.php?url=book/create">Přidat novou knihu</a></li>
    </ul>
</nav>
```


**Příklad použití ve formuláři (`app/views/books/book_create.php`):**
```html
<form action="<?= BASE_URL ?>/index.php?url=book/store" method="post" enctype="multipart/form-data">
```


### Proč je konstanta BASE_URL dostupná úplně všude?
Skutečnost, že se hodnota definovaná v `index.php` dá bez problémů vypsat i hluboko v HTML šabloně (`books_list.php`), je dána dvěma hlavními mechanismy.

#### 1. Superglobální povaha konstant v PHP

V jazyce PHP existuje obrovský rozdíl mezi běžnou proměnnou a konstantou.
* **Běžná proměnná (např. `$baseDir`):** Žije pouze tam, kde byla vytvořena. Pokud se vytvoří vně funkce, uvnitř funkce o ní systém neví (musela by se předat jako parametr nebo použít slovo `global`).
* **Konstanta zapsaná přes `define('NÁZEV', hodnota)`:** Stává se automaticky takzvaně **superglobální**. Jakmile ji PHP jednou zpracuje a uloží do paměti, je od toho zlomku vteřiny viditelná a přístupná naprosto všude – uvnitř jakékoliv třídy, metody, funkce nebo vloženého souboru, aniž by se musela kamkoliv složitě předávat.

#### 2. Architektura jednoho vstupního bodu (Front Controller)

Pro začátečníky je často matoucí, že aplikaci tvoří desítky různých souborů (`index.php`, `App.php`, `BookController.php`, `books_list.php`), a proto mají pocit, že každý soubor žije vlastním životem. **Tak to ale v MVC architektuře není.**

Díky našemu směrování (`.htaccess` nebo parametru `?url=`) se spustí **vždy a pouze jediný soubor** – náš `public/index.php`. Všechno ostatní se do něj pouze postupně "vlepuje".

**Životní cyklus jednoho kliknutí uživatele vypadá takto:**
1. Uživatel klikne na odkaz pro přidání knihy.
2. Server spustí `index.php`.
3. Na 10. řádku se provede `define('BASE_URL', ...)` -> *Konstanta je zapsána do paměti.*
4. Na 13. řádku se pomocí `require_once` načte soubor `App.php`. PHP vezme jeho kód a de facto ho vloží do běžícího `index.php`.
5. Třída `App` analyzuje URL a zavolá `BookController`.
6. `BookController` pomocí `require_once` načte šablonu `book_create.php`.
7. Šablona se začne vykreslovat a narazí na `<?= BASE_URL ?>`. Jelikož je celá tato kaskáda spuštěna v rámci jednoho jediného a nepřerušeného běhu `index.php`, PHP sáhne do paměti (do které si hodnotu uložilo ve 3. kroku) a vypíše ji.

#### Shrnutí:
- Ačkoliv to pro programátora vypadá jako skákání mezi různými soubory, pro server je to jen jeden jediný dlouhý skript, který začal spuštěním `index.php` a skončil vygenerováním HTML na obrazovku. Co se definuje na začátku tohoto vlákna, to platí až do jeho úplného konce.
- Díky tomuto principu (který využívají všechny velké frameworky jako Laravel nebo Symfony) můžeme do `index.php` umístit jakékoliv globální nastavení, a aplikace s ním bude umět bez problémů pracovat.


---



### `cesta k souboru`
```php

```

---