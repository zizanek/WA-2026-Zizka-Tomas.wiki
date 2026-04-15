Přihlašování (autentizace) a řízení přístupu (autorizace – kdo může jakou knihu upravovat)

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