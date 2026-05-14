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

(Poznámka: Abychom otestovali funkčnost, musíme se v aplikaci po této změně odhlásit a znovu přihlásit, aby se do naší Session hodnota `is_admin` načetla z DB.)

### Krok 3: Udělení výjimky v Kontroleru (`BookController.php`)