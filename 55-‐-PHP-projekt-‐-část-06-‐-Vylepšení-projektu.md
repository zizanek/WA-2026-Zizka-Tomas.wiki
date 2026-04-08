## Sdílené šablony (Layouts): Hlavička a Patička

V naší aplikaci se nyní nachází několik pohledů (seznam, přidání, úprava), ale všechny obsahují téměř identický HTML kód pro úvodní deklarace, hlavičku (navigaci) a patičku. Pokud bychom nyní chtěli do menu přidat nový odkaz, museli bychom ho ručně kopírovat do všech souborů. To je velmi nepraktické a náchylné k chybám.

Řešením je vyčlenit tyto společné části do samostatných souborů a v našich pohledech je pouze "na čtení" vkládat. Zároveň do sdílené hlavičky přesuneme logiku pro zobrazování **Flash zpráv**, díky čemuž budou notifikace automaticky fungovat úplně všude!

### Krok 1: Vytvoření sdílené hlavičky (`header.php`)

Otevřeme soubor `public/index.php` a hned pod otevírací `<?php` přidáme:

```php

```

---