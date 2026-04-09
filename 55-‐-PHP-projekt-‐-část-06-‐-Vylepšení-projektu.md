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

Stejný princip aplikujeme (`require_once` nahoře a dole) i na `book_create.php` a `book_edit.php`. Formuláře díky tomu budou obsahovat pouze samotný tag `<form>` a jeho políčka!

---
---

## Refaktoring: Zavedení DTO (Data Transfer Object)

Jak naše aplikace roste, narážíme na jeden zásadní architektonický problém. Podívejte se do `BookController.php` na volání `store` metody pro uložení knihy:

```php
$isSaved = $bookModel->create(
    $title, $author, $category, $subcategory, 
    $year, $price, $isbn, $description, $link, $uploadedImages
);
```

Předáváme metodě 10 samostatných parametrů! Co se stane, když budeme chtít do databáze přidat další sloupec (např. `publisher` nebo `page`s)? Budeme muset upravit počet parametrů při volání v Kontroleru a následně i definici metody v Modelu. Práce s tolika parametry je nepřehledná a náchylná k chybám (stačí přehodit pořadí dvou proměnných a aplikace se rozbije).

**Řešení**: Zabalíme všechna tato data do jediné "přepravní krabice" – objektu typu DTO (Data Transfer Object) a Modelu předáme pouze tuto jednu krabici.

### Krok 1: Vytvoření třídy `BookDTO`

Ve složce `app/` vytvoříme  novou podsložku `dto` a v ní soubor `BookDTO.php` (cesta: `app/dto/BookDTO.php`).

Tato třída nebude obsahovat žádnou složitou logiku, bude sloužit čistě jako bezpečný nosič dat. Pro jednoduchost použijeme veřejné vlastnosti (public properties).

```php
<?php

class BookDTO {
    public $title;
    public $author;
    public $isbn;
    public $category;
    public $subcategory;
    public $year;
    public $price;
    public $link;
    public $description;
    public $images;

    // Konstruktor naplní objekt daty hned při jeho vytvoření
    public function __construct($data) {
        $this->title = $data['title'] ?? '';
        $this->author = $data['author'] ?? '';
        $this->isbn = $data['isbn'] ?? '';
        $this->category = $data['category'] ?? '';
        $this->subcategory = $data['subcategory'] ?? '';
        $this->year = $data['year'] ?? 0;
        $this->price = $data['price'] ?? 0;
        $this->link = $data['link'] ?? '';
        $this->description = $data['description'] ?? '';
        $this->images = $data['images'] ?? [];
    }
}
```
### Krok 2: Úprava Modelu (Book.php)
**POkračovat s tímto vylepšením budeme na cvičení 16.4.2026.**