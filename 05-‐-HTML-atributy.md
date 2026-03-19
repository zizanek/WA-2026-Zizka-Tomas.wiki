# HTML atributy
HTML atributy jsou vlastnosti elementů, které upřesňují jejich chování, vzhled nebo způsob zpracování dat. Zapisují se přímo do otevírací značky HTML tagu.

---

## Nejčastější HTML atributy pro formuláře

Níže jsou uvedeny základní HTML atributy, které se často používají při práci s formuláři:

### `<form>`
- `action` – URL adresa, kam se odešlou data formuláře  
- `method` – způsob odeslání dat:
  - `GET` → data jsou viditelná v URL (např. vyhledávání)
    -  `method="get"`
    -  PHP: `$_GET`
  - `POST` → data se posílají skrytě v requestu/těle požadavku (běžné pro formuláře)
    - `method="post"`
    - PHP: `$_POST`


### `<label>`
- `for` – propojení s `id` konkrétního inputu (zlepšuje UX i přístupnost)

### `<input>`
- `type` – určuje typ vstupu (např. `text`, `number`)
- `id` – unikátní identifikátor prvku (propojení s `<label>`)
- `name` – název pole, pod kterým se na server odesílá jeho hodnota (důležité pro PHP) - např. `$_POST['title']`
- `required` – pole je povinné (HTML validace na straně klienta)

### `<button>`
- `type` – typ tlačítka (např. `submit` pro odeslání formuláře)

---

## Příklad z praxe

```html
<form action="" method="post">
    <input type="text" id="title" name="title" required>
</form>
```

## Poznámky

- Atribut `name` je klíčový pro backend (bez něj data nepřijdou do PHP).
- Atribut `id` slouží hlavně pro frontend (label, JS, CSS).
- Atribut `required` je pouze klientská validace – vždy je nutné validovat i na serveru.

---

## Další časté HTML atributy

### Obecné (globální)
- `class` – přiřazení CSS tříd (pro stylování / JS)
- `id` – unikátní identifikátor prvku
- `style` – inline CSS styl
- `title` – tooltip (text po najetí myší)

### `<input>` (další užitečné)
- `placeholder` – nápověda v poli
- `value` – výchozí hodnota pole
- `min` / `max` – minimální / maximální hodnota (např. u number)
- `step` – krok (např. po 1, 0.1…)
- `readonly` – pole nelze upravovat
- `disabled` – pole je neaktivní (neodesílá se)
- `maxlength` – maximální počet znaků

### `<form>` (další)
- `autocomplete` – zapnutí/vypnutí našeptávání (`on` / `off`)
- `novalidate` – vypnutí HTML validace
- `enctype` – typ kódování dat při odesílání formuláře:
  - `application/x-www-form-urlencoded` (výchozí)
  - `multipart/form-data` → nutné pro upload souborů (`<input type="file">`)

### `<button>` / `<input type="submit">`
- `disabled` – tlačítko nelze použít


### `<a>` (odkazy)
- `href` – cílová URL
- `target` – kde se otevře (`_blank`, `_self`)
- `rel` – vztah (např. `noopener`, `nofollow`)

### `<img>`
- `src` – cesta k obrázku
- `alt` – alternativní text (důležitý pro přístupnost)
- `width` / `height` – rozměry


### Poznámky
- `disabled` prvky se **neodesílají** na server  
- `readonly` se odesílá, ale nejde měnit  
- `class` a `id` jsou klíčové pro CSS a JavaScript





