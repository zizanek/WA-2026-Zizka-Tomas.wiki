# Jednotka `fr` v CSS Gridu

Jednotka **`fr`** (fractional unit – zlomková jednotka) je specifický rozměr používaný výhradně v modulu **CSS Grid Layout**. Reprezentuje podíl volného prostoru v kontejneru mřížky.

---

## Hlavní výhody
* **Automatický výpočet:** Nemusíme počítat procenta (`%`).
* **Respektuje mezery:** Automaticky odečítá šířku definovanou v `gap`.
* **Flexibilita:** Skvěle spolupracuje s fixními jednotkami (px, rem).

---

## Příklady použití

### 1. Rovnoměrné rozdělení (Sloupce 1:1:1)
Tento zápis vytvoří tři stejně široké sloupce.
```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}
```

### 2. Kombinace poměrů (Sloupce 2:1)

První sloupec bude dvakrát širší než druhý.
```css
.container {
    display: grid;
    grid-template-columns: 2fr 1fr;
}
```

### 3. Mix s fixní šířkou
První sloupec má pevně 200px, zbytek se rozdělí mezi zbývající sloupce.
```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 2fr;
}
```