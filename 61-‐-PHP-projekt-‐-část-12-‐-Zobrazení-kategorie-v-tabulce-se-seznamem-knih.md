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

---

### Proč používáme LEFT JOIN a ne obyčejný JOIN?

Rozdíl mezi různými druhy spojování tabulek (JOIN) bývá na začátku trochu matoucí. Nejlépe se to chápe na konkrétním příkladu. 

Představme si, že máme v databázi následující data:

**Tabulka `categories` (Kategorie):**
| ID | Název |
|---|---|
| 1 | Sci-Fi a Fantasy |
| 2 | Detektivky |

**Tabulka `books` (Knihy):**
| Název knihy | category (ID) |
|---|---|
| Pán prstenů | 1 |
| Vražda v Orient expresu | 2 |
| Můj tajný deník | *NULL (prázdné)* |

*(Všimneme si, že u třetí knihy jsme při ukládání zapomněli vybrat kategorii, takže je prázdná).*

A teď se podívejme, co udělají dva různé přístupy:

#### 1. Obyčejný `JOIN` (tzv. INNER JOIN)
Při obyčejném JOINu je databáze velmi striktní. Hledá pouze **dokonalé páry**.
* Vezme *Pána prstenců*, vidí číslo 1, najde kategorii 1 ➡️ **Vypíše ji.**
* Vezme *Orient expres*, vidí číslo 2, najde kategorii 2 ➡️ **Vypíše ji.**
* Vezme *Můj tajný deník*, vidí prázdno. Podívá se do kategorií, nic k tomu nenajde. A protože nenašla dokonalý pár, **tuto knihu z výsledku úplně vyhodí!**

*Výsledek na webu:* V seznamu by se objevily jen dvě knihy. "Můj tajný deník" by zmizel, i když v databázi fyzicky existuje.

#### 2. Náš `LEFT JOIN`
Slovo `LEFT` (levý) říká databázi: *"Tabulka nalevo (v našem dotazu to jsou `books`) je pro mě ta **hlavní**. Chci z ní vypsat úplně VŠECHNY záznamy bez výjimky."*

* Vezme *Pána prstenů*, najde kategorii 1 ➡️ **Vypíše ji.**
* Vezme *Orient expres*, najde kategorii 2 ➡️ **Vypíše ji.**
* Vezme *Můj tajný deník*, vidí prázdno. Podívá se do kategorií a nic nenajde. Ale protože ví, že Knihy jsou ta hlavní (levá) tabulka, tak knihu **nevyhodí**. Vypíše ji, a místo názvu kategorie vrátí prázdnou hodnotu (`NULL`).

*Výsledek na webu:* Uživatel uvidí všechny tři knihy. U prvních dvou bude vypsaná kategorie a u té třetí se uplatní naše PHP pojistka a vypíše se náhradní text "Nezařazeno". 

**Shrnutí:** `LEFT JOIN` používáme všude tam, kde chceme vypsat hlavní záznamy (knihy) bez ohledu na to, zda k nim existují doplňková data v jiné tabulce (kategorie). Zabraňujeme tím nechtěnému mizení dat z aplikace. 