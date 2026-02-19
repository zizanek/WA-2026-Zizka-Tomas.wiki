# Jednotka `fr` v CSS Gridu

Jednotka **`fr`** (fractional unit – zlomková jednotka) je specifický rozměr používaný výhradně v modulu **CSS Grid Layout**. Reprezentuje podíl volného prostoru v kontejneru mřížky.

---

## 💡 Hlavní výhody
* **Automatický výpočet:** Nemusíte počítat procenta (`%`).
* **Respektuje mezery:** Automaticky odečítá šířku definovanou v `gap`.
* **Flexibilita:** Skvěle spolupracuje s fixními jednotkami (px, rem).

---

## 🛠️ Příklady použití

### 1. Rovnoměrné rozdělení (Sloupce 1:1:1)
Tento zápis vytvoří tři stejně široké sloupce.
```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
}