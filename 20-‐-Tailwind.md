# Úvod do Tailwind CSS

Tailwind CSS je tzv. **utility-first** CSS framework. Na rozdíl od Bootstrapu, který vám dává hotové komponenty (jako tlačítka nebo karty), Tailwind poskytuje "nízkoúrovňové" stavební kostky (utility třídy), ze kterých si postavíte vlastní design přímo v HTML.

---

## Proč používat Tailwind?

1. **Rychlost vývoje:** Nemusíme neustále přepínat mezi HTML a CSS souborem. Vše se styluje přímo u elementu.
2. **Konec vymýšlení názvů:** Už žádné `.article-wrapper-inner-final`. Používáme standardizované třídy.
3. **Udržitelnost:** Když smažeme kus HTML, nezůstane nám v projektu žádný zbytečný CSS kód.
4. **Responzivita v základu:** Mobilní verze se tvoří pomocí jednoduchých předpon jako `md:` nebo `lg:`.

---

## Porovnání přístupů

### Tradiční CSS
**HTML:**
```html
<div class="card">
  <p class="text">Ahoj světe</p>
</div>
```

```css
.card { background: white; padding: 20px; border-radius: 8px; shadow: 0 4px 6px -1px rgba(0,0,0,0.1); }
.text { font-size: 18px; color: #333; }
```

### Tailwind CSS
```html
<div class="bg-white p-5 rounded-lg shadow-md">
  <p class="text-[18px] text-gray-800">Ahoj světe</p>
</div>
```
---

## Jak začít (nejrychlejší cesta)

- [Get started with Tailwind CSS](https://tailwindcss.com/docs/installation/play-cdn)

Pro výukové účely nebo rychlé prototypy stačí do hlavičky <head> vašeho HTML vložit CDN adresu:
```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

Poznámka: V ostrém provozu se Tailwind instaluje přes nástroj npm, který výsledné CSS optimalizuje a zmenší na minimum.

---
## Užitečné zdroje:
- [Tailwind - oficiální dokumentace](https://tailwindcss.com)
- [Tailwind - playground](https://play.tailwindcss.com/)
- [tailwind-cheat-sheet](https://nerdcave.com/tailwind-cheat-sheet)
- [Tailwind - Responsive design](https://tailwindcss.com/docs/responsive-design)
- [Tailwind - Colors](https://tailwindcss.com/docs/colors)




