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
* **Příklad z reálného života:** Už jsi v budově (prošel jsi recepcí), ale tvá čipová karta tě pustí jen do tvé kanceláře, nikoliv do serverovny.

---

## Implementace přihlašování (Část 1: Databáze a Model)



Abychom mohli v aplikaci rozlišovat uživatele a evidovat, kdo jakou knihu přidal, musíme naši aplikaci naučit pracovat s uživatelskými účty. 

V této první fázi připravíme databázi a vytvoříme vrstvu Modelu, která s ní bude komunikovat. Zásadním pravidlem moderního webu je: **Hesla se do databáze nikdy neukládají v čistém textu!** Budeme je muset takzvaně "zahashovat" (zašifrovat jednosměrnou funkcí).

### Krok 1: Úprava databáze (SQL)

Otevřete si váš databázový nástroj (např. PhpMyAdmin) a nad vaší databází spusťte následující SQL příkazy. 

Nejprve vytvoříme zcela novou tabulku `users`:

```sql
CREATE TABLE `users` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `username` varchar(50) NOT NULL,
  `email` varchar(100) NOT NULL,
  `password` varchar(255) NOT NULL, -- Zde bude dlouhý hash hesla
  `created_at` datetime DEFAULT current_timestamp(),
  PRIMARY KEY (`id`),
  UNIQUE KEY `email` (`email`) -- Každý email může být v DB jen jednou
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_czech_ci;