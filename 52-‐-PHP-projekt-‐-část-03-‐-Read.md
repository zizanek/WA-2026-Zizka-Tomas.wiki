## Výpis seznamu knih z databáze
Aby se na úvodní stránce zobrazila reálná data, je nutné propojit všechny tři vrstvy architektury MVC:
- model musí data vytáhnout z databáze,
- controler je musí převzít a předat dál,
- a View (Pohled) je musí vykreslit pomocí HTML.


### Úprava modelu `Book.php`
- Ve třídě `Book` aktuálně existuje pouze metoda pro zápis (`create`). Je nutné přidat novou metodu, která z databáze přečte všechny uložené záznamy.
- K seřazení položek od nejnovějších po nejstarší se využije klauzule `ORDER BY id DESC`.

- Do souboru `app/models/Book.php` se přidá následující metoda:
```php

    // Získání všech knih z databáze
    public function getAll() {
        $sql = "SELECT * FROM books ORDER BY id DESC";
        $stmt = $this->db->prepare($sql);
        $stmt->execute();
        
        // Vrací pole asociativních polí (každý řádek z DB je jedno pole)
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }
```

---

### Úprava metody `index()` v `BookController.php` 
- Kontroler pro zobrazení úvodní stránky musí nyní navázat spojení s databází, vytvořit instanci modelu, zavolat novou metodu getAll() a výsledek uložit do proměnné.
- Tato proměnná bude následně automaticky dostupná v načítaném HTML pohledu.

- V souboru `app/controllers/BookController.php` se upraví metoda index takto:
```php
    // 0. Výchozí metoda pro zobrazení úvodní stránky včetně seznamu knih
    public function index() {
        // Načtení potřebných tříd
        require_once '../app/models/Database.php';
        require_once '../app/models/Book.php';

        // Vytvoření připojení k databázi
        $database = new Database();
        $db = $database->getConnection();

        // Inicializace modelu a získání dat
        $bookModel = new Book($db);
        $books = $bookModel->getAll(); // Proměnná $books nyní obsahuje pole všech knih
        
        // Načte se (vloží) připravený soubor s HTML strukturou
        require_once '../app/views/books/books_list.php';
    }
```

---

### Vykreslení dat v pohledu `books_list.php`
- V HTML šabloně se využije PHP cyklus `foreach`, který projde pole `$books` položku po položce a pro každou z nich vygeneruje kus HTML kódu (například řádek tabulky).
- Zároveň se přidá podmínka, která uživatele upozorní, pokud je databáze zatím prázdná.
- V souboru `app/views/books/books_list.php` se obsah tagu <main> nahradí tímto kódu:
```php
    <main>
        <h2>Dostupné knihy</h2>
        
        <?php if (empty($books)): ?>
            <p>V databázi se zatím nenachází žádné knihy.</p>
        <?php else: ?>
            <table>
                <thead>
                    <tr>
                        <th>ID</th>
                        <th>Název knihy</th>
                        <th>Autor</th>
                        <th>Rok vydání</th>
                        <th>Cena</th>
                        <th>Akce</th>
                    </tr>
                </thead>
                <tbody>
                    <?php foreach ($books as $book): ?>
                        <tr>
                            <td><?= htmlspecialchars($book['id']) ?></td>
                            <td><?= htmlspecialchars($book['title']) ?></td>
                            <td><?= htmlspecialchars($book['author']) ?></td>
                            <td><?= htmlspecialchars($book['year']) ?></td>
                            <td><?= htmlspecialchars($book['price']) ?> Kč</td>
                            <td>
                                <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>">Detail</a>
                            </td>
                        </tr>
                    <?php endforeach; ?>
                </tbody>
            </table>
        <?php endif; ?>
    </main>
```

#### Ochrana proti XSS (Cross-site scripting) při výpisu dat
- Je důležité si všimnout, že při každém vypisování hodnot z databáze do HTML (např. `<?= htmlspecialchars($book['title']) ?>`) se používá funkce `htmlspecialchars()`.
- I když se data čistila už při ukládání, je to základní bezpečnostní standard, který zaručí, že se do stránky nechtěně nevloží žádný spustitelný HTML nebo JavaScript kód.


---

---

### `cesta k souboru`
```php

```


---

---

### `cesta k souboru`
```php

```


---

---

### `cesta k souboru`
```php

```


---

---

### `cesta k souboru`
```php

```


---