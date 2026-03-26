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

- V souboru app/controllers/BookController.php se upraví metoda index takto:
```php

```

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

---

### `cesta k souboru`
```php

```


---