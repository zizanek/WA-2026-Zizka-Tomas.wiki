## Sdílené šablony (Layouts): Hlavička a Patička

V naší aplikaci se nyní nachází několik pohledů (seznam, přidání, úprava), ale všechny obsahují téměř identický HTML kód pro úvodní deklarace, hlavičku (navigaci) a patičku. Abychom se neopakovali (princip DRY) a usnadnili si budoucí úpravy (např. přidání odkazů pro přihlášené uživatele), vyčleníme tyto společné části do samostatných souborů.

Zároveň do sdílené hlavičky přesuneme logiku pro zobrazování **Flash zpráv**, díky čemuž budou notifikace automaticky fungovat úplně všude.

### Krok 1: Vytvoření sdílené hlavičky (`header.php`)

Ve složce `app/views/` vytvoříme novou podsložku `layout` a v ní soubor **`header.php`** (celá cesta tedy bude `app/views/layout/header.php`).

Do tohoto souboru vložíme začátek HTML, navigaci a také kontejner pro výpis zpráv ze Session:

```phtml
<!DOCTYPE html>
<html lang="cs" class="h-full">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <title>Knihovna - Výuková aplikace</title>
</head>
<body class="bg-[#1a1c1e] text-slate-200 min-h-screen font-sans flex flex-col">

    <header class="bg-gradient-to-b from-slate-700 to-slate-900 border-b border-slate-600 shadow-xl">
        <div class="container mx-auto px-6 py-4 flex flex-col md:flex-row justify-between items-center">
            <h1 class="text-2xl font-bold tracking-tight text-white uppercase italic">
                Aplikace <span class="text-blue-400">Knihovna</span>
            </h1>
            
            <nav class="mt-4 md:mt-0">
                <ul class="flex space-x-6">
                    <li>
                        <a href="<?= BASE_URL ?>/index.php" class="hover:text-blue-400 transition-colors font-medium">Seznam knih</a>
                    </li>
                    <li>
                        <a href="<?= BASE_URL ?>/index.php?url=book/create" class="bg-blue-600 hover:bg-blue-500 text-white px-4 py-2 rounded-md transition-all shadow-inner border border-blue-500">
                            + Přidat knihu
                        </a>
                    </li>
                </ul>
            </nav>
        </div>
    </header>

    <div class="container mx-auto px-6 pt-8">
        <?php if (isset($_SESSION['messages']) && !empty($_SESSION['messages'])): ?>
            <div class="space-y-3">
                <?php foreach ($_SESSION['messages'] as $type => $messages): ?>
                    <?php 
                        $styles = [
                            'success' => 'bg-emerald-900/30 border-emerald-500 text-emerald-400',
                            'error'   => 'bg-rose-900/30 border-rose-500 text-rose-400',
                            'notice'  => 'bg-amber-900/30 border-amber-500 text-amber-400',
                        ];
                        $style = $styles[$type] ?? 'bg-slate-800 border-slate-500 text-slate-300';
                    ?>
                    <?php foreach ($messages as $message): ?>
                        <div class="<?= $style ?> border-l-4 p-4 rounded-r-lg shadow-md animate-fade-in">
                            <p class="font-semibold text-sm italic"><?= htmlspecialchars($message) ?></p>
                        </div>
                    <?php endforeach; ?>
                <?php endforeach; ?>
                <?php unset($_SESSION['messages']); ?>
            </div>
        <?php endif; ?>
    </div>
```

---

### Krok 2: Vytvoření sdílené patičky (`footer.php`)

Ve stejné složce vytvoříme soubor **`footer.php`** (`app/views/layout/footer.php`). Sem přesuneme uzavření tagu `<main>`, patičku a konec dokumentu:

```phtml
    <footer class="mt-auto border-t border-slate-800 py-8 text-center bg-[#1a1c1e]">
        <p class="text-slate-600 text-sm tracking-widest uppercase italic">&copy; WA 2026 - Výukový projekt v kovovém stylu</p>
    </footer>

</body>
</html>
```
---

### Krok 3: Pročištění samotných pohledů (Příklad)

Nyní můžeme otevřít naše stávající pohledy (např. `books_list.php`,` book_create.php`, `book_edit.php`) a smazat z nich veškerý redundantní kód hlavičky, patičky a výpisu notifikací.

Do každého souboru na první řádek vložíme hlavičku, následně celý obsah zabalíme do tagu <main> a na konec souboru vložíme patičku. Tím zachováme čistou strukturu a editory kódu (IDE) nebudou hlásit chyby.

Takto teď bude vypadat soubor `app/views/books/books_list.php`:

```phtml
<?php require_once '../app/views/layout/header.php'; ?>

<main class="container mx-auto px-6 pb-10 pt-6 flex-grow">
  <div class="flex justify-between items-end mb-6">
      <h2 class="text-3xl font-light tracking-widest text-slate-400 uppercase">Dostupné knihy</h2>
  </div>

  <div class="bg-slate-800/50 border border-slate-700 rounded-xl overflow-hidden shadow-2xl backdrop-blur-sm">
      <?php if (empty($books)): ?>
          <div class="p-10 text-center text-slate-500 italic">
              V databázi se zatím nenachází žádné knihy.
          </div>
      <?php else: ?>
          <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <!-- Kód pro tabulku --> 
              </table>
          </div>
      <?php endif; ?>
  </div>
</main>

<?php require_once '../app/views/layout/footer.php'; ?>
```

Stejný princip aplikujeme (`require_once` nahoře a dole) i na `book_create.php` a `book_edit.php`. Formuláře díky tomu budou obsahovat pouze samotný tag <form> a jeho políčka!

---
---

## Implementace nahrávání obrázků

Zatímco textová data z formuláře nám do PHP "přitečou" v poli `$_POST`, pro fyzické soubory má PHP vyhrazené speciální pole `$_FILES`. Naším cílem je tyto soubory vzít z dočasné paměti serveru, bezpečně je přejmenovat (aby se dvě knihy se stejným názvem obrázku nepřepsaly) a přesunout je do trvalé složky.

Do databáze se pak NEUKLÁDÁ samotný obrázek, ale **pouze textový řetězec s jeho novým názvem**.

### Krok 1: Vytvoření složky pro obrázky

Než začneme programovat, musíme mít na serveru místo, kam budeme soubory fyzicky ukládat. 
Ve složce **`public/`** vytvoříme novou složku s názvem **`uploads`**. Cesta k ní tedy bude `public/uploads/`.
*(Tip pro praxi: Na reálném serveru (hostingu) musí mít tato složka správná práva pro zápis (CHMOD 755 nebo 777), aby do ní mohlo PHP zapisovat).*

### Krok 2: Pomocná metoda pro upload (`BookController.php`)

Abychom si nešpinili metody `store` a `update` desítkami řádků kódu pro nahrávání, vytvoříme si v `BookController.php` (ideálně úplně dole k notifikacím) novou chráněnou metodu, která se o vše postará a vrátí nám jen pole úspěšně nahraných názvů.

```php
    // --- Pomocná metoda pro zpracování nahrávání obrázků ---
    protected function processImageUploads() {
        $uploadedFiles = [];
        
        // Cesta ke složce, kam se budou obrázky fyzicky ukládat (relativně od index.php)
        $uploadDir = __DIR__ . '/../../public/uploads/'; 
        
        // Zkontrolujeme, zda vůbec existuje adresář, pokud ne, vytvoříme ho
        if (!is_dir($uploadDir)) {
            mkdir($uploadDir, 0777, true);
        }

        // Zkontrolujeme, zda byl odeslán alespoň jeden soubor
        if (isset($_FILES['images']) && !empty($_FILES['images']['name'][0])) {
            $fileCount = count($_FILES['images']['name']);

            for ($i = 0; $i < $fileCount; $i++) {
                // Pokud při nahrávání tohoto konkrétního souboru nedošlo k chybě
                if ($_FILES['images']['error'][$i] === UPLOAD_ERR_OK) {
                    
                    $tmpName = $_FILES['images']['tmp_name'][$i];
                    $originalName = basename($_FILES['images']['name'][$i]);
                    // Zjištění koncovky (např. jpg, png)
                    $fileExtension = strtolower(pathinfo($originalName, PATHINFO_EXTENSION));

                    // Můžeme zde přidat i kontrolu povolených formátů (volitelné)
                    $allowedExtensions = ['jpg', 'jpeg', 'png', 'webp', 'gif'];
                    if (!in_array($fileExtension, $allowedExtensions)) {
                        continue; // Přeskočíme nepodporovaný soubor
                    }

                    // 1. Vygenerování unikátního jména pomocí aktuálního času a náhodného řetězce
                    // např: book_64a2b1c_8f2a.jpg
                    $newName = 'book_' . uniqid() . '_' . substr(md5(mt_rand()), 0, 4) . '.' . $fileExtension;
                    $targetFilePath = $uploadDir . $newName;

                    // 2. Fyzický přesun souboru z dočasné paměti do naší složky uploads
                    if (move_uploaded_file($tmpName, $targetFilePath)) {
                        // 3. Uložení POUZE NÁZVU do pole, které pak pošleme databázi
                        $uploadedFiles[] = $newName; 
                    }
                }
            }
        }
        return $uploadedFiles;
    }
```
---

### Krok 3: Napojení do metod `store`a `update`

Nyní najdeme v `BookController.php` naše metody pro ukládání (`store` a `update`). Zhruba v jejich polovině máme připravený "prozatímní zástupce" pole `$uploadedImages = [];`.

Tento prázdný řádek smažeme a nahradíme ho zavoláním výše uvedené metody `processImageUploads()`:

```php
// ... předchozí kód pro získání textových dat z $_POST ...

            $link = htmlspecialchars($_POST['link'] ?? '');
            $description = htmlspecialchars($_POST['description'] ?? '');

            // ZDE JE ZMĚNA: Zavolání metody, která zpracuje soubory v $_FILES
            // Vrátí nám hezké pole s novými názvy (např. ['book_123.jpg', 'book_456.png'])
            $uploadedImages = $this->processImageUploads(); 

            // 2. Komunikace s databází a modelem
            require_once '../app/models/Database.php';

            // ... zbytek kódu zůstává beze změny ...
```
_(Nezapomeneme tuto změnu provést v obou metodách – `store` i `update`!)_

---

### Krok 4: Vylepšení UX: Zobrazení vybraných obrázků ve formuláři

Když jsme pro nahrávání souborů vytvořili vlastní moderní design (tzv. "Dropzone" pole) a skryli původní prvek prohlížeče, ztratili jsme tím automatickou textovou odezvu. Uživatel po výběru fotek nevidí, že se skutečně něco stalo.

Tento problém se ve webovém vývoji vždy řeší pomocí jednoduchého JavaScriptu, který "naslouchá" změnám na skrytém inputu a po výběru souborů aktualizuje text na obrazovce.

#### Úprava HTML v šablonách
Otevřeme soubory **`app/views/books/book_create.php`** a **`app/views/books/book_edit.php`**. 

Najdeme část formuláře pro nahrávání obrázků. Upravíme nadpis a přidáme textovým prvkům `id`, aby je náš JavaScript mohl snadno najít:

```html
<div class="md:col-span-2">
    <label class="block text-xs font-semibold text-slate-400 mb-2 uppercase tracking-wider">Obrázky knihy</label>
    <div class="w-full">
        <label for="images" class="flex flex-col items-center justify-center w-full h-24 border-2 border-slate-600 border-dashed rounded-lg cursor-pointer bg-slate-800/30 hover:bg-slate-700/50 hover:border-blue-400 transition-colors">
            <div class="flex flex-col items-center justify-center pt-5 pb-6">
                <span id="file-title" class="text-sm text-slate-400 font-semibold">Klikni pro výběr souborů</span>
                <span id="file-info" class="text-xs text-slate-500 mt-1 text-center px-4">Žádné soubory nebyly vybrány</span>
            </div>
            <input type="file" id="images" name="images[]" multiple accept="image/*" class="hidden">
        </label>
    </div>
</div>
```

#### Přidání JavaScriptu

Na úplný konec obou souborů (klidně těsně pod formulář, ale před `</main>`) vložíme tento krátký skript.

Tento kód počká, až uživatel vybere soubory. Pokud vybere jeden, vypíše jeho jméno. Pokud jich vybere více, vypíše jejich celkový počet.

```javascript
<script>
    // Najdeme naše HTML prvky podle ID
    const fileInput = document.getElementById('images');
    const fileTitle = document.getElementById('file-title');
    const fileInfo = document.getElementById('file-info');

    // Posloucháme událost 'change' (změna hodnoty v inputu)
    fileInput.addEventListener('change', function(event) {
        const files = event.target.files;
        
        if (files.length === 0) {
            // Uživatel výběr zrušil
            fileTitle.textContent = 'Klikněte pro výběr souborů';
            fileTitle.className = 'text-sm text-slate-400 font-semibold';
            fileInfo.textContent = 'Žádné soubory nebyly vybrány';
        } else if (files.length === 1) {
            // Vybrán 1 soubor - ukážeme jeho název
            fileTitle.textContent = 'Soubor připraven';
            fileTitle.className = 'text-sm text-blue-400 font-bold';
            fileInfo.textContent = files[0].name;
        } else {
            // Vybráno více souborů - ukážeme počet
            fileTitle.textContent = 'Soubory připraveny';
            fileTitle.className = 'text-sm text-blue-400 font-bold';
            fileInfo.textContent = 'Vybráno celkem: ' + files.length + ' souborů';
        }
    });
</script>
```

---

### TO-DO: Krok 5: Zobrazení a zachování existujících obrázků při editaci
Když upravujeme existující knihu, musíme uživateli přehledně vypsat, jaké soubory už k ní má nahrané. Zároveň musíme v naší aplikaci ošetřit situaci, aby se tyto původní obrázky z databáze nesmazaly v případě, že uživatel při úpravě textů žádné nové fotky nenahraje.

**Nyní se to takto děje.**

**Úkol pro studenty:** Pokuste se tento problém vyřešit. Kde všude musíme udělat změny?