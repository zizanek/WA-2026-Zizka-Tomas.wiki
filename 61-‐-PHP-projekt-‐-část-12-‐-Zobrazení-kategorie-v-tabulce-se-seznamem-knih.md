# Zobrazení kategorie v tabulce se seznamem knih

## Zobrazení kategorie v seznamu knih (SQL JOIN)

V jednom z předchozím kroku jsme udělali skok v architektuře naší databáze. Přestali jsme uživatelům dovolovat psát kategorie ručně jako text a nahradili jsme je číselným odkazem (cizím klíčem) do naší nové tabulky `categories`. Tím jsme databázi zrychlili, zmenšili a zamezili překlepům. 

**Má to ale jeden háček:** Pokud bychom nyní kategorii vypsali do našeho seznamu knih, uživateli se místo hezkého názvu *"Sci-Fi a Fantasy"* zobrazí pouhé číslo *"2"*. A běžný uživatel číselným kódům nerozumí.

V této závěrečné části tutoriálu se proto naučíme jednu z nejdůležitějších technik relačních databází: **Spojování tabulek pomocí příkazu SQL JOIN**. Ukážeme si, jak databázi pomocí jediného dotazu říct: *"Vezmi tuto knihu, podívej se na její číslo kategorie, sama si podle něj najdi správný text v tabulce kategorií a vrať nám to celé jako jeden, pro člověka srozumitelný balíček dat."*