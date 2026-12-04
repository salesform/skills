# Terméklista és Termékszerkesztő Referencia (`/admin/products`, `/admin/product`)

## 1. Terméklista (`/admin/products`)

* **Oldalcím / fejléc**: `Termék + Ajánlatok`
* **Új termék gomb**: `Új Termék` (`href="/admin/product"`)
* **DataTables vezérlők**:
  * Sorok száma: `Mutass [10 | 25 | 50 | Összes] rekordot oldalanként` (alapértelmezett: `50`).
  * Keresés: `Keresés:` szövegmező (szűri a teljes táblázatot).
  * Oszlopok: `(index)`, `Termék Neve`, `Ára`, `Link`, `Műveletek`, `Rendelhető`, `Sötét Mód`, `Teszt Mód`.

### Fix rendelési link és iFrame URL kinyerése vágólap nélkül

* A `Link` oszlopban megjelenik a kék **`Másolás`** gomb (`button#copy.btn.btn-info.btn-sm.copylink`), majd mellette a csupasz `<slug>` szöveg.
* A teljes fizetési link a `data-clipboard-text` attribútumban van:
  * `https://{salesform_domain}/t/r/<slug>`
* A beágyazható iFrame link (`https://{salesform_domain}/t/e/<slug>`) a műveletek közt lévő `.iframecode` gomb `data-link` attribútumából olvasható ki.

### Sor műveletek (`Műveletek` oszlop)

| Művelet | Osztály / ikon | Cél / modal |
| :--- | :--- | :--- |
| Szerkesztés | `.editprod`, `fa-edit` | `/admin/product/<id>` |
| Duplikálás | `fa-copy` | `/admin/products/copy-<id>` |
| Előnézet | `fa-eye`, `target="_blank"` | `/t/r/<slug>` |
| iFrame Beágyazás | `.iframecode`, `fa-code` | `#iframe-code` modal (`data-link="https://{domain}/t/e/<slug>"`) |
| Termék megosztás | `.sharing`, `fa-share-nodes` | `#sharing` modal (`data-link="<slug>"`) |
| Törlés (veszélyes!) | `fa-trash` | `#confirm-delete` modal (`data-href="/admin/products/del-<id>"`) |

### Azonnali kapcsolók (utolsó 3 oszlop)

> **Figyelem:** Ezek a kapcsolók külön `Mentés` nélkül, azonnal hatnak! Ne kapcsold át őket jóváhagyás nélkül.

* `Rendelhető` (`#switch<id>act`): `Igen` / `Nem`
* `Sötét Mód` (`#switch<id>dark`): `Be` / `Ki`
* `Teszt Mód` (`#switch<id>`): `Teszt` / `Éles`

---

## 2. Termékszerkesztő (`/admin/product` és `/admin/product/<id>`)

Az oldal **SmartWizard** 4 füles felületet használ. Mindig kattints rá a célfül `a[href="#..."]` linkjére, mielőtt az adott fül mezőit olvasod vagy módosítod!

* **Mentés és navigáció** (két azonos toolbar: közvetlenül a fülek alatt jobb oldalon és az oldal alján):
  * `Vissza` (`.sw-btn-prev`), `Tovább` (`.sw-btn-next`)
  * **`Mentés`** (`input[type="submit"][name="submit_btn"].btn.btn-danger.save`)
* **Rejtett azonosító mező**: `input[type="hidden"][name="id"]`

---

### 2.1. Fül 1: `Termék Adatok` (`a[href="#product-tab"]` -> `#product-tab`)

#### Alapmezők

| Mező felirata | `id` | `name` | Megjegyzés / viselkedés |
| :--- | :--- | :--- | :--- |
| `Termék neve:` | `#name` | `name` | Szöveg |
| `Számlázási neve:` | `#invoice_name` | `invoice_name` | Szöveg (számlán ez jelenik meg) |
| `Rendelési Link:` | `#link` | `link` | Csak a `<slug>` része (`https://{domain}/t/r/` előtag fix). A `data-links` attribútum JSON tömbben tartalmazza a foglalt slugokat. |
| `Nettó Ára:` | `#netprice` | `netprice` | Szám; változásra újraszámolja a bruttó árat |
| `ÁFA Érték:` | `#vat` | `vat` | Select: `27 %`, `5 %`, `AAM`, `TAM`, `0 %`, `20 %`, `17 %`–`25 %` |
| `Bruttó Ára:` | `#price` | `price` | Szám. **`0` érték esetén** a fizetési linkben dinamikus ár adható meg (pl. `/4990HUF`). |
| `Eladható mennyiség:` | `#stock` | `stock` | Placeholder: `∞` |
| `Időkorlát:` | `#timelimit` | `timelimit` | Placeholder: `∞` |
| `Kötelező a telefonszám megadása.` | `#phone_req` | `phone_req` | Checkbox |
| `Kiszállítandó termék? ...` | `#ship_address` | `ship_address` | Checkbox (szállítási cím bekérése az űrlapon) |

#### Jobb oldali HTML leírás

* `Termék/szolgáltatás leírás:` — `#editor1` (`name="description"`), **CKEditor 4** példány.

#### Accordion 1: `Átirányítások beállítása` (alapból nyitva lehet, ellenőrizd)

Támogatott URL behelyettesítő változók: `[nev],[email],[cim],[tel],[termek],[bump],[ar],[source],[trid],[egyedi],[egyedi2],[allp]`

* `Átirányítás sikeres fizetés esetén:` — `#redirect_success` (`name="redirect_success"`, URL) + belső `Termékre irányítás:` `#redirect_success_prod` (`name="redirect_success_prod"`, select)
* `Átirányítás sikertelen fizetés esetén:` — `#redirect_error` (`name="redirect_error"`, URL) + `Termékre irányítás:` `#redirect_error_prod` (`name="redirect_error_prod"`, select)
* `Elfogyott/Lejárt termék átirányítása:` — `#stock_redirect` (`name="stock_redirect"`, URL) + `Termékre irányítás:` `#stock_redirect_prod` (`name="stock_redirect_prod"`, select)

#### Accordion 2: `Kötelező pipa hozzáadása az űrlaphoz (opcionális)` (`#collapseOne` — alapból zárt!)

* 3 opcionális sor: `required[0..2][label]` (`Négyzet felirata:`) és `required[0..2][url]` (`Felirat linkje:`).

#### Accordion 3: `Egyedi adatbekérés` (alapból zárt!)

* 2 opcionális egyedi mező: `custominput[0..1][label]` (`1./2. Egyedi mező neve:`) és `custominput[0..1][desc]` (`1./2. Egyedi mező leírása:`).

---

### 2.2. Fül 2: `BUMP Ajánlat` (`a[href="#bump-tab"]` -> `#bump-tab`)

| Mező felirata | `id` | `name` | Megjegyzés |
| :--- | :--- | :--- | :--- |
| `BUMP neve:` | `#upsell_name` | `upsell_name` | Egyszeri kiegészítő ajánlat neve |
| `BUMP SKU:` | `#upsell_sku` | `upsell_sku` | webShippy cikkszám |
| `Nettó Ára:` | `#upsell_netprice` | `upsell_netprice` | Szám |
| `ÁFA Érték:` | `#upsell_vat` | `upsell_vat` | Select |
| `Bruttó Ára:` | `#upsell_price` | `upsell_price` | Szám |
| `BUMP leírás:` | `editor2` | — | CKEditor 4 iframe (megrendelői űrlapon jelenik meg) |
| `Tárgy:` | `#upsell_subject` | `upsell_subject` | BUMP teljesítési e-mail tárgya |
| `Csatolmány:` | — | `upsell_attachment` | Fájl feltöltés (max 8 MB) |
| `BUMP Email:` | `#upsell_email` | `upsell_email` | CKEditor 4 iframe; változók: `[nev]`, `[email]`, `[trid]` |

---

### 2.3. Fül 3: `Fizetés és Számlázás` (`a[href="#payment-tab"]` -> `#payment-tab`)

#### Fizetési mód és azonos `<option value>` buktató

* Szolgáltató rádiógombok (`name="payment"`): `#cib`, `#otp` (SimplePay), `#stripe`, `#transfer` (`ÁTUTALÁS`).
* Mód legördülők:
  * `#cibOption` (`name="cibOption"`): `Kártyás Fizetés`, `Egykattintásos Fizetés`, `Egykattintásos Megerősítéssel`, `Ismétlődő Fizetés`
  * `#otpOption` (`name="otpOption"`): `Kártyás Fizetés`, `Egykattintásos Fizetés`, `Egykattintásos Megerősítéssel`, `Ismétlődő Fizetés`
  * `#stripeOption` (`name="stripeOption"`): `Kártyás Fizetés`, `Ismétlődő Fizetés`

> **Kritikus buktató:** Minden `<option>` eleme ezeknek a `<select>`-eknek ugyanazt a `value` értéket viseli (`"cib"`, `"otp"`, `"stripe"`). Mindig a **látható magyar opciószöveg** alapján válassz, majd válts ki `change` eseményt!

#### Ismétlődő fizetés és TRIAL mezők (csak `Ismétlődő Fizetés` választásakor jelennek meg)

* **Gyakoriság és időtartam (`.otpDayRange`)**:
  * `select#otpDay[name="otpDay"]`: `7` (`Heti ismétlődés`), `30` (`Havi ismétlődés`), `365` (`Éves ismétlődés`), `0` (`Egyedi (nap megadás)`)
  * `input#otpCancel[name="otpTime"]` (radio: `Ismétlődés Lemondásig`)
  * `input#otpInstalment[name="otpTime"]` (radio: `Fix Számú Ismétlődés`)
* **TRIAL Időszak (`.otpTrial`)**:
  * `input#otptrialnetprice[name="otptrialnetprice"]` (`Nettó Ár`)
  * `input#otptrialprice[name="otptrialprice"]` (`Bruttó Ár`)
  * `input#otpTrialDay[name="otptrialday"]` (`TRIAL időszak ideje: ... nap`)
* **Terhelés előtti értesítő**:
  * `input#subject_renew[name="subject_renew"]` (`Tárgy:`)
  * `input#bcc[name="bcc"]` (`Titkos Másolat (BCC):`, email)
  * `input#renew_day[name="renew_day"]` (`... nappal terhelés előtt`, `pattern="[0-9]{1}"`, alapértelmezett `3`)
  * CKEditor 4 példány `#cke_editor5` — támogatott változók: `[nev]`, `[lemondas]`

#### Számlázás és E-mail értesítő

* **Számlázás**:
  * Számlázz.hu: `#szamlazz` (`name="szamlazz"`) + `eNyugta engedélyezése`: `#nyugta` (`name="nyugta"`)
  * Billingo: `#billingo` (`name="billingo"`) + `eNyugta engedélyezése`: `#bnyugta` (`name="bnyugta"`)
* **Email sikeres fizetés esetén**:
  * `Tárgy:` `#subject_success` (`name="subject_success"`), `Csatolmány:` `name="attachment"` (max 8 MB)
  * CKEditor 4 (`editor3`) — változók: `[nev]`, `[email]`, `[trid]`, `[idopont]`, `[ar]`, `[bank]`
* **Email sikertelen fizetés esetén**:
  * `Tárgy:` `#subject_error` (`name="subject_error"`)
  * CKEditor 4 (`editor4`) — változók: `[nev]`, `[ar]`, `[bank]`, `[link]`
* **Átutalásos információs blokkok**: `#wire_email_label_success_desc`, `#wire_email_label_order_desc`

---

### 2.4. Fül 4: `Egyéb Integrációk` (`a[href="#other-tab"]` -> `#other-tab`)

* **Logisztika**:
  * `WebshopIroda termék azonosító:` `#productcode` (`name="productcode"`)
  * `webShippy termék azonosító:` `#wspyId` (`name="wspyId"`, select)
  * `iLogistic termék azonosító:` `#ilogisticId` (`name="ilogisticId"`, select)
  * Kikapcsolt modulnál rejtett mezők (pl. `name="boxyId"`).
* **Hírlevél és CRM**:
  * Mautic (ha be van kapcsolva): `select#mautic[name="mautic"]` (*Szegmens Sikeres Fizetés Esetén*), `select#mautic_del[name="mautic_del"]` (*Szegmens Sikertelen Fizetés Esetén*).
  * Kikapcsolt/nem látható modulok rejtett inputként szerepelhetnek: `ac_group`, `ac_group_del`, `ac_auto`, `ac_auto_del`, `ac_tag`, `ac_tag_del`, `ml_group`, `ml_group_del`, `minicrm_modul`, `minicrm_user`.
* **Kurzus**:
  * `Időzített Kurzus Kezdés:` `#coursetimer` (`name="coursetimer"`, checkbox) + `#coursedate` (`name="coursedate"`, `disabled`, amíg a checkbox nincs bepipálva)
  * `Kurzus(ok) kiválasztása:` `#courses` (`name="courses[]"`, dual-listbox `.searchable` / `#ms-courses` widget)
  * `Hozzáférési Email Tárgya:` `#csubject` (`name="csubject"`) + CKEditor 4 (`[nev]`, `[email]`, `[jelszo]`, `[link]`)
* **Időpontfoglaló (cal.com)**:
  * `calendar[0][label]`, `calendar[0][embed]` + `button[onclick="addInput()"]` (`+ Hozzáad`)
* **WebHook és N8N / Zapier / Make**:
  * `Saját webhook URL:` `textarea#webhook[name="webhook"]` (**több URL is megadható, soronként egy!**) + `button#webhook-submit` (`Minta küldése`, `type="button"`)
  * `N8N + Zapier + Make URL:` `input#zapier[name="zapier"]` + `button#zapier-submit` (`Minta küldése`, `type="button"`)

---

## 3. CKEditor 4 biztonságos kezelése böngészőben

```javascript
// Példa: meglévő CKEditor 4 tartalom kiolvasása és beállítása
const data = CKEDITOR.instances['editor1'].getData();
CKEDITOR.instances['editor1'].setData('<p>Új leírás</p>');
// Ellenőrizd vissza:
CKEDITOR.instances['editor1'].getData();
```

Ha nincs közvetlen `CKEDITOR` JS-hozzáférés, vagy vizuálisan szerkesztesz:
1. Kattints az adott szerkesztő eszköztárában a **`Forráskód`** gombra.
2. Illeszd be a nyers HTML kódot a megjelenő forrásmezőbe, majd kapcsold vissza vagy mentsd el az űrlapot.
