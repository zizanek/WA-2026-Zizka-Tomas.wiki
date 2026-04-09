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

_Souvislost s designem - platí pro projekt vyučujícího: Nezapomenout upravit barvu textu v book_edit.php z text-blue-400 na text-emerald-400, abychom dodrželi barevné kódování šablony!_

---

### TO-DO: Krok 5: Zobrazení a zachování existujících obrázků při editaci
Když upravujeme existující knihu, musíme uživateli přehledně vypsat, jaké soubory už k ní má nahrané. Zároveň musíme v naší aplikaci ošetřit situaci, aby se tyto původní obrázky z databáze nesmazaly v případě, že uživatel při úpravě textů žádné nové fotky nenahraje.

**Nyní se to takto děje.**

**Úkol pro studenty:** Pokuste se tento problém vyřešit. Kde všude musíme udělat změny?