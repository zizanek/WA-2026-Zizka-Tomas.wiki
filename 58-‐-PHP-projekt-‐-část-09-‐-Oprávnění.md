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

Abychom věděli, komu kniha "patří", musíme při ukládání nové knihy do databáze předat i ID aktuálně přihlášeného uživatele a zapsat ho do připraveného sloupce `created_by`.

**V modelu `app/models/Book.php` upravíme naši metodu `create`:**
Přidáme jí na konec nový parametr `$userId` a rozšíříme SQL dotaz.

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

V kontroleru `BookController.php` v metodě `store` pak toto ID předáme:
Najdeme místo, kde voláme metodu `create` a jako poslední argument jí předáme ID ze Session.

```php
    // ... předchozí kód metody store (validace, upload obrázků atd.) ...

    // Získáme ID aktuálně přihlášeného uživatele ze Session
    $userId = $_SESSION['user_id'];

    // Zavoláme metodu create s novým parametrem na konci
    $success = $this->bookModel->create(
        $bookDto->title,
        $bookDto->author,
        $bookDto->category,
        $bookDto->subcategory,
        $bookDto->year,
        $bookDto->price,
        $bookDto->isbn,
        $bookDto->description,
        $bookDto->link,
        $uploadedFiles,
        $userId // ⬅️ PŘEDÁVÁME ID UŽIVATELE
    );

    // ... zbytek kódu (přesměrování atd.) ...
```