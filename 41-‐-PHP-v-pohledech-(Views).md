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

## 2. Alternativní syntaxe pro podmínky a cykly

## 3. Skládání šablon (Include / Require)

## 4. Zlaté pravidlo: Co do View NEPATŘÍ!
