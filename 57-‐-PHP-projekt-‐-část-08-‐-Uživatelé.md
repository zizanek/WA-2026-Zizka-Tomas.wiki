Přihlašování (autentizace) a řízení přístupu (autorizace – kdo může jakou knihu upravovat)

## Autentizace a Autorizace

Tyto dva klíčové pojmy musíme často ve webových aplikacích řešit (a obecně při vývoji softwaru). Jedná se o dvě dlišné fáze zabezpečení, které spolu ale souvisí.

### 1. Autentizace (Authentication) = "Kdo jsme?"
Autentizace je proces **ověření identity**. Aplikace zjišťuje, zda je uživatel skutečně tím, za koho se vydává.

* **Jak to funguje:** Uživatel zadá svůj e-mail a heslo. Aplikace zkontroluje v databázi, zda se zadaný e-mail shoduje a zda sedí hash hesla. Pokud ano, uživatel je *autentizován* (přihlášen).
* **Příklad z reálného života:** Příchod na recepci budovy, kde ukážeme svou občanku, aby recepční věděla, jak se jmenujeme.

### 2. Autorizace (Authorization) = "Co tu smíme dělat?"
Autorizace nastává vždy až *po* úspěšné autentizaci. Je to proces **ověření/udělení oprávnění**. Aplikace zjišťuje, zda má přihlášený uživatel právo provést konkrétní akci.

* **Jak to funguje:** Aplikace se podívá na roli uživatele (např. běžný čtenář vs. administrátor) nebo na to, komu patří daný záznam. Může běžný uživatel smazat cizí knihu? Nemůže, nemá k tomu *autorizaci*. Může upravit svou vlastní knihu? Ano, k tomu autorizován je.
* **Příklad z reálného života:** Už jsme v budově (prošli jsme recepcí), ale naše čipová karta nás pustí jen do naší kanceláře, nikoliv do serverovny.

---

## Implementace přihlašování (Část 1: Databáze a Model)

Abychom mohli v aplikaci rozlišovat uživatele a evidovat, kdo jakou knihu přidal, musíme naši aplikaci naučit pracovat s uživatelskými účty. 

V této první fázi připravíme databázi a vytvoříme vrstvu Modelu, která s ní bude komunikovat. Zásadním pravidlem moderního webu je: **Hesla se do databáze nikdy neukládají v čistém textu!** Budeme je muset takzvaně "zahashovat" (zašifrovat jednosměrnou funkcí).

### Krok 1: Úprava databáze (SQL)

Otevřeme si náš databázový nástroj (např. PhpMyAdmin) a nad naší databází spustíme následující SQL příkazy. 

Nejprve vytvoříme zcela novou tabulku `users`:

```sql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,       -- Přihlašovací jméno (např. 'tomas99')
  `email` varchar(100) NOT NULL,
  `password` varchar(255) NOT NULL,      -- Zde bude dlouhý hash hesla
  `first_name` varchar(50) DEFAULT NULL, -- Křestní jméno (náhrada za 'name')
  `last_name` varchar(50) DEFAULT NULL,  -- Příjmení (náhrada za 'surname')
  `nickname` varchar(50) DEFAULT NULL,   -- Zobrazovaná přezdívka
  `created_at` datetime DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`)           -- Každý email může být v DB jen jednou
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_czech_ci;
```

Následně musíme upravit naši stávající tabulku books. Vzhledem k tomu, že v ní už máme od začátku připravené sloupce `created_by` a `updated_by`, nemusíme žádný nový sloupec přidávat. Místo toho pouze tyto existující sloupce nastavíme jako **Cizí klíče (Foreign Keys)**, které budou bezpečně odkazovat na ID konkrétního uživatele (toho, kdo knihu do systému přidal, a toho, kdo ji naposledy upravil):

```sql
-- Vytvoření relací (Cizích klíčů) pro již existující sloupce created_by a updated_by
ALTER TABLE `books`
ADD CONSTRAINT `fk_book_created_by` FOREIGN KEY (`created_by`) REFERENCES `users`(`id`) ON DELETE SET NULL ON UPDATE CASCADE,
ADD CONSTRAINT `fk_book_updated_by` FOREIGN KEY (`updated_by`) REFERENCES `users`(`id`) ON DELETE SET NULL ON UPDATE CASCADE;
```

Díky nastavení `ON DELETE SET NULL` se stane to, že pokud bys někdy v budoucnu smazal uživatele z databáze, jeho knihy nezmizí s ním (což by mohlo rozbít katalog), ale u jeho knih se do těchto sloupců zapíše prázdná hodnota (NULL).

#### Teoretická odbočka: Co se stane, když smažeme autora? (Referenční integrita)

Při propojování tabulek pomocí Cizích klíčů (Foreign Keys) musíme databázi říct, jak se má zachovat, když se pokusíme smazat "rodičovský" záznam (v našem případě Uživatele), na který už odkazují nějaké "dětské" záznamy (Knihy). 

Databáze nám nabízí tři hlavní ochranné strategie (chování při smazání – `ON DELETE`):

1. **`ON DELETE SET NULL` (Nastavení na prázdnou hodnotu)**
   * *Jak to funguje:* Smažete uživatele, ale jeho knihy v databázi zůstanou. Do sloupce `created_by` se pouze automaticky zapíše `NULL` (hodnota odstraněna / neznámý autor).
   * *Kdy použít:* **Toto je náš případ!** Nechceme, aby smazáním čtenářského nebo administrátorského účtu zmizely z katalogu reálné knihy.

2. **`ON DELETE CASCADE` (Kaskádové smazání)**
   * *Jak to funguje:* Smažete uživatele a databáze funguje jako domino – okamžitě a nenávratně smaže i úplně všechny knihy, které měl tento uživatel u sebe zapsané.
   * *Kdy použít:* U striktních závislostí. Například pokud byste mazali samotnou Knihu, chtěli byste kaskádově smazat i všechny její recenze. Bez knihy nedávají její recenze žádný smysl.

3. **`ON DELETE RESTRICT` nebo `NO ACTION` (Zabránění smazání)**
   * *Jak to funguje:* Databáze vás **nenechá** uživatele vůbec smazat, dokud má u sebe v tabulce zapsanou alespoň jednu knihu. Vyhodí SQL chybu.
   * *Kdy použít:* Pokud chcete maximální bezpečnost dat a nutíte administrátora, aby nejprve knihy ručně přepsal na jiného uživatele (nebo je smazal), a teprve s "čistým štítem" mu dovolíte smazat daného uživatele.
