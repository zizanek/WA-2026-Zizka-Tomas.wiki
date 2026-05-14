# Uživatel s právy administrátora

## Implementace Administrátora (Role a Práva)

Doposud platilo striktní pravidlo: *"Každý může upravovat a mazat jen své vlastní knihy"*. V každém systému ale potřebujeme "superuživatele" (administrátora), který může zasáhnout kdekoliv – například smazat nevhodnou knihu od libovolného uživatele.

### Krok 1: Úprava databáze (Tabulka `users`)

Protože v tabulce uživatelů aktuálně informaci o roli nemáme, musíme přidat nový sloupec. Použijeme jednoduchý datový typ `TINYINT(1)`, který funguje jako logická hodnota (0 = běžný uživatel, 1 = administrátor).

1. Otevřete si phpMyAdmin.
2. Vykonejte následující SQL příkaz, který přidá sloupec `is_admin` a jako výchozí hodnotu nastaví `0` (všichni nově registrovaní budou automaticky běžní uživatelé).

```sql
ALTER TABLE `users` ADD `is_admin` TINYINT(1) NOT NULL DEFAULT '0' AFTER `password`;
```

Abychom mohli funkci otestovat, najdeme v tabulce users svůj účet a ručně mu změňíme hodnotu `is_admin` na `1`.

### Krok 2: Uložení role do Session (`AuthController.php`)

Aby aplikace věděla, že přihlášený uživatel je administrátor, musíme tuto informaci při úspěšném přihlášení vytáhnout z databáze a uložit do `$_SESSION`.

Otevřeme `app/controllers/AuthController.php` a najdeme metodu `login()`. V místě, kde ověřujeme heslo a ukládáme `user_id`, přidáme nový kód:

```php
            // Pokud je heslo správné, uložíme data do Session
            if (password_verify($password, $user['password'])) {
                $_SESSION['user_id'] = $user['id'];
                
                // ZMĚNA: Uložíme do Session i informaci o tom, zda je uživatel admin
                $_SESSION['is_admin'] = $user['is_admin']; 

                // ...
```

_(Poznámka: Abychom otestovali funkčnost, musíme se v aplikaci po této změně odhlásit a znovu přihlásit, aby se do naší Session hodnota `is_admin` načetla z DB.)_

### Krok 3: Udělení výjimky v Kontroleru (`BookController.php`)

Nyní musíme říct naší "skutečné zdi" na backendu, aby pro administrátory udělala výjimku.

Otevřeme `app/controllers/BookController.php` a najděme metody `edit`, `update` a `delete`. V každé z těchto metod upravíme bezpečnostní podmínku, která kontroluje vlastnictví.

Původní podmínka vypadala nějak takto:
```php
if ($book['created_by'] !== $_SESSION['user_id']) { ... }
```

Upravíme ji tak, aby brala v potaz administrátorský účet. Představíme si pomocnou proměnnou `$isAdmin`:
```php
        // 💡 ZMĚNA: Zjistíme, zda je přihlášený uživatel admin
        $isAdmin = isset($_SESSION['is_admin']) && $_SESSION['is_admin'] == 1;

        // 🛡️ ZMĚNA: Vyhodíme uživatele POKUD NENÍ autor A ZÁROVEŇ NENÍ admin
        if ($book['created_by'] !== $_SESSION['user_id'] && !$isAdmin) {
            $this->addErrorMessage('Nemáte oprávnění upravovat tuto knihu.');
            header('Location: ' . BASE_URL . '/index.php');
            exit;
        }
```
_(Tuto úpravu vložíme do všech tří metod na místa, kde se kontroluje oprávnění.)_

### Krok 4: Zobrazení tlačítek v šabloně (`books_list.php`)
Na závěr musíme upravit uživatelské rozhraní. Administrátor by měl u všech knih vidět tlačítka "Upravit" a "Smazat", i když knihu nevytvořil.

Otevřeme `app/views/books/books_list.php` a upravíme podmínku pro vykreslení tlačítek akcí:
```php
                                        <div class="flex justify-center space-x-3 text-sm">
                                            <a href="<?= BASE_URL ?>/index.php?url=book/show/<?= $book['id'] ?>" class="...">Detail</a>
                                            
                                            <?php 
                                            // 💡 ZMĚNA: Kontrola administrátora pro frontend
                                            $isAdmin = isset($_SESSION['is_admin']) && $_SESSION['is_admin'] == 1;
                                            
                                            // Tlačítka zobrazíme POKUD je autor NEBO je admin
                                            if (isset($_SESSION['user_id']) && ($_SESSION['user_id'] === $book['created_by'] || $isAdmin)): 
                                            ?>
                                                <a href="<?= BASE_URL ?>/index.php?url=book/edit/<?= $book['id'] ?>" class="...">Upravit</a>
                                                <a href="<?= BASE_URL ?>/index.php?url=book/delete/<?= $book['id'] ?>" onclick="return confirm('Opravdu chcete tuto knihu smazat?')" class="...">Smazat</a>
                                            <?php endif; ?>
                                        </div>
```