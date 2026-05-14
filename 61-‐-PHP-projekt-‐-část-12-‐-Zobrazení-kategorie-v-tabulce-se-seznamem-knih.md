# Zobrazení kategorie v tabulce se seznamem knih

## Zobrazení kategorie v seznamu knih (SQL JOIN)

V jednom z předchozím kroku jsme udělali skok v architektuře naší databáze. Přestali jsme uživatelům dovolovat psát kategorie ručně jako text a nahradili jsme je číselným odkazem (cizím klíčem) do naší nové tabulky `categories`. Tím jsme databázi zrychlili, zmenšili a zamezili překlepům. 

**Má to ale jeden háček:** Pokud bychom nyní kategorii vypsali do našeho seznamu knih, uživateli se místo hezkého názvu *"Sci-Fi a Fantasy"* zobrazí pouhé číslo *"2"*. A běžný uživatel číselným kódům nerozumí.

V této závěrečné části tutoriálu se proto naučíme jednu z nejdůležitějších technik relačních databází: **Spojování tabulek pomocí příkazu SQL JOIN**. Ukážeme si, jak databázi pomocí jediného dotazu říct: *"Vezmi tuto knihu, podívej se na její číslo kategorie, sama si podle něj najdi správný text v tabulce kategorií a vrať nám to celé jako jeden, pro člověka srozumitelný balíček dat."*

### Krok 1: Úprava SQL dotazu v Modelu (`Book.php`)

Nyní musíme naši metodu pro výpis všech knih naučit nový trik – příkaz `JOIN`. Ten dokáže propojit dvě tabulky na základě společného klíče (v našem případě ID kategorie).

Otevřeme `app/models/Book.php` a najděme metodu `getAll()`. Upravte její SQL dotaz takto:

```php
    // Získání všech knih z databáze (Nyní včetně názvu kategorie)
    public function getAll() {
        
        // 💡 ZMĚNA: Místo "SELECT *" použijeme přesnější dotaz s JOINem
        $sql = "SELECT books.*, categories.name AS category_name 
                FROM books 
                LEFT JOIN categories ON books.category = categories.id 
                ORDER BY books.id DESC";
                
        $stmt = $this->db->prepare($sql);
        $stmt->execute();
        
        return $stmt->fetchAll(PDO::FETCH_ASSOC);
    }

```

**Co přesně tento dotaz dělá?**

`SELECT books.*`: Vezmi všechny sloupce z tabulky knih.

`categories.name AS category_name`: Zároveň vezmi sloupec `name` z tabulky kategorií, ale do PHP nám ho pošli pod novým názvem `category_name` (abychom si to nepletli s nějakým jiným názvem).

`LEFT JOIN ... ON ...`: Přilep k sobě řádky z obou tabulek tam, kde se číslo uložené v `books.category` rovná číslu `categories.id`. (Používáme `LEFT` JOIN proto, aby se kniha vypsala i v případě, že u ní zatím žádnou kategorii uloženou nemáme – nevyřadí ji to ze seznamu).

---
### Krok 2: Přidání sloupce do HTML šablony

Když se nyní podíváte do `books_list.php`, zjistíte, že kategorii v tabulce vůbec nemáme. Musíme tedy přidat hlavičku sloupce a následně do něj vypsat naše nově získaná data.

#### 1) Úprava hlavičky (tag `<thead>`)
Najdeme hlavičky tabulky a přidáme za "Autor" nový sloupec:

```html
<th class="...">Název knihy</th>
<th class="...">Autor</th>
<th class="...">Kategorie</th>
<th class="...">Rok</th>
```

#### 2. Úprava dat (tag `<tbody>`)
Hned pod buňku vypisující autora (`<td>...$book['author']...</td>`) přidáme nový řádek pro kategorii:

```php
<td class="px-6 py-4 text-slate-300"><?= htmlspecialchars($book['author']) ?></td>

<td class="px-6 py-4 text-emerald-400 font-medium">
    <?= htmlspecialchars($book['category_name'] ?? 'Nezařazeno') ?>
</td>

<td class="px-6 py-4 text-slate-400 font-mono"><?= htmlspecialchars($book['year']) ?></td>
```

_(Tip: Použití ?? 'Nezařazeno' je bezpečnostní pojistka. Pokud by kniha z nějakého důvodu kategorii neměla, PHP nevyhodí chybu, ale vypíše náhradní text.)_

Tímto jsme úspěšně zvládli implementovat **relační vazbu 1:N** a vypsat ji uživatelům. 