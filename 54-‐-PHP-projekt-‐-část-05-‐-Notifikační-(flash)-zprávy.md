## Implementace notifikací (Flash zpráv)

Abychom uživateli mohli zobrazit výsledek jeho akce (např. zelenou zprávu "Kniha uložena" nebo červenou "Chyba"), použijeme k přenosu dat mezi stránkami tzv. Sessions (relace).

### Krok 1: Nastartování relací
Abychom mohli se superglobálním polem `$_SESSION` pracovat, musíme ho v aplikaci "nastartovat". Dělá se to vždy na úplném začátku hlavního vstupního bodu.

Otevřeme soubor `public/index.php` a hned pod otevírací `<?php` přidáme:

```php
<?php
// Nastartování relací pro ukládání dočasných dat (Flash zprávy)
session_start();

// ... zbytek souboru index.php zůstává stejný ...

```

---

### Krok 2: Ukládání zpráv v controlleru

V souboru `app/controllers/BookController.php` máme na konci připravené tři prázdné pomocné metody. Nyní do nich doplníme logiku, která předaný text uloží do pole uvnitř Session.

```php
   // --- Pomocné metody pro systém notifikací ---

    protected function addSuccessMessage($message) {
        // Zelená zpráva o úspěchu
        $_SESSION['messages']['success'][] = $message;
    }

    protected function addNoticeMessage($message) {
        // Žlutá informativní zpráva
        $_SESSION['messages']['notice'][] = $message;
    }

    protected function addErrorMessage($message) {
        // Červená chybová zpráva
        $_SESSION['messages']['error'][] = $message;
    }
```

---

### Krok 3: Vypsání zpráv v HTML pohledu
Nyní musíme zajistit, aby se tyto uložené zprávy uživateli zobrazily. Ideálním místem je prostor hned pod hlavičkou, například v souboru `app/views/books/books_list.php` (a později i v dalších pohledech).

Do souboru `books_list.php` vložíme hned za `<main>` (nad nadpis "Dostupné knihy") následující kód. Pro názornost jsou v příkladu použity základní inline styly (barvy), aby zprávy vizuálně vynikly:

```html
<main>
        
        <?php if (isset($_SESSION['messages']) && !empty($_SESSION['messages'])): ?>
            <div class="notifications-container">
                
                <?php foreach ($_SESSION['messages'] as $type => $messages): ?>
                    <?php 
                        // Jednoduché určení barvy podle typu zprávy
                        $color = 'black';
                        if ($type === 'success') $color = 'green';
                        if ($type === 'error') $color = 'red';
                        if ($type === 'notice') $color = 'orange';
                    ?>
                    
                    <?php foreach ($messages as $message): ?>
                        <div style="color: <?= $color ?>; border: 1px solid <?= $color ?>; padding: 10px; margin-bottom: 10px;">
                            <strong><?= htmlspecialchars($message) ?></strong>
                        </div>
                    <?php endforeach; ?>
                <?php endforeach; ?>
                
            </div>
            
            <?php 
                // ZÁSADNÍ KROK: Po vypsání musíme zprávy ze session vymazat, 
                // aby se nezobrazovaly při každém dalším obnovení stránky!
                unset($_SESSION['messages']); 
            ?>
        <?php endif; ?>
        <h2>Dostupné knihy</h2>
```
---

## TO-DO

- Protože jsme tento kód pro zprávy dali zatím jen do `books_list.php`, neukáže se nám varování, pokud bychom formulář vyplnili špatně a zůstali na `book_create.php`. 
- V budoucnu budeme chtít tuto a další duplicity kódu (hlavičku, patičku a zprávy) vyřešit pomocí sdíleného rozvržení (tzv. Layoutu), abychom to nemuseli kopírovat do každého souboru zvlášť.
