# Rendelések, Előfizetések és Kuponok Referencia

## 1. Rendelések (`/admin/orders`)

### Szűrők és vezérlők

* **Dátumtartomány választó** (pl. `YYYY. MM. DD. - YYYY. MM. DD.`): módosítás után kötelező megnyomni a **`button[name="refresh_btn"]`** (`↻ Szűrés`) gombot!
* **ApexCharts grafikon**: `Sikeres` vs `Sikertelen` HUF havi bontásban.
* **Státusz gombok**: `Sikeres Fizetések`, `Sikertelen Fizetések`, `Befizetésre vár`.
* **Legördülő szűrők**:
  * `select#product`: `Szűrés Termékre...`
  * `select#seller`: `Szűrés Viszonteladóra...` (kampányok / UTM források)
* **Keresőmező**: placeholder `"Keress név, e-mail, telefonszám vagy rendelésazonosító alapján"`.
* **Sorok száma**: `select[name="orders_length"]` (`10`, `25`, `50`, `Összes`).

### Táblázat oszlopai (`#orders thead th`)

1. `Azonosító (trid)` — itt található a gyors `Újrafizetési Link Másolása` gomb is
2. `Név`
3. `Email`
4. `Telefon`
5. `Dátum`
6. `Termék` (link a `/admin/product/<id>` oldalra)
7. `Kampány`
8. `Végösszeg`
9. `Számlaszám`
10. `Státusz`

### Sor műveletek és modalok

* A vásárló `Név` / `Email` cellájára kattintva nyílik a **`Rendelés Részletei`** modal:
  * Vevő adatok (*Név*, *Telefon*, *Email*)
  * Számlázási adatok (*Név*, *Adószám*, *Irányítószám*, *Város*, *Cím*)
  * Szállítási adatok (*Név*, *Ország*, *Irányítószám*, *Város*, *Cím*)
* **Sorvégi műveletek** (csak kifejezett felhasználói jóváhagyással!):
  * Sikeres rendeléseken: `Visszatérítés` (`#submit-reverse` modal)
  * Sikertelen rendeléseken: `Átutalássá alakít` (`#submit-bank-wire` modal) és `Törlés` (`#submit-archive` modal)

### Export és veszélyes műveletek

* **Excel export**: `button.btn.btn-success.buttons-excel.buttons-html5` (`Exportálás`).
* **Google Sheets CSV képletek**: `#csvlink` (`/index/csv?key=[REDACTED]`) és `#csvrec` (`/index/csvrec?key=[REDACTED]`) `=IMPORTDATA(...)` dobozok `Képlet Másolása` gombokkal. **A `key=` titkos kulcsot soha ne másold naplóba vagy nyilvános válaszba!**
* **Veszélyes gomb az alján**: `button[name="submit_btn"]` (`Teszt Adatok Törlése`) — **TILOS** megnyomni felhasználói megerősítés nélkül!

---

## 2. Előfizetők (`/admin/subscription`)

### Szűrők és buktatók

* **Dátumtartomány választó** + kötelező **`↻ Szűrés`** gomb.
* **ApexCharts grafikon**: `HUF Új előfizetésből`.
* **Státusz gombok**: `Aktív`, `Lejárt`, `Törölt`, `Befejezett`.
* **Termék szűrő**: `Szűrés Termékre...` dropdown.
* **Keresőmező**: placeholder `"Nyomj Enter-t a hozzáadáshoz"` — **a kereséshez nyomj `Enter`-t**!
* **Lapozás**: `10`, `25`, `50`, `Összes`.

### Táblázat oszlopai

1. `Azonosító`
2. `Név`
3. `Email`
4. `Telefon`
5. `Megrendelés Dátuma`
6. `Következő Terhelés`
7. `Termék` (link: `/admin/product/<id>`)
8. `Kampány`
9. `Díj`
10. `Státusz` (pl. `Aktív`, `Lejárt X napja`)

### `Előfizetés Részletei` modal (sorra kattintva)

* Mutatja az előfizetés azonosítóját (`Előfizetés azonosítója - <sub_id>`), a szolgáltatást, a következő terhelést, a vásárlói adatlap linkjét (`a.orderdetail[href="#details"]`), valamint a **kártyacsere / újrafizetési URL**-t:
  * `https://{salesform_domain}/t/r/repay/<trid>/<sub_id>`
* **Terhelési előzmények altáblázat**: `Azonosító`, `Számlaszám`, `Összeg`, `Terhelés Ideje`, `Státusz`.
* **Veszélyes műveletek a modalban**: `Terhelés` (manuális azonnali terhelés!) és `Törlés` (lemondás/törlés). **Kifejezett jóváhagyás nélkül TILOS kattintani!**
* Oldal alján szintén elérhető az `Exportálás`, a Google Sheets `=IMPORTDATA(...)` dobozok (`/index/csv?rec&key=[REDACTED]`, `/index/csvrec?key=[REDACTED]`) és a `Teszt Adatok Törlése` gomb.

---

## 3. Kuponok (`/admin/coupon`)

### Felső kártya (`Kupon Hozzáadás`) — 3 fül

#### 1. `Kupon Létrehozás` (egyedi kupon)

| Mező / vezérlő | `id` | `name` | Értékek / megjegyzés |
| :--- | :--- | :--- | :--- |
| Felhasználhatóság | `#customRadio3`, `#customRadio4` | `once` | `#customRadio3`: *Állandó Kupon Létrehozása (Pl GLAMOUR2026)*; `#customRadio4`: *Egyszer Használatos Kupon (Pl CB5G88NJ)* |
| Termékek | `#product` | `product[]` | Natív multi-select (`Összes Termék` + terméklista) |
| Kupon Kód | `#code` | `code` | Min. 6 alfanumerikus karakter |
| Kedvezmény típusa | `#customRadio5`, `#customRadio6` | `type` | `#customRadio5`: *Százalékos Kedvezmény*; `#customRadio6`: *Összegbeli Kedvezmény* |
| Kupon Értéke | `#value` | `value` | `type="number"` |
| Érvényességi Idő | `#dash-daterange` | `date` | Üresen hagyva felhasználásig érvényes |
| Mentés gomb | — | `submit_btn_create` | `input[type="submit"][name="submit_btn_create"]` (`Hozzáad`) |

#### 2. `Kupon Generálás` (tömeges, max. 100 db)

* `select#product[name="product[]"]`
* `input#qty[name="qty"]` (`Mennyiség:`, `type="number"`)
* Kedvezmény típus (`#customRadio7` / `#customRadio8`, `name="type"`), `input#value[name="value"]`, `input#dash-daterange-2[name="date"]`
* Küldés: `submit_btn_generate`

#### 3. `Kupon Importálás` (pontosvesszős CSV)

* `input#csv-file[name="csv-file"]` (`type="file"`) + `submit_btn_import`
* Elvárt CSV oszlopsorrend (`;` elválasztóval): `code;product;value;type;once;date`

### CSV Export és kuponlista

* **Export doboz (`Kuponkód exportálás CSV-be`)**: `select#products_csv[name="products_csv"]` (`Válassz Terméket...` / `Összes`) + `submit_btn_csv` (`CSV Export`).
* **Lista szűrők**: `Aktív` / `Nem aktív` gombok, `select#product_search`, DataTables hossz `select[name="coupons_length"]`, `Szűrés:` keresőmező, `Exportálás`.
* **Táblázat oszlopai**: `Kuponkód`, `Termék`, `Értéke`, `Felhasználható`, `Lejár`, `Felhasználva`, `Aktív`, `Műveletek` (`Lejárati idő módosítása` `#coupon-edit` modal, `Törlés` `#confirm-delete` modal).
