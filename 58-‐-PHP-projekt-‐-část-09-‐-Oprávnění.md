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