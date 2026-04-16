# PHP v Pohledech (Views): Jak psát čisté šablony

Když píšeme kód v Kontroleru nebo Modelu, tvoříme "mozek" aplikace – pracujeme s objekty, polemi, databází a složitou logikou. Pohledy (Views) mají ale úplně jiný úkol. Jejich jedinou prací je **vzít připravená data a hezky je zobrazit uživateli**.

Proto v pohledech používáme PHP trochu jinak – spíše jako takové "lepidlo" uvnitř HTML struktury. Níže si ukážeme základní pravidla a postupy, které v naší aplikaci dodržujeme, abychom udrželi kód čistý a přehledný.

## 1. Rychlý výpis dat (Zkrácené Echo)

Když chceme do HTML vypsat hodnotu nějaké proměnné, můžeme použít klasický zápis `<?php echo $promenna; ?>`. V šablonách ale pro větší přehlednost používáme tzv. **zkrácený zápis echa**: `<?= $promenna ?>`.

Zároveň si dáváme obrovský pozor na bezpečnost. Jakýkoliv text, který nám do aplikace zadal uživatel, musíme před výpisem do HTML takzvaně "očistit", aby nám do stránky nikdo nepropašoval škodlivý kód (tzv. XSS útok). Používáme k tomu vždy funkci `htmlspecialchars()`.

**Jak to u nás vypadá v praxi:**

```php
<h2><?php echo $book['title']; ?></h2>

<h2><?= htmlspecialchars($book['title']) ?></h2>
```


## 2. Alternativní syntaxe pro podmínky a cykly

V klasickém PHP kódu jsme zvyklí ohraničovat bloky kódu (u podmínek `if` nebo cyklů `foreach`) pomocí složených závorek `{ ... }`. Pokud bychom to ale dělali v HTML šabloně, rychle bychom se v závorkách ztratili a nevěděli, která kterou uzavírá.

Proto v pohledech používáme takzvanou **alternativní syntaxi**. Místo otevírací závorky `{` napíšeme dvojtečku `:` a místo zavírací závorky `}` použijeme klíčové slovo `endif;` nebo `endforeach;`.

**Ukázka s podmínkou (if / else):**

```php
<?php if (empty($books)): ?>
    <p>V databázi nejsou žádné knihy.</p>
<?php else: ?>
    <p>Zde je váš seznam knih:</p>
<?php endif; ?>
```

**Ukázka s cyklem (foreach):**

```php
<ul>
    <?php foreach ($books as $book): ?>
        <li><?= htmlspecialchars($book['title']) ?></li>
    <?php endforeach; ?>
</ul>
```

*Díky tomuto zápisu na první pohled vidíme, kde blok začíná a kde končí, i když je mezi tím spousta HTML značek.*

## 3. Skládání šablon (Include / Require)

Abychom neopakovali stejný kód (hlavičku s navigací a patičku) v každém pohledu znovu a znovu, přesunuli jsme tyto části do samostatných souborů (`header.php` a `footer.php`). 

V samotném pohledu pak tyto kousky skládáme dohromady pomocí funkce `require_once`. Tím si udržujeme v jednotlivých souborech pouze ten obsah, který je pro danou stránku unikátní.

```php
<?php require_once '../app/views/layout/header.php'; ?>

<main>
    <h1>Seznam knih</h1>
    </main>

<?php require_once '../app/views/layout/footer.php'; ?>
```

## 4. Zlaté pravidlo: Co do View NEPATŘÍ!

Pohled je "hloupý". Neměl by vůbec vědět, jak aplikace funguje na pozadí. V našich pohledech proto **nikdy neděláme** následující věci:

* 🚫 **Nepřipojujeme se k databázi:** Ve View se nikdy nevolá SQL dotaz ani nevytváří instance třídy `Database`. Všechna data k nám musí "přitéct" už hotová z Kontroleru.
* 🚫 **Neměníme data:** Ve View pouze čteme. Pokud potřebujeme sečíst ceny všech knih nebo je nějak seřadit, uděláme to v Modelu nebo Kontroleru, do View už pošleme jen hotový výsledek.
* 🚫 **Nezpracováváme formuláře:** Nesmí tu být žádné `$_POST` ani přesměrovávání (`header('Location: ...')`).