# Köszönő-/Lemondási Oldalak, Online Eszközök és Beállítások Referencia

## 1. Globális Köszönő Oldal (`/admin/edit`)

* **Fejléc**: `Salesform Köszönő Oldal`
* **Mire való**: ha egy adott terméknél nincs megadva egyéni átirányítási URL (`#redirect_success` / `#redirect_error`), a rendszer ezeket a globális oldalakat jeleníti meg.
* **Szerkesztők**:
  * `Sikeres Fizetés Esetén:` — CKEditor 4 `editor1`, saját `Mentés` és `Mentés és Előnézet` gombokkal.
  * `Sikertelen Fizetés Esetén:` — CKEditor 4 `editor2` (támogatott `[link]` változó az újrafizetési gombhoz), saját `Mentés` és `Mentés és Előnézet` gombokkal.

---

## 2. Előfizetés Lemondási Oldal (`/admin/cancel`)

* **Fejléc**: `Előfizetőid lemondási oldal`
* **Mire való**: a lemondás megerősítő gombja felett megjelenő tartalom szerkesztése az előfizetés-lemondási képernyőn.
* **Vezérlők**:
  * Egyetlen CKEditor 4 példány (`editor1`)
  * `submit_btn` (`Mentés`) és `#submit_btn_error` (`Mentés és Előnézet`)

---

## 3. Online Értékesítési Eszközök

### Magic Link (Checkout Anywhere) — `/admin/online/magiclink`

* Lépésalapú felület: `1. Válaszd ki a terméket` (`select#product`) segítségével generál beágyazható / megosztható vásárlási linket a kiválasztott termékhez.

### Kampány link generálás (UTM) — `/admin/online/campaign`

| Mező / vezérlő | `id` | `name` | Megjegyzés |
| :--- | :--- | :--- | :--- |
| `Kampány azonosítója:` | `#utm_source` | `utm_source` | Szöveg (UTM source) |
| `Kampánymédia:` | `#utm_medium` | `utm_medium` | Alapértelmezett: `link` |
| `Termék:` | `#product` | — | Termékválasztó dropdown |
| Generált URL | `#utmlink` | — | A kész UTM-es URL közvetlenül kiolvasható az `.value` tulajdonságból |
| Másolás gomb | `#copy` | — | `Link Másolása` |

---

## 4. Cégbeállítások (`/admin/company`)

* **Cégadatok**:
  * Zárolt (disabled) mezők: `company` (*Cég Neve:*), `vatnumber` (*Adószám:*), `address` (*Székhelye:*) + rejtett `mdcom`, `mdadd`, `mdvat`, `kata`.
  * Szerkeszthető mezők: `logo_del` (*Logo törlése* checkbox), `logo` (képfeltöltés, ajánlott 250×70 px), `phone` (*Telefonszám:*), `email` (*Email:*), mentés: `submit_btn` (*Cégadatok Mentése*).
  * Egyéni domain beállítás ezen az oldalon nem található.
* **Levélküldés (SMTP)**:
  * `smtpHost`, `select#smtpPort` (`587` / `465` / `25`), `smtpUser`, `smtpPass` (`type="password"`), rejtett `smtp_btn`, mentés: `smtpsubmit_btn` (*SMTP Mentés*).
  * **Soha ne olvass ki vagy jeleníts meg SMTP jelszavakat!**
* **Google Authenticator / 2FA**:
  * `2faon_btn` (*Bekapcsolás*), *App Letöltés* (`#download`), QR-kód letöltő link, és csak olvasható `textarea#secret[name="secret"]`.
  * **Biztonsági szabály:** A `textarea#secret` tartalmát TILOS kiolvasni vagy megjeleníteni a chatben!
* **Felhasználók**:
  * `Új Felhasználó` (`#useredit` modal) és táblázat (`Név`, `Email`, `Jogosultság`, `Műveletek`: `Szerkesztés` `#useredit`, `Törlés` `#confirm-delete`).

---

## 5. Funkciók Bekapcsolása (`/modconf`)

* **Fejléc**: `Előfizetésem Testreszabása`
* **Mire való**: meghatározza, mely fizetési, számlázási, logisztikai, hírlevél, kupon és webhook modulok jelennek meg az admin felületen és a termékeknél.
* **Felsőrész**: havi díj összegző, következő terhelés dátuma, maszkolt mentett kártya (*Kártyacsere* / *Elmaradás rendezés* linkekkel) és használatalapú díjak.
* **Kapcsolócsoportok** (egyes alap vagy használatban lévő elemek zároltak/disabled):
  * **Fizetés**: `payment[otp]`, `payment[otptwo]`, `payment[otpone]`, `payment[otpre]`, `payment[otpwire]`, `payment[cib]`, `payment[cibone]`, `payment[cibre]`, `payment[paypal]`, `payment[barion]`, `payment[wire]`, `payment[cod]`, `payment[stripe]`
  * **Számlázás**: `invoice[billingo]`, `invoice[szamlazz]`, `invoice[nyugta]`, `invoice[comment]`
  * **Logisztika**: `shipment[webshippy]`, `shipment[webshopiroda]`, `shipment[ilogistic]`, `shipment[boxy]`
  * **Marketing**: `sales[mautic]`, `sales[ac]`, `sales[mailerlite]`, `sales[minicrm]`, `sales[facebook]` (*Hirdetés Optimalizáló*)
  * **Termék**: `product[qty]` (szöveges csomaglimit), `product[coupon]`, `product[webhook]`, `product[zapfier]`, `product[ebook]`
  * **Rendszer**: alapdíj (zárolt), `system[brand]`, `system[cegjelzo]`, `system[kata]`, `system[orderdelete]`, `system[usercreate]`

> **Szigorú pénzügyi guardrail:** A `/modconf` oldalt diagnosztikai célból nyugodtan megnézheted csak olvashatóan, de **SOHA NE kattints** a `Mentés — Terhelés csak hónapfordulókor` (`submit_btn`), a `Szüneteltetés` vagy a `Lemondás` gombokra a felhasználó kifejezett, tételes jóváhagyása nélkül!
