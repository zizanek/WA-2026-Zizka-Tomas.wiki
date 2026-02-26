# Úvod do Tailwind CSS

Tailwind CSS je tzv. **utility-first** CSS framework. Na rozdíl od Bootstrapu, který vám dává hotové komponenty (jako tlačítka nebo karty), Tailwind poskytuje "nízkoúrovňové" stavební kostky (utility třídy), ze kterých si postavíte vlastní design přímo v HTML.

---

## Proč používat Tailwind?

1. **Rychlost vývoje:** Nemusíte neustále přepínat mezi HTML a CSS souborem. Vše stylujete přímo u elementu.
2. **Konec vymýšlení názvů:** Už žádné `.article-wrapper-inner-final`. Používáte standardizované třídy.
3. **Udržitelnost:** Když smažete kus HTML, nezůstane vám v projektu žádný zbytečný CSS kód.
4. **Responzivita v základu:** Mobilní verze se tvoří pomocí jednoduchých předpon jako `md:` nebo `lg:`.

---

## Porovnání přístupů

### Tradiční CSS
**HTML:**
```html
<div class="card">
  <p class="text">Ahoj světe</p>
</div>