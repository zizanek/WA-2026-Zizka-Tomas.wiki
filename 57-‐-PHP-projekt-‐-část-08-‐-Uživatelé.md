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

---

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

---

### Krok 2: Vytvoření Modelu uživatele (`User.php`)

Ve složce `app/models/` vytvořte nový soubor `User.php`.

Tento model bude mít na starosti dvě hlavní věci: uložení nového uživatele (registrace) a vyhledání uživatele podle emailu (pro kontrolu při přihlašování).

```php
<?php

class User {
    private PDO $db;

    public function __construct(PDO $db) {
        $this->db = $db;    
    }

    // 1. Registrace nového uživatele (nyní přijímá i jméno, příjmení a přezdívku)
    public function register(
        string $username, 
        string $email, 
        string $password, 
        ?string $firstName = null, 
        ?string $lastName = null, 
        ?string $nickname = null
    ): bool {
        // Kontrola, zda uživatel s tímto emailem už neexistuje
        if ($this->findByEmail($email)) {
            return false; // Email už je zabraný
        }

        // ZABEZPEČENÍ: Vytvoření bezpečného hashe z hesla
        $hashedPassword = password_hash($password, PASSWORD_DEFAULT);

        // SQL dotaz rozšířen o nová pole
        $sql = "INSERT INTO users (username, email, password, first_name, last_name, nickname) 
                VALUES (:username, :email, :password, :first_name, :last_name, :nickname)";
        $stmt = $this->db->prepare($sql);

        return $stmt->execute([
            ':username' => $username,
            ':email' => $email,
            ':password' => $hashedPassword, // Do DB ukládáme hash, nikoliv čisté heslo!
            ':first_name' => $firstName,
            ':last_name' => $lastName,
            ':nickname' => $nickname
        ]);
    }

    // 2. Nalezení uživatele podle emailu (použijeme při přihlašování)
    public function findByEmail(string $email) {
        $sql = "SELECT * FROM users WHERE email = :email";
        $stmt = $this->db->prepare($sql);
        $stmt->execute([':email' => $email]);
        
        // Vrátí pole s daty uživatele, nebo false pokud neexistuje
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
    
    // 3. Získání uživatele podle ID (hodí se pro zobrazení profilu atd.)
    public function findById(int $id) {
        // Zde jsme také přidali nová pole, aby se nám při načtení profilu vypsalo všechno
        $sql = "SELECT id, username, email, first_name, last_name, nickname, created_at FROM users WHERE id = :id";
        $stmt = $this->db->prepare($sql);
        $stmt->execute([':id' => $id]);
        
        return $stmt->fetch(PDO::FETCH_ASSOC);
    }
}
```

***

Tímto máme připravený naprostý základ. Model `User` využívá vestavěnou PHP funkci `password_hash()`, což je moderní standard (automaticky generuje tzv. "salt (sůl)" a šifruje pomocí algoritmu bcrypt/argon2).


---
---

## Implementace přihlašování (Část 2: AuthController)

Abychom uživatelům umožnili se registrovat a přihlašovat, potřebujeme nový kontroler. Ten přijme data z formulářů, bezpečně je ověří přes náš model `User` a v případě úspěchu vytvoří takzvané "přihlášení" – zapíše ID uživatele do globální paměti (Session).

### Krok 1: Vytvoření AuthControlleru (`AuthController.php`)

Ve složce `app/controllers/` vytvoříme nový soubor **`AuthController.php`**.
Vložíme do něj celkem 5 metod: dvě pro zobrazení formulářů (registrace/login), dvě pro jejich zpracování a jednu pro odhlášení.

```php
<?php

class AuthController {

    // 1. Zobrazení registračního formuláře
    public function register() {
        require_once '../app/views/auth/register.php';
    }

    // 2. Zpracování dat z registrace
    public function storeUser() {
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            
            // Očištění textových vstupů
            $username = htmlspecialchars($_POST['username'] ?? '');
            $email = htmlspecialchars($_POST['email'] ?? '');
            $firstName = htmlspecialchars($_POST['first_name'] ?? '');
            $lastName = htmlspecialchars($_POST['last_name'] ?? '');
            $nickname = htmlspecialchars($_POST['nickname'] ?? '');
            
            // Hesla neočišťujeme přes htmlspecialchars, protože by to mohlo rozbít speciální znaky v hesle
            $password = $_POST['password'] ?? '';
            $passwordConfirm = $_POST['password_confirm'] ?? '';

            // Základní validace na straně serveru
            if (empty($username) || empty($email) || empty($password)) {
                $this->addErrorMessage('Vyplňte prosím všechna povinná pole.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/register');
                exit;
            }

            if ($password !== $passwordConfirm) {
                $this->addErrorMessage('Zadaná hesla se neshodují.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/register');
                exit;
            }

            // Napojení na DB a Model
            require_once '../app/models/Database.php';
            require_once '../app/models/User.php';
            
            $db = (new Database())->getConnection();
            $userModel = new User($db);

            // Pokus o uložení do databáze
            if ($userModel->register($username, $email, $password, $firstName, $lastName, $nickname)) {
                $this->addSuccessMessage('Registrace byla úspěšná. Nyní se můžete přihlásit.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/login');
                exit;
            } else {
                $this->addErrorMessage('Uživatel s tímto e-mailem již existuje.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/register');
                exit;
            }
        }
    }

    // 3. Zobrazení přihlašovacího formuláře
    public function login() {
        require_once '../app/views/auth/login.php';
    }

    // 4. Zpracování přihlášení (Ověření hesla)
    public function authenticate() {
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            $email = htmlspecialchars($_POST['email'] ?? '');
            $password = $_POST['password'] ?? '';

            require_once '../app/models/Database.php';
            require_once '../app/models/User.php';
            
            $db = (new Database())->getConnection();
            $userModel = new User($db);

            // Najdeme uživatele podle emailu
            $user = $userModel->findByEmail($email);

            // ZABEZPEČENÍ: Zkontrolujeme, zda uživatel existuje a zda zadané heslo 
            // odpovídá zahašovanému heslu v databázi (pomocí password_verify)
            if ($user && password_verify($password, $user['password'])) {
                
                // ÚSPĚCH: Uložíme si důležitá data do Session
                $_SESSION['user_id'] = $user['id'];
                
                // Uložíme si jméno pro uvítání (přezdívku, nebo uživatelské jméno)
                $_SESSION['user_name'] = !empty($user['nickname']) ? $user['nickname'] : $user['username'];

                $this->addSuccessMessage('Vítejte zpět, ' . $_SESSION['user_name'] . '!');
                header('Location: ' . BASE_URL . '/index.php');
                exit;
                
            } else {
                // CHYBA: Záměrně neříkáme, zda byl špatný email, nebo heslo (bezpečnost!)
                $this->addErrorMessage('Nesprávný e-mail nebo heslo.');
                header('Location: ' . BASE_URL . '/index.php?url=auth/login');
                exit;
            }
        }
    }

    // 5. Odhlášení uživatele
    public function logout() {
        // Vymažeme specifická uživatelská data ze Session
        unset($_SESSION['user_id']);
        unset($_SESSION['user_name']);
        
        $this->addSuccessMessage('Byli jste úspěšně odhlášeni.');
        header('Location: ' . BASE_URL . '/index.php');
        exit;
    }

    // --- Pomocné metody pro notifikace (stejné jako v BookControlleru) ---
    protected function addSuccessMessage($message) {
        $_SESSION['messages']['success'][] = $message;
    }

    protected function addNoticeMessage($message) {
        $_SESSION['messages']['notice'][] = $message;
    }

    protected function addErrorMessage($message) {
        $_SESSION['messages']['error'][] = $message;
    }
}

```

***
*Poznámka k UX a bezpečnosti:* V metodě `authenticate()` záměrně při chybě vypisujeme hlášku "Nesprávný e-mail nebo heslo". Je to dobrá praxe – útočníkovi tak neprozradíme, zda v naší databázi daný e-mail už vůbec existuje, nebo ne.


---
---

## Implementace přihlašování (Část 3: HTML Pohledy)

Nyní vytvoříme uživatelské rozhraní pro registraci a přihlášení. Využijeme sdílenou hlavičku a patičku, takže formuláře krásně zapadnou do celkového designu naší aplikace.

Nejprve si ve složce `app/views/` vytvoříme novou podsložku **`auth`**. Do ní budeme ukládat všechny pohledy týkající se uživatelů.

### Krok 1: Registrační formulář (`register.php`)

Ve složce `app/views/auth/` vytvořte soubor **`register.php`**. 
Formulář obsahuje všechna pole, která jsme si připravili v databázi. Povinná pole jsou označena hvězdičkou.

```php
<?php require_once '../app/views/layout/header.php'; ?>

<main class="container mx-auto px-6 py-10 flex-grow flex items-center justify-center">
    <div class="w-full max-w-2xl">
        <div class="mb-6 text-center">
            <h2 class="text-3xl font-light tracking-widest text-slate-300 uppercase">Nová registrace</h2>
            <p class="text-slate-500 italic mt-2 text-sm">Vytvořte si účet pro správu vašeho knižního katalogu.</p>
        </div>
        
        <div class="bg-slate-800/50 border border-slate-700 rounded-xl shadow-2xl backdrop-blur-sm p-6 md:p-8">
            <form action="<?= BASE_URL ?>/index.php?url=auth/storeUser" method="post">
                
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    <div class="md:col-span-2">
                        <h3 class="text-emerald-400 text-xs font-bold uppercase tracking-widest border-b border-slate-700 pb-2 mb-4">Přihlašovací údaje</h3>
                    </div>

                    <div>
                        <label for="username" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Uživatelské jméno <span class="text-rose-500">*</span></label>
                        <input type="text" id="username" name="username" required 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div>
                        <label for="email" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">E-mail <span class="text-rose-500">*</span></label>
                        <input type="email" id="email" name="email" required 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div>
                        <label for="password" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Heslo <span class="text-rose-500">*</span></label>
                        <input type="password" id="password" name="password" required 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div>
                        <label for="password_confirm" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Potvrzení hesla <span class="text-rose-500">*</span></label>
                        <input type="password" id="password_confirm" name="password_confirm" required 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div class="md:col-span-2 mt-4">
                        <h3 class="text-blue-400 text-xs font-bold uppercase tracking-widest border-b border-slate-700 pb-2 mb-4">Osobní údaje (Volitelné)</h3>
                    </div>

                    <div>
                        <label for="first_name" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Křestní jméno</label>
                        <input type="text" id="first_name" name="first_name" 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div>
                        <label for="last_name" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Příjmení</label>
                        <input type="text" id="last_name" name="last_name" 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div class="md:col-span-2">
                        <label for="nickname" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Zobrazovaná přezdívka</label>
                        <input type="text" id="nickname" name="nickname" placeholder="Jak vám máme v aplikaci říkat?"
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 placeholder-slate-600 focus:outline-none focus:border-blue-500 focus:ring-1 focus:ring-blue-500 transition-colors">
                    </div>

                    <div class="md:col-span-2 mt-6">
                        <button type="submit" 
                                class="w-full bg-gradient-to-r from-blue-600 to-blue-800 hover:from-blue-500 hover:to-blue-700 text-white font-bold py-3 px-4 rounded-md shadow-lg border border-blue-500 transition-all uppercase tracking-widest text-sm">
                            Vytvořit účet
                        </button>
                        <p class="text-center text-slate-500 text-sm mt-4">
                            Už máte účet? <a href="<?= BASE_URL ?>/index.php?url=auth/login" class="text-blue-400 hover:text-white transition-colors">Přihlaste se zde</a>.
                        </p>
                    </div>
                </div>
            </form>
        </div>
    </div>
</main>

<?php require_once '../app/views/layout/footer.php'; ?>
```

### Krok 2: Dynamická navigace (úprava `header.php`)

Když už máme připravenou registraci a náš systém počítá s přihlašováním, musíme tomu přizpůsobit i naši hlavní navigaci. 

Chceme dosáhnout toho, aby:
1. **Host (nepřihlášený uživatel)** viděl tlačítka "Přihlásit" a "Registrace".
2. **Přihlášený uživatel** viděl své jméno, tlačítko "Odhlásit" a hlavně – pouze on uvidí tlačítko "+ Přidat knihu".

Otevřete si soubor **`app/views/layout/header.php`**, najděte blok s navigací (`<nav>...`) a nahraďte ho tímto kódem využívajícím podmínku nad `$_SESSION`:

```php
          <nav class="mt-4 md:mt-0">
                <ul class="flex items-center space-x-6">
                    <li>
                        <a href="<?= BASE_URL ?>/index.php" class="hover:text-blue-400 transition-colors font-medium">Seznam knih</a>
                    </li>

                    <?php if (isset($_SESSION['user_id'])): ?>
                        <li>
                            <a href="<?= BASE_URL ?>/index.php?url=book/create" class="bg-blue-600 hover:bg-blue-500 text-white px-4 py-2 rounded-md transition-all shadow-inner border border-blue-500">
                                + Přidat knihu
                            </a>
                        </li>
                        <li class="text-slate-400 text-sm">
                            Ahoj, <span class="text-white font-semibold tracking-wide"><?= htmlspecialchars($_SESSION['user_name']) ?></span>
                        </li>
                        <li>
                            <a href="<?= BASE_URL ?>/index.php?url=auth/logout" class="text-rose-400 hover:text-white transition-colors text-sm uppercase tracking-wider font-medium">
                                Odhlásit
                            </a>
                        </li>

                    <?php else: ?>
                        <li>
                            <a href="<?= BASE_URL ?>/index.php?url=auth/login" class="hover:text-blue-400 transition-colors font-medium">Přihlásit</a>
                        </li>
                        <li>
                            <a href="<?= BASE_URL ?>/index.php?url=auth/register" class="bg-slate-700 hover:bg-slate-600 text-white px-4 py-2 rounded-md transition-all shadow-inner border border-slate-600">
                                Registrace
                            </a>
                        </li>
                    <?php endif; ?>
                </ul>
            </nav>
```

### Krok 3: Přihlašovací formulář (`login.php`)

Máme hotovou registraci i dynamickou hlavičku, která čeká, až do Session doputuje `user_id`. Nyní musíme vytvořit samotný přihlašovací formulář, který pošle e-mail a heslo k ověření do metody `authenticate`.

Ve složce `app/views/auth/` vytvoříme soubor **`login.php`**.

Tento formulář bude mnohem jednodušší a štíhlejší než ten registrační – potřebujeme už jen e-mail a heslo. Pro vizuální odlišení od registrace můžeme použít například jinak barevnétlačítko:

```php
<?php require_once '../app/views/layout/header.php'; ?>

<main class="container mx-auto px-6 py-10 flex-grow flex items-center justify-center">
    <div class="w-full max-w-md">
        <div class="mb-6 text-center">
            <h2 class="text-3xl font-light tracking-widest text-slate-300 uppercase">Přihlášení</h2>
            <p class="text-slate-500 italic mt-2 text-sm">Vítejte zpět v naší Knihovně.</p>
        </div>
        
        <div class="bg-slate-800/50 border border-slate-700 rounded-xl shadow-2xl backdrop-blur-sm p-6 md:p-8">
            <form action="<?= BASE_URL ?>/index.php?url=auth/authenticate" method="post">
                
                <div class="space-y-6">
                    <div>
                        <label for="email" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">E-mail</label>
                        <input type="email" id="email" name="email" required autofocus
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 transition-colors">
                    </div>

                    <div>
                        <label for="password" class="block text-xs font-semibold text-slate-400 mb-1 uppercase tracking-wider">Heslo</label>
                        <input type="password" id="password" name="password" required 
                               class="w-full bg-slate-900/50 border border-slate-600 rounded-md px-4 py-2 text-slate-200 focus:outline-none focus:border-emerald-500 focus:ring-1 focus:ring-emerald-500 transition-colors">
                    </div>

                    <div class="pt-2">
                        <button type="submit" 
                                class="w-full bg-gradient-to-r from-emerald-600 to-emerald-800 hover:from-emerald-500 hover:to-emerald-700 text-white font-bold py-3 px-4 rounded-md shadow-lg border border-emerald-500 transition-all uppercase tracking-widest text-sm">
                            Přihlásit se
                        </button>
                    </div>
                    
                    <p class="text-center text-slate-500 text-sm border-t border-slate-700 pt-4">
                        Nemáte ještě účet? <a href="<?= BASE_URL ?>/index.php?url=auth/register" class="text-emerald-400 hover:text-white transition-colors">Zaregistrujte se</a>.
                    </p>
                </div>
            </form>
        </div>
    </div>
</main>

<?php require_once '../app/views/layout/footer.php'; ?>
```
Nyní se můžeme zaregistrovat, systém nás následně přesměruje na login stránku, přihlásíme se a vidíme, že se hlavička (navigace) dynamicky změní.

---
Dalším logickým krokem by měla být **autorizace** – tedy úprava `BookControlleru` tak, aby aplikace nedovolila hostům přidávat knihy (i když si ručně změní URL adresu na `book/create`).