## Sdílené šablony (Layouts)

Abychom uživateli mohli zobrazit výsledek jeho akce (např. zelenou zprávu "Kniha uložena" nebo červenou "Chyba"), použijeme k přenosu dat mezi stránkami tzv. Sessions (relace).

### Krok 1: 
Abychom mohli se superglobálním polem `$_SESSION` pracovat, musíme ho v aplikaci "nastartovat". Dělá se to vždy na úplném začátku hlavního vstupního bodu.

Otevřeme soubor `public/index.php` a hned pod otevírací `<?php` přidáme:

```php

```

---