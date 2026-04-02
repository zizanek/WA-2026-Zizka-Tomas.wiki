## Úprava (Editace) a Mazání existujících záznamů

Zatímco přidání nové knihy vyžadovalo pouze prázdný formulář a výpis knih pouze načtení dat, proces editace je mírně komplexnější. Je totiž rozdělen do dvou navazujících fází, které musí úzce spolupracovat.

Aby bylo možné záznam upravit (případně smazat), je opět nutné zapojit všechny tři vrstvy MVC architektury:

* **Model (Databáze):** * Musí umět vyhledat a vrátit **jeden konkrétní záznam** na základě jeho ID.
    * Musí obsahovat metodu, která existující data v databázi **přepíše** novými hodnotami (`UPDATE`).
    * *Pro budoucí mazání:* Musí obsahovat metodu, která záznam podle ID trvale odstraní (`DELETE`).
* **Kontroler (Logika):** Potřebuje pro editaci dvě oddělené metody. 
    * První metoda (`edit`) přijme ID knihy, požádá Model o její data a pošle je do HTML šablony.
    * Druhá metoda (`update`) zachytí odeslaný formulář s upravenými daty a nařídí Modelu jejich uložení.
* **View (Pohled):** Vykreslí HTML formulář (často se recykluje ten pro přidávání), do kterého se ale do atributů `value` **předvyplní** aktuální data z databáze, aby je uživatel mohl pohodlně přepsat.

---

### Krok 1: Přidání tlačítek pro editaci a mazání do výpisu knih

Aby mohl uživatel s konkrétní knihou pracovat, musí k tomu mít v uživatelském rozhraní nástroje. Nejlepším místem je sloupec "Akce" v naší tabulce. 

Otevřeme soubor `app/views/books/books_list.php` a najdeme část, kde se pomocí cyklu `foreach` generují jednotlivé řádky tabulky. Buňku s odkazem na detail upravíme tak, aby obsahovala i odkazy na nové metody `edit` a `delete`, kterým do URL adresy připojíme ID konkrétní knihy.

Zároveň u tlačítka pro mazání rovnou využijeme jednoduchý JavaScriptový trik (`onclick="return confirm(...)"`), který zabrání nechtěnému smazání kliknutím omylem.


Tuto buňku tabulky, ve které je zatím akce "Detail":
```html
<td>
    <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>">Detail</a>
</td>
```

Upravíme tak, že do ní přidáme odkazy na další akce "Upravit" a "Smazat"
```html
<td>
    <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>">Detail</a> | 
    <a href="<?= BASE_URL ?>/index.php?url=book/edit/<?= $book['id'] ?>">Upravit</a> | 
    <a href="<?= BASE_URL ?>/index.php?url=book/delete/<?= $book['id'] ?>" onclick="return confirm('Opravdu chcete tuto knihu smazat?')">Smazat</a>
</td>

```

Když uživatel nyní klikne na tlačítko "Upravit" u knihy s ID 5, prohlížeč ho přesměruje na adresu `.../index.php?url=book/edit/5`. O odchycení tohoto požadavku se už postará náš router `App.php` a pošle ho do `BookControlleru`.

---

### Krok 2: Rozšíření modelu `Book.php` pro editaci a mazání
Abychom mohli záznamy upravovat a mazat, musíme náš model naučit komunikovat s databází pomocí dalších SQL příkazů (`SELECT` s podmínkou, `UPDATE` a `DELETE`). 

Do souboru `app/models/Book.php` přidáme do třídy `Book` následující tři nové metody:

#### a) Metoda pro získání jedné konkrétní knihy (`getById`)

Pro úpravu knihy musíme uživateli zobrazit formulář, ve kterém už budou předvyplněná aktuální data. K tomu potřebujeme metodu, která podle předaného ID najde v databázi přesně jeden záznam.

```php
    // Získání jedné konkrétní knihy podle jejího ID
    public function getById($id) {
        $sql = "SELECT * FROM books WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        $stmt->execute([':id' => $id]);
        
        // Používá se fetch() místo fetchAll(), protože očekáváme maximálně jeden výsledek.
        // Vrátí asociativní pole s daty knihy, nebo false, pokud kniha neexistuje.
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
```

#### b) Metoda pro přepsání dat (`update`)
Jakmile uživatel formulář upraví a odešle, potřebujeme nová data uložit. Místo příkazu `INSERT` se nyní použije `UPDATE`, který přepíše existující hodnoty u záznamu se shodným ID.


```php
// Aktualizace existující knihy
    public function update(
        $id, $title, $author, $category, $subcategory, 
        $year, $price, $isbn, $description, $link, $images = []
    ) {
        $sql = "UPDATE books 
                SET title = :title, 
                    author = :author, 
                    category = :category, 
                    subcategory = :subcategory, 
                    year = :year, 
                    price = :price, 
                    isbn = :isbn, 
                    description = :description, 
                    link = :link, 
                    images = :images
                WHERE id = :id";
                
        $stmt = $this->db->prepare($sql);

        // Parametrů je stejné množství jako u create, navíc je pouze :id
        return $stmt->execute([
            ':id' => $id,
            ':title' => $title,
            ':author' => $author,
            ':category' => $category,
            ':subcategory' => $subcategory ?: null,
            ':year' => $year,
            ':price' => $price,
            ':isbn' => $isbn,
            ':description' => $description,
            ':link' => $link,
            ':images' => json_encode($images)
        ]);
    }

```

#### c) Metoda pro trvalé smazání (`delete`)
Pro smazání knihy stačí znát pouze její `ID`. Odesláním dotazu `DELETE` se záznam trvale odstraní z databázové tabulky.

```php
    // Trvalé smazání knihy z databáze
    public function delete($id) {
        $sql = "DELETE FROM books WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        
        // Vrací true při úspěchu, false při chybě
        return $stmt->execute([':id' => $id]);
    }
```
Model je tímto kompletně připraven zvládnout celou sadu CRUD operací.

---
### Krok 3: Logika mazání v `BookController.php` (Metoda `delete`)

Aby odkaz pro smazání v tabulce fungoval, musíme v kontroleru vytvořit metodu, která požadavek z URL adresy zachytí, předá ho modelu k fyzickému smazání v databázi a následně uživatele přesměruje zpět na úvodní stránku s příslušnou notifikací.

Do souboru `app/controllers/BookController.php` přidáme metodu `delete`:

```php
    // 3. Smazání existující knihy
    public function delete($id = null) {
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

        // Inicializace modelu a zavolání metody pro smazání
        $bookModel = new Book($db);
        $isDeleted = $bookModel->delete($id);

        // Vyhodnocení výsledku a přesměrování s notifikací
        if ($isDeleted) {
            // Zelená zpráva o úspěchu
            $this->addSuccessMessage('Kniha byla trvale smazána z databáze.');
        } else {
            // Červená zpráva pro případ, že kniha neexistovala nebo selhal dotaz
            $this->addErrorMessage('Nastala chyba. Knihu se nepodařilo smazat.');
        }

        // Vždy následuje návrat na seznam knih
        header('Location: ' . BASE_URL . '/index.php');
        exit;
    }

```

Díky této metodě je mazání plně funkční (můžeme to případně hned vyzkoušet). 

**TO-DO: (Poznámka pro pokročilejší rozvoj: _Pokud bude aplikace nahrávat a ukládat obrázky na server, právě v této metodě by se před samotným smazáním záznamu z databáze musel přidat kód, který fyzicky smaže i soubor obrázku ze složky public/images/)_.**

---
### Krok 4: Logika editace v `BookController.php` (Metoda `edit`)

Jakmile máme v modelu připravenou metodu `getById()`, musíme vytvořit v kontroleru akci, která tuto metodu zavolá a získá data pro konkrétní knihu. Tato data následně předá do HTML šablony (pohledu), aby se mohla předvyplnit do formuláře.

Do souboru `app/controllers/BookController.php` přidáme novou metodu `edit`. Všimněte si, že tato metoda přijímá parametr `$id`, který jí router (`App.php`) automaticky předá přímo z URL adresy (např. při volání `.../book/edit/5` bude `$id` rovno `5`).

```php
    // 4. Zobrazení formuláře pro úpravu existující knihy
    public function edit($id = null) {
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

        // Pokud je vše v pořádku, načte se připravený soubor s HTML formulářem pro úpravy.
        // Šablona bude mít automaticky přístup k proměnné $book.
        require_once '../app/views/books/book_edit.php';
    }
```

K dokončení editace je dále ještě potřeba připravit šablonu. Editace tedy po přidání akce do controlleru zatím není funkční.

---


### Krok 5: Vytvoření pohledu `book_edit.php` (Formulář pro úpravu)

Když máme v controlleru data o knize připravená v proměnné `$book`, zbývá už jen vytvořit HTML stránku s formulářem, do kterého tato data takzvaně "předvyplníme".

Vytvoříme nový soubor **`app/views/books/book_edit.php`**.

Vizuálně bude vypadat téměř stejně jako formulář pro přidání knihy, ale obsahuje dvě klíčové odlišnosti:
1. **Atribut `action` u formuláře:** Nesměřuje už na metodu `store`, ale na budoucí metodu `update`. Do URL adresy se navíc dynamicky vloží ID upravované knihy (`book/update/5`), aby kontroler věděl, co se přepisuje.
2. **Atribut `value` u inputů:** Do každého pole se pomocí `<?= htmlspecialchars($book['nazev_sloupce']) ?>` vloží aktuální hodnota z databáze.

Zde je kód pro soubor `book_edit.php`:

```html
<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script> -->
    <title>Upravit knihu</title>
</head>
<body>
    <div>
        <p>
            <a href="<?= BASE_URL ?>/index.php">&larr; Zpět na seznam knih</a>
        </p>

        <div>
            <h2>Upravit knihu (ID záznamu: <?= htmlspecialchars($book['id']) ?>)</h2>
            <p>Upravujete data pro knihu: <strong><?= htmlspecialchars($book['title']) ?></strong></p>
            <p>Změňte požadované údaje a uložte formulář.</p>
        </div>
        
        <div>
            <form action="<?= BASE_URL ?>/index.php?url=book/update/<?= htmlspecialchars($book['id']) ?>" method="post" enctype="multipart/form-data">
                <div>
                    <div>
                        <label for="id_display">ID v databázi</label>
                        <input type="text" id="id_display" value="<?= htmlspecialchars($book['id']) ?>" readonly>
                    </div>
                    <div>
                        <label for="title">Název knihy <span>*</span></label>
                        <input type="text" id="title" name="title" value="<?= htmlspecialchars($book['title']) ?>" required>
                    </div>
                    <div>
                        <label for="author">Autor <span>*</span></label>
                        <input type="text" id="author" name="author" value="<?= htmlspecialchars($book['author']) ?>" required>
                    </div>
                    <div>
                        <label for="isbn">ISBN <span>*</span></label>
                        <input type="text" id="isbn" name="isbn" value="<?= htmlspecialchars($book['isbn']) ?>">
                    </div>
                    <div>
                        <label for="category">Kategorie </label>
                        <input type="text" id="category" name="category" value="<?= htmlspecialchars($book['category']) ?>">
                    </div>
                    <div>
                        <label for="subcategory">Podkategorie </label>
                        <input type="text" id="subcategory" name="subcategory" value="<?= htmlspecialchars($book['subcategory']) ?>">
                    </div>
                    <div>
                        <label for="year">Rok vydání  <span>*</span></label>
                        <input type="number" id="year" name="year" value="<?= htmlspecialchars($book['year']) ?>" required>
                    </div>
                    <div>
                        <label for="price">Cena knihy</label>
                        <input type="number" id="price" name="price" step="0.5" value="<?= htmlspecialchars($book['price']) ?>">
                    </div>
                    <div>
                        <label for="link">Odkaz</label>
                        <input type="text" id="link" name="link" value="<?= htmlspecialchars($book['link']) ?>">
                    </div>
                    <div>
                        <label for="description">Popis knihy</label>
                        <textarea id="description" name="description" rows="5"><?= htmlspecialchars($book['description']) ?></textarea>
                    </div>    
                    <div>
                        <label>Obrázky (zatím neřešíme, můžete ignorovat)</label>
                        <label>
                            <input type="file" id="images" name="images[]" multiple accept="image/*">
                        </label>
                    </div>
                    <div>
                        <button type="submit">Uložit změny do DB</button>
                    </div>
                </div>
            </form>
        </div>
    </div>
</body>
</html>
```

### Krok 6: Zpracování upravených dat (`BookController::update`)

Když uživatel ve formuláři `book_edit.php` klikne na tlačítko "Uložit změny do DB", data se odešlou metodou POST na adresu `.../book/update/5`. 

Kontroler nyní musí tento požadavek zachytit, přijmout ID (v našem příkladu 5), vyčistit odeslaná data (ochrana proti XSS) a předat je modelu, který zajistí samotný přepis v databázi.

Do souboru `app/controllers/BookController.php` přidáme metodu `update`:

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

            // Prozatímní zástupce pro obrázky
            $uploadedImages = []; 

            // 2. Komunikace s databází a modelem
            require_once '../app/models/Database.php';
            require_once '../app/models/Book.php';

            $database = new Database();
            $db = $database->getConnection();

            // 3. Volání updatu nad modelem
            $bookModel = new Book($db);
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

---

**A tímto máme kompletně hotový celý CRUD! Aplikace umí záznamy přidávat (Create), číst (Read), upravovat (Update) i mazat (Delete).**

### Úkol:
- Zkuste příjít na to, proč se **při editaci záznamu**, u kterého se při jeho vytvoření **nevyplnila subkategorie**, objeví v příslušném poli formuláře 
`<br /><b>Deprecated</b>:  htmlspecialchars(): Passing null to parameter #1 ($string) of type string is deprecated in <b>C:\xampp\htdocs\BooksAppSkAPriprava2026-04-02\app\views\books\book_edit.php</b> on line <b>46</b><br />`
- Zajistěte opravu ("fix") tohoto bugu.

---

## TO-DO:
- Stylování
- Notifikační zprávy
  - Controller už plně volá notifikační zprávy (`addSuccessMessage`, `addErrorMessage`), ale uživatel je na obrazovce zatím nevidí. Je tedy třeba dořešit    zobrazení těchto "flash zpráv" v našem HTML rozhraní.
- Detail záznamu
  - Detail knihy (metoda `show`)
- Ukládání souborů
- Práce s uživateli

