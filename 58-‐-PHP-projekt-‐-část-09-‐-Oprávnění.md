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

Do dalších metod v kontroleru postupně přidáme tuto logiku také - viz další body této stránky.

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

#### Úprava metody `edit` v kontroleru `BookController.php`

Tato metoda se stará o zobrazení formuláře pro editaci. Musíme v ní ověřit, zda je uživatel přihlášen a zda mu kniha patří.

```php
    // 4. Zobrazení formuláře pro úpravu existující knihy
    public function edit($id = null) {
        // 🔒 !!! ZMĚNA: Kontrola, zda je uživatel přihlášen. 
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

        // 🛡️ !!! ZMĚNA: Kontrola vlastnictví (Autorizace).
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

**Co se v kódu změnilo a proč:**
1. Blok s ikonou 🔒: Tento test na začátku metody je nezbytný. Bez něj by mohl kdokoliv (i nepřihlášený host) zkusit v prohlížeči zadat adresu např. `index.php?url=book/edit/10` a vidět editační formulář.

2. Blok s ikonou 🛡️: Toto je jádro autorizace. I když je uživatel přihlášen (např. jako "Uživatel A"), nesmí mu systém dovolit upravovat knihy, které vložil "Uživatel B". Porovnáváme tedy hodnotu ze **Session** s hodnotou ze sloupce `created_by` a zjistíme, zda příslušný záznam patří právě přihlášenému uživateli.

#### Úprava metody `update` v kontroleru `BookController.php`

!!! Jelikož kontrola v metodě `edit` chrání pouze zobrazení formuláře, je důležité stejnou kontrolu autorizace provést i v metodě `update`, která data skutečně zapisuje do databáze. Jinak by útočník mohl kontrolu obejít tím, že pošle upravený POST požadavek přímo na server.



```php
    // 5. Zpracování dat odeslaných z editačního formuláře
    public function update($id = null) {
        // Zabezpečení: Je k dispozici ID a byl odeslán formulář?
        if (!$id) {
            $this->addErrorMessage('Nebylo zadáno ID knihy k aktualizaci.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // 🔒 ZMĚNA: Kontrola, zda je uživatel vůbec přihlášen.
            if (!isset($_SESSION['user_id'])) {
                $this->addErrorMessage('Pro uložení změn se musíte nejprve přihlásit.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/login');
                exit;
            }

            // 🛡️ ZMĚNA: Komunikaci s databází jsme museli přesunout nahoru.
            // Musíme totiž nejprve zjistit, čí ta kniha vlastně je, než cokoli změníme.
            require_once '../app/models/Database.php';
            require_once '../app/models/Book.php';

            $database = new Database();
            $db = $database->getConnection();
            $bookModel = new Book($db);

            $book = $bookModel->getById($id);

            // 🛡️ ZMĚNA: Kontrola vlastnictví (Autorizace) - "Skutečná zeď".
            // Pokud kniha neexistuje, nebo ID autora nesouhlasí s přihlášeným uživatelem, je nutné ukládání přerušit.
            if (!$book || $book['created_by'] !== $_SESSION['user_id']) {
                $this->addErrorMessage('Nemáte oprávnění ukládat změny u této knihy, protože nejste jejím autorem.');
                header('Location: ' . BASE_URL . '/index.php');
                exit;
            }

            // --- POKUD KONTROLY PROŠLY, POKRAČUJEME VE ZPRACOVÁNÍ DAT ---

            // 1. Získání a očištění textových dat
            $title = htmlspecialchars($_POST['title'] ?? '');
            $author = htmlspecialchars($_POST['author'] ?? '');
            $isbn = htmlspecialchars($_POST['isbn'] ?? '');
            $category = htmlspecialchars($_POST['category'] ?? '');
            $subcategory = htmlspecialchars($_POST['subcategory'] ?? '');
            
            // Přetypování číselných hodnot
            $year = (int)($_POST['year'] ?? 0);
            $price = (float)($_POST['price'] ?? 0);
            
            $link = htmlspecialchars($_POST['link'] ?? '');
            $description = htmlspecialchars($_POST['description'] ?? '');

            // Zavolání metody, která zpracuje soubory v $_FILES
            $uploadedImages = $this->processImageUploads();

            // 3. Volání updatu nad modelem
            // (Objekt $bookModel už máme vytvořený nahoře, takže ho jen použijeme)
            $isUpdated = $bookModel->update(
                $id, $title, $author, $category, $subcategory, 
                $year, $price, $isbn, $description, $link, $uploadedImages
            );

            // 4. Vyhodnocení výsledku a přesměrování
            if ($isUpdated) {
                // Vyvolání zelené notifikace o úspěchu
                $this->addSuccessMessage('Kniha byla úspěšně upravena.');
                header('Location: ' . BASE_URL . '/index.php');
                exit;
            } else {
                // Vyvolání červené chybové notifikace
                $this->addErrorMessage('Nastala chyba. Změny se nepodařilo uložit.');
            }
            
        } else {
            // Pokud by někdo zkusil přistoupit na URL napřímo bez odeslání formuláře (žlutá notifikace)
            $this->addNoticeMessage('Pro úpravu knihy je nutné odeslat formulář.');
        }
    }
```

**Co se v kódu změnilo a proč:**

Tento blok kódu (označený ikonou 🛡️) v metodě update představuje kritický bezpečnostní prvek celé operace.

Potenciální útočník by totiž mohl k odeslání dat využít externí nástroje (například aplikaci Postman nebo vlastní skript v Pythonu) a zaslat HTTP POST požadavek napřímo na endpoint `index.php?url=book/update/15`. Tím by zcela obešel grafické uživatelské rozhraní a prvotní kontrolu prováděnou při generování formuláře v metodě edit.

Z toho důvodu je nezbytné provést kontrolu oprávnění (autorizaci) přímo na úrovni serveru. Tato kontrola musí proběhnout ještě před zpracováním jakýchkoliv dat z pole `$_POST` a striktně před zahájením komunikace s databází za účelem zápisu. Při pokusu o neoprávněnou manipulaci je tak požadavek okamžitě zamítnut a provádění skriptu bezpečně ukončeno.


#### Úprava metody `delete` v kontroleru `BookController.php`

Operace mazání dat (`DELETE`) je nejcitlivější částí aplikace. V této fázi musíme zajistit, aby proces proběhl podle principu "Vlastní data mohu smazat, cizí nikoliv".

---php
    // 3. Smazání existující knihy
    public function delete($id = null) {
        // 🔒 ZMĚNA: Kontrola autentizace. 
        // Pouze přihlášený uživatel může iniciovat proces mazání.
        if (!isset($_SESSION['user_id'])) {
            $this->addErrorMessage('Pro smazání knihy se musíte nejprve přihlásit.');
            header('Location: ' . BASE_URL . '/index.php?url=auth/login');
            exit;
        }

        // Kontrola, zda bylo v URL předáno ID
        if (!$id) {
            $this->addErrorMessage('Nebylo zadáno ID knihy ke smazání.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // Načtení potřebných tříd a spojení s databází
        require_once '../app/models/Database.php';
        require_once '../app/models/Book.php';

        $database = new Database();
        $db = $database->getConnection();
        $bookModel = new Book($db);

        // 🛡️ ZMĚNA: Kontrola autorizace (vlastnictví).
        // Nejdříve musíme knihu načíst, abychom zjistili, kdo ji vytvořil.
        $book = $bookModel->getById($id);

        if (!$book) {
            $this->addErrorMessage('Kniha nebyla nalezena, pravděpodobně již byla smazána.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // Ověříme, zda je aktuálně přihlášený uživatel autorem záznamu.
        if ($book['created_by'] !== $_SESSION['user_id']) {
            $this->addErrorMessage('Nemáte oprávnění smazat tuto knihu, protože nejste jejím autorem.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }

        // 🛡️ ZMĚNA: Teprve po úspěšném ověření totožnosti provedeme samotné smazání.
        $isDeleted = $bookModel->delete($id);

        // Vyhodnocení výsledku a přesměrování s notifikací
        if ($isDeleted) {
            $this->addSuccessMessage('Kniha byla trvale smazána z databáze.');
        } else {
            $this->addErrorMessage('Nastala chyba. Knihu se nepodařilo smazat.');
        }

        header('Location: ' . BASE_URL . '/index.php');
        exit;
    }
---

**Co se v kódu změnilo a proč:**

V metodě `delete()` v `BookControlleru` nyní postupujeme následovně:
1. **Autentizace (🔒):** Ověříme existenci `user_id` v `$_SESSION`.
2. **Načtení dat:** Před samotným smazáním musíme z databáze načíst informace o dané knize.
3. **Autorizace (🛡️):** Porovnáme sloupec `created_by` (ID autora v DB) s aktuálním `user_id` přihlášeného uživatele.
4. **Exekuce:** Teprve v případě shody těchto ID voláme metodu modelu pro smazání záznamu.


**Všimněte si, že kontrola oprávnění probíhá na serveru v Kontroleru. I když v budoucnu v HTML šabloně (Pohledu) skryjeme tlačítko "Smazat" u knih, které uživateli nepatří, tato serverová kontrola musí zůstat jako hlavní bezpečnostní bariéra proti manuálně upraveným požadavkům.**

---
---

## Implementace přihlašování (Část 5: Zobrazení tlačítek podle oprávnění)

Nyní máme aplikaci bezpečně zajištěnou na straně serveru (v Kontroleru). Nikdo nesmaže a neupraví knihu, která mu nepatří. Z pohledu běžného uživatele ale aplikace zatím nevypadá příliš chytře – nepřihlášeným hostům ukazuje tlačítka "Upravit" a "Smazat", i když po kliknutí na ně vyhodí chybovou hlášku.

Z hlediska správného uživatelského zážitku (UX) musíme zajistit, aby uživatel viděl pouze ty akce, ke kterým má skutečně oprávnění.

### Úprava pohledu (`books_list.php`)

Otevřeme si soubor `app/views/books/books_list.php` a najdeme část kódu uvnitř cyklu `foreach`, která vykresluje buňku s tlačítky (Akce).

Tlačítko **"Detail"** ponecháme viditelné pro všechny, protože prohlížet knihy mohou i hosté. Tlačítka **"Upravit"** a **"Smazat"** ale obalíme do PHP podmínky.

Nahradíme stávající kód `<td class="px-6 py-4 text-center">...</td>` tímto upraveným kódem:


```php
                                    <td class="px-6 py-4 text-center">
                                        <div class="flex justify-center space-x-3 text-sm">
                                            
                                            <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>" class="text-blue-400 hover:text-white transition-colors underline decoration-blue-800 underline-offset-4">Detail</a>
                                            
                                            <?php if (isset($_SESSION['user_id']) && $_SESSION['user_id'] === $book['created_by']): ?>
                                                <a href="<?= BASE_URL ?>/index.php?url=book/edit/<?= $book['id'] ?>" class="text-emerald-400 hover:text-white transition-colors underline decoration-emerald-800 underline-offset-4">Upravit</a>
                                                <a href="<?= BASE_URL ?>/index.php?url=book/delete/<?= $book['id'] ?>" onclick="return confirm('Opravdu chcete tuto knihu smazat?')" class="text-rose-400 hover:text-white transition-colors underline decoration-rose-800 underline-offset-4">Smazat</a>
                                            <?php endif; ?>
                                            
                                        </div>
                                    </td>
```

Verze bez Tailwind tříd:
```php
<td>
    <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>">Detail</a>

    <?php 
    /**
     * AUTORIZAČNÍ LOGIKA
     * Podmínka kontroluje dvě věci najednou:
     * 1. Je v Session uloženo ID uživatele? (Je někdo přihlášen?)
     * 2. Shoduje se ID přihlášeného s ID autora knihy v databázi?
     */
    if (isset($_SESSION['user_id']) && $_SESSION['user_id'] === $book['created_by']): 
    ?>
        | <a href="<?= BASE_URL ?>/index.php?url=book/edit/<?= $book['id'] ?>">Upravit</a>
        | <a href="<?= BASE_URL ?>/index.php?url=book/delete/<?= $book['id'] ?>" 
             onclick="return confirm('Opravdu chcete tuto knihu smazat?')">Smazat</a>
    <?php endif; ?>
</td>
```

**Jak to funguje:**
- `isset($_SESSION['user_id'])`: Nejprve zkontrolujeme, zda je vůbec někdo přihlášen. Pokud ne, PHP ani nepokračuje dál a podmínka se nesplní (host uvidí jen Detail).

- `$_SESSION['user_id'] === $book['created_by']`: Pokud uživatel přihlášen je, porovnáme jeho ID s ID autora, které je uložené přímo v datech právě vykreslované knihy.

- Protože se tento kód spouští uvnitř `foreach` cyklu pro každý řádek tabulky zvlášť, může nastat situace, kdy u svých knih uživatel tlačítka vidí, zatímco u cizích vidí pouze tlačítko Detail.


---
---

Tímto způsobem jsme uzavřeli kruh bezpečnosti. Máme:
1. **Autentizaci** (Víme, kdo je přihlášen přes `$_SESSION`).
2. **Identifikaci autora** (Každá kniha má svůj "podpis" v `created_by`).
3. **Autorizaci** (Kontrolujeme shodu ID uživatele s ID autora před každou citlivou akcí).

