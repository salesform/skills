---
name: salesform-admin-browser
description: SalesForm admin felület (https://{domain}/admin, pl. sf.salesform.hu/admin) megbízható böngészővezérlése AI agenteknek. Használd termék/ajánlat létrehozásához és szerkesztéséhez, fix rendelési link (/t/r/...) kinyeréséhez, webhook és átirányítás beállításához, BUMP és ismétlődő fizetés konfigurálásához, kuponok, rendelések, előfizetések, köszönő/lemondási oldalak és kampány linkek kezeléséhez böngészőben. Csak lokális, interaktív böngészővel működik megbízhatóan (felhős headless környezetben nem). Külső kódintegrációhoz használd a salesform-payment-integration skillt.
---

# SalesForm Admin Böngészővezérlési Skill

## 1. Cél és határvonal (`salesform-admin-browser` vs. `salesform-payment-integration`)

Ez a skill a SalesForm adminisztrációs webes felületének (`https://{salesform_domain}/admin`, alapértelmezetten `https://sf.salesform.hu/admin`) biztonságos, pontos és kevés hibával járó böngészővezérlését írja le AI agentek számára.

* **Használd ezt a skillt (`salesform-admin-browser`)**, amikor böngészőben kell dolgoznod a SalesForm adminban: új termék/ajánlat létrehozása, meglévő termék módosítása, fix rendelési link (`/t/r/<slug>`) kinyerése, webhook URL vagy átirányítás beállítása, ismétlődő fizetés / BUMP konfigurálása, kuponok kezelése, rendelések vagy előfizetések ellenőrzése, köszönő-/lemondási oldal vagy UTM kampánylink készítése.
* **Ne használd ezt a skillt** külső alkalmazás (SaaS, webshop, Laravel, Next.js stb.) kódintegrációjához — arra a `salesform-payment-integration` skill való.

### A két skill együttműködése (End-to-End folyamat)

1. **`salesform-admin-browser`**: létrehozza vagy megnyitja a terméket az adminban, beállítja az árat, fizetési módot, webhook URL-t és átirányításokat, elmenti, majd kinyeri a fix terméklinket (`https://{salesform_domain}/t/r/{termek_slug}`).
2. **`salesform-payment-integration`**: ezt a fix terméklinket beépíti a külső szoftverbe URL paraméterekkel (`custom`, `custom2`, `sub=1` stb.), és megírja/beköti a `data` POST JSON webhook fogadót.

---

## 2. Környezeti előfeltétel (Lokális vs. Felhős agent)

* **Csak lokális, interaktív böngészővel működik megbízhatóan** (pl. Antigravity beépített böngésző, Claude in Chrome, Chrome DevTools MCP, lokális Playwright MCP). Ezek megosztják vagy felügyelten használják a felhasználó aktív munkamenetét és cookie-jait.
* **Felhős / headless környezetben jellemzően nem fog működni**: a távoli sandboxban nincs meg a felhasználó élő munkamenete, kétlépcsős azonosítása (2FA), és adatközponti IP-ről vagy headless böngészővel az admin belépés meghiúsulhat. Ha nincs élő, felhasználó által beléptethető böngésződ, ne próbáld találgatással vagy szkriptelt login-megkerüléssel megoldani — jelezd a felhasználónak, hogy lokális interaktív böngésző szükséges.
* **A domain nem mindig `sf.salesform.hu`**: az ügyfél saját aldomaint használhat (pl. `sf.ugyfel-domain.hu`). Mindig `https://{salesform_domain}/admin` formában kezeld, és csak akkor használd az `https://sf.salesform.hu/admin` alapértelmezést, ha a felhasználó nem adott meg másikat.

---

## 3. Belépési protokoll (Human-in-the-Loop Auth)

1. Nyisd meg a célcímet: `https://{salesform_domain}/admin`.
2. **Belépés ellenőrzése**: akkor vagy bejelentkezve, ha látható a bal oldali navigációs menü (`ul.side-nav`) vagy a kilépés gomb (`a[href="/admin/logout"]`), és az oldal címe `SalesForm Admin` / irányítópult tölt be.
3. **Ha belépőképernyő jelenik meg**:
   * **ÁLLJ MEG azonnal**, és kérd meg a felhasználót, hogy ő maga lépjen be a látható böngészőablakban (beleértve az esetleges Google Authenticator / 2FA kódot vagy CAPTCHA-t).
   * **TILOS** jelszót, 2FA kódot vagy titkos kulcsot kérni a chatben, jelszóval próbálkozni, vagy bármilyen védelmet / CAPTCHA-t megkerülni.
   * Miután a felhasználó jelezte, hogy belépett, ellenőrizd újra az `ul.side-nav` meglétét, és folytasd ugyanabban a böngészőfülben.
4. **Soha ne kattints** a `Kilépés` (`a[href="/admin/logout"]`) linkre, hacsak a felhasználó kifejezetten nem kéri.

---

## 4. Kritikus UI-buktatók és böngészővezérlési szabályok

A SalesForm admin Bootstrap 5 + jQuery + DataTables + SmartWizard + CKEditor 4 alapú felület. Az alábbi 8 buktató betartásával elkerülhetők a tipikus agent-hibák:

1. **SmartWizard 4 fül + rejtett DOM (`/admin/product` és `/admin/product/<id>`)**
   * A termékszerkesztő 4 fülre oszlik: `#product-tab` (`Termék Adatok`), `#bump-tab` (`BUMP Ajánlat`), `#payment-tab` (`Fizetés és Számlázás`), `#other-tab` (`Egyéb Integrációk`), továbbá több összecsukott Bootstrap accordion is van bennük.
   * Az inaktív fülek és zárt accordionok mezői DOM-lekérdezéskor üresnek vagy láthatatlannak tűnhetnek. **Mindig kattints rá a fül linkjére** (`a[href="#product-tab"]`, `a[href="#bump-tab"]`, `a[href="#payment-tab"]`, `a[href="#other-tab"]`) vagy az accordion fejlécére, mielőtt mezőket olvasol vagy kitöltesz!
   * Két azonos `Mentés` gomb van (a fülek alatt felül és az űrlap alján): `input[type="submit"][name="submit_btn"].btn.btn-danger.save`. Kattintás előtt ellenőrizd, hogy minden kötelező fül/mező ki van-e töltve.

2. **CKEditor 4 szerkesztők (nyers `<textarea>` írása nem elég!)**
   * A leírások és e-mail sablonok CKEditor 4 iframe-ben futnak (`editor1`, `editor2`, `editor3`, `editor4`, `editor5` stb.). Ha csak az alatta lévő `<textarea>.value`-t állítod át JS-ből, a szerkesztő mentéskor felülírhatja vagy üresen hagyhatja.
   * **Helyes kezelés**: használd a `CKEDITOR.instances['<instance_id>'].setData(html)` hívást (és ellenőrizd vissza `.getData()`-val), VAGY kattints a CKEditor eszköztárán a **`Forráskód`** gombra, és oda illeszd be a HTML-t.

3. **Azonos `<option value>` csapda a fizetési mód `<select>` mezőknél**
   * A `#payment-tab` fülön a `#cibOption`, `#otpOption` (SimplePay) és `#stripeOption` legördülők minden `<option>` eleme **azonos `value` attribútummal** bír (`"cib"`, `"otp"`, `"stripe"`), csak a látható feliratuk tér el (pl. `Kártyás Fizetés`, `Egykattintásos Fizetés`, `Egykattintásos Megerősítéssel`, `Ismétlődő Fizetés`).
   * **Soha ne `value` alapján válassz!** Mindig a **látható magyar szöveg** vagy az `index` alapján válaszd ki az opciót, majd válts ki `change` eseményt, hogy a feltételes ismétlődő/TRIAL blokkok (`.otpDayRange`, `.otpTrial`) megjelenjenek a DOM-ban.

4. **Fix terméklink (`/t/r/...`) és iFrame URL kiolvasása vágólap nélkül**
   * Headless/sandboxed böngészőben a vágólap (`navigator.clipboard`) olvasása elhasalhat.
   * A `/admin/products` táblázat `Link` oszlopában a kék `Másolás` gomb (`button.copylink`) **`data-clipboard-text`** attribútuma közvetlenül tartalmazza a teljes URL-t (`https://{domain}/t/r/<slug>`). Az iFrame beágyazási URL (`https://{domain}/t/e/<slug>`) pedig az `.iframecode` gomb **`data-link`** attribútumából olvasható ki kattintás nélkül.

5. **Slug egyediség és ár-kalkuláció (`/admin/product`)**
   * A `Rendelési Link` mező (`input#link[name="link"]`) a `data-links` attribútumban egy JSON tömbben tárolja a már foglalt slugokat kliensoldali ellenőrzéshez. Új termék létrehozásakor ellenőrizd, hogy a választott slug ne szerepeljen benne.
   * A `#netprice`, `#vat` és `#price` mezők `blur`/`change` eseményre újraszámolják egymást; a `Bruttó Ára` (`#price`) **`0`** értéke engedélyezi a dinamikus URL-árazást (pl. `/4990HUF`).

6. **DataTables, dátumszűrő és többválasztós listák**
   * A listák alapértelmezetten 50 sort mutatnak (`Mutass ... rekordot oldalanként`). Lapozgatás helyett használd a táblázat saját **Keresés / Szűrés** mezőjét.
   * A `/admin/orders` és `/admin/subscription` dátumtartomány-szűrője után kötelező megnyomni a **`button[name="refresh_btn"]`** (`↻ Szűrés`) gombot.
   * A `/admin/subscription` keresőmezője **`Enter`** lenyomására szűr (`"Nyomj Enter-t a hozzáadáshoz"`).
   * A `#courses` (`Kurzusok`) dual-listbox (`.searchable`) widgetet használ, míg a kuponoknál a `select#product[name="product[]"]` natív multi-select.

7. **Modul-függő láthatóság (`/modconf`)**
   * A fizetési módok (CIB, SimplePay, Stripe, átutalás), számlázók (Számlázz.hu, Billingo), hírlevél (Mautic, MailerLite), CRM, logisztika, kupon és webhook blokkok csak akkor jelennek meg a termékben vagy menüben, ha a `/modconf` oldalon be vannak kapcsolva. Ha egy várt mező hiányzik vagy `type="hidden"`, ellenőrizd **csak olvashatóan** a `/modconf` állapotát.

8. **Azonnali hatású kapcsolók a terméklistán (`/admin/products`)**
   * A táblázat utolsó 3 oszlopában lévő kapcsolók (`Rendelhető`: `#switch<id>act`, `Sötét Mód`: `#switch<id>dark`, `Teszt Mód`: `#switch<id>`) külön mentés gomb nélkül, azonnal módosítják a terméket! **Ne kapcsold át őket**, hacsak a felhasználó kifejezetten nem kérte.

---

## 5. Közvetlen URL-térkép (Route Map)

| Terület | Útvonal (`https://{domain}...`) | Mire való |
| :--- | :--- | :--- |
| Vezérlőpult | `/admin` | Statisztikák (ApexCharts), belépési állapot ellenőrzése |
| Termékek listája | `/admin/products` | Termékek keresése, fix `/t/r/<slug>` kinyerése, duplikálás |
| Új termék | `/admin/product` | Új termék/ajánlat létrehozása (4 SmartWizard fül) |
| Termék szerkesztése | `/admin/product/<id>` | Meglévő termék, BUMP, fizetés, számlázás, webhook módosítása |
| Termék duplikálása | `/admin/products/copy-<id>` | Meglévő termék másolása (biztonságosabb indulás új terméknél) |
| Rendelések | `/admin/orders` | Sikeres/sikertelen/függő rendelések, `trid`, számla, export |
| Előfizetők | `/admin/subscription` | Aktív/lejárt/törölt előfizetések, következő terhelés, kártyacsere link |
| Kuponok | `/admin/coupon` | Egyedi kupon, tömeges generálás (max 100), CSV import/export |
| Köszönő oldal | `/admin/edit` | Globális fallback sikeres / sikertelen köszönőoldal |
| Lemondási oldal | `/admin/cancel` | Előfizetők lemondási oldalának szövege |
| Kurzusok / eBook / Időpont | `/admin/courses`, `/admin/ebook`, `/admin/idopontfoglalo` | Digitális tartalmak és időpontfoglalás |
| Online eszközök | `/admin/online/magiclink`, `/admin/online/campaign` | Magic Link (Checkout Anywhere) és UTM kampánylink generátor |
| Értékesítési útmutatók | `/admin/online/sales`, `/admin/online/funnel` | Értékesítési oldalak és funnel segédletek |
| Személyes értékesítés | `/admin/mobilpay`, `/admin/qrcode` | Mobiltelefonos fizetés és QR kód |
| Fizetési beállítások | `/admin/cib`, `/admin/simplepay`, `/admin/stripe` | Fizetési szolgáltatók beállításai |
| Számlázás | `/admin/szamlazz`, `/admin/billingo` | Számlázz.hu és Billingo összekötés |
| E-mail / Automatizáció | `/admin/mailerlite`, `/admin/mautic`, `/admin/n8n` | Hírlevél és n8n / Zapier / Make integráció |
| Mérés és hirdetés | `/admin/capi`, `/admin/tags` | Meta CAPI, Google, TikTok mérések |
| Logisztika | `/admin/ship`, `/admin/ilogistic`, `/admin/webshippy`, `/admin/shoptim` | Szállítás és fulfillment összekötések |
| Cégbeállítások | `/admin/company` | Cégadatok, logó, SMTP, 2FA, admin felhasználók |
| Funkciók bekapcsolása | `/modconf` | Fizetős / opcionális SalesForm modulok kapcsolói (előfizetéses) |

---

## 6. Fő munkafolyamatok (Playbookok)

### A. Új termék létrehozása és fix terméklink kinyerése
1. Nyisd meg a `/admin/product` oldalt (vagy `/admin/products` alatt az `Új Termék` gombot).
2. **`#product-tab` fül**: töltsd ki a `Termék neve:` (`#name`), `Számlázási neve:` (`#invoice_name`), `Rendelési Link:` (`#link` — ellenőrizd a `data-links`-ben az egyediséget), `Nettó Ára:` (`#netprice`), `ÁFA Érték:` (`#vat`) és `Bruttó Ára:` (`#price`) mezőket, valamint opcionálisan a leírást (`editor1` CKEditor 4 API-val).
3. Ha kell, az `Átirányítások beállítása` részben add meg a `#redirect_success` és `#redirect_error` URL-eket (emlékeztető: a `redirect_success` csak UX, fizetési státusz csak webhookból frissüljön).
4. Kattints a `#payment-tab` fülre: válaszd ki a `payment` rádiógombot (`#otp`, `#cib`, `#stripe`, `#transfer`) és a kapcsolódó legördülőt **felirat alapján**, majd a számlázási pipákat (`#szamlazz`, `#billingo`, e-nyugta).
5. Ha szükséges, kattints a `#other-tab` fülre, és állítsd be a webhookot / hírlevelet / logisztikát.
6. Kattints a `Mentés` gombra (`input[name="submit_btn"].save`).
7. Ellenőrizd a sikeres mentést a `/admin/products` listában: keresd meg a terméket, és olvasd ki a `button.copylink` elem **`data-clipboard-text`** attribútumából a pontos `https://{domain}/t/r/<slug>` URL-t.

### B. Termék duplikálása és módosítása (ajánlott hasonló termékeknél)
1. Ha meglévő termékhez hasonló ajánlat kell (pl. azonos fizetési mód, e-mail szöveg, számlázás), a `/admin/products` táblázatban keresd meg a forrásterméket, és kattints a `Duplikálás` ikonra (`/admin/products/copy-<id>`).
2. A megnyíló új másolatnál minden fülön módosítsd az eltérő adatokat (különösen `#name`, `#invoice_name`, `#link`, ár, webhook, CKEditor szövegek), majd mentsd el (`Mentés`).

### C. Webhook URL és átirányítás beállítása (integrációhoz)
1. Nyisd meg a termék szerkesztőjét: `/admin/product/<id>`.
2. **`#product-tab`**: nyisd ki (ha zárt) az `Átirányítások beállítása` blokkot, és töltsd ki a `#redirect_success` / `#redirect_error` URL-eket (támogatott változók: `[nev],[email],[cim],[tel],[termek],[bump],[ar],[source],[trid],[egyedi],[egyedi2],[allp]`).
3. Kattints a **`#other-tab`** fülre, görgess a `WebHook` szekcióhoz.
4. Írd be a webhook végpontot a `textarea#webhook[name="webhook"]` mezőbe (több URL esetén **soronként egyet**; n8n/Zapier/Make esetén `input#zapier[name="zapier"]`).
5. Kattints a `Mentés` gombra. Csak akkor kattints a `Minta küldése` (`#webhook-submit` / `#zapier-submit`) gombra, ha a felhasználó kifejezetten teszt webhook küldést kért.

### D. Ismétlődő (előfizetéses) fizetés + TRIAL beállítása
1. A termék szerkesztőjében kattints a **`#payment-tab`** fülre.
2. Válaszd ki a kártyás szolgáltató rádiógombját (`#otp`, `#cib` vagy `#stripe`), majd a hozzá tartozó legördülőben (`#otpOption`, `#cibOption`, `#stripeOption`) **látható szöveg alapján** válaszd az **`Ismétlődő Fizetés`** opciót, és válts ki `change` eseményt.
3. A megjelenő `.otpDayRange` blokkban állítsd be a gyakoriságot (`#otpDay`: `7` Heti, `30` Havi, `365` Éves, `0` Egyedi) és az időtartamot (`#otpCancel` lemondásig vagy `#otpInstalment` fix számú részlet).
4. Ha van próbaidőszak (`.otpTrial`), add meg a `#otptrialnetprice`, `#otptrialprice` és `#otpTrialDay` (`nap`) értékeket, valamint a `Terhelés előtti értesítő` (`#subject_renew`, `#renew_day`, `editor5` `[nev]` és `[lemondas]` változókkal) mezőket.
5. Mentsd el a terméket (`Mentés`).

### E. Kupon létrehozása / generálása / exportálása
1. Nyisd meg a `/admin/coupon` oldalt.
2. Egyedi kuponhoz maradj a `Kupon Létrehozás` fülön: válaszd ki az egyszeri/állandó módot (`name="once"`), a termékeket (`select#product[name="product[]"]`), írd be a min. 6 karakteres kódot (`#code`), a kedvezmény típusát (`name="type"`), értékét (`#value`) és opcionálisan a lejáratot (`#dash-daterange`), majd nyomj `Hozzáad`-ot (`input[name="submit_btn_create"]`).
3. Tömeges kuponhoz válts a `Kupon Generálás` fülre (max. 100 db), CSV exportáláshoz használd a `select#products_csv` + `submit_btn_csv` (`CSV Export`) űrlapot.

### F. Rendelés vagy előfizetés kikeresése (Read-Only)
1. **Rendelés**: nyisd meg a `/admin/orders` oldalt, szükség esetén állítsd be a dátumtartományt és nyomd meg a `button[name="refresh_btn"]` (`↻ Szűrés`) gombot, majd használj státusz gombot (`Sikeres Fizetések` / `Sikertelen Fizetések` / `Befizetésre vár`) vagy keresőt (`név`, `e-mail`, `telefon` vagy `trid` alapján). A sor név/e-mail cellájára kattintva nyílik a `Rendelés Részletei` modal.
2. **Előfizetés**: nyisd meg a `/admin/subscription` oldalt, szűrj dátummal + `refresh_btn`, státusszal (`Aktív`, `Lejárt`, `Törölt`, `Befejezett`) vagy a keresőben **`Enter`** lenyomásával. A sorra kattintva az `Előfizetés Részletei` modalban látszik a kártyacsere / újrafizetés link (`/t/r/repay/<trid>/<sub_id>`) és a terhelési előzmény.

### G. UTM kampánylink generálása
1. Nyisd meg a `/admin/online/campaign` oldalt.
2. Töltsd ki a `Kampány azonosítója:` (`#utm_source`), `Kampánymédia:` (`#utm_medium`, alapértelmezett `link`) mezőket, válaszd ki a `Termék:` (`select#product`) legördülőt, majd olvasd ki a generált URL-t közvetlenül az `input#utmlink` értékéből (`.value`).

---

## 7. Kötelező biztonsági szabályok (Guardrails)

Kifejezett felhasználói jóváhagyás nélkül **SOHA NE hajts végre** romboló, pénzügyi vagy fiókszintű műveletet:

* **TILOS jóváhagyás nélkül**:
  * Termék vagy kupon törlése (`Törlés` / `#confirm-delete`).
  * Rendelések vagy előfizetések törlése, különösen a **`Teszt Adatok Törlése`** (`button[name="submit_btn"]`).
  * Pénzügyi műveletek rendeléseken és előfizetéseken: **`Visszatérítés`** (`#submit-reverse`), **`Átutalássá alakít`** (`#submit-bank-wire`), **`Törlés`** (`#submit-archive`), illetve előfizetés modalban a manuális **`Terhelés`** vagy **`Törlés`**.
  * Előfizetési csomag/modul módosítása a **`/modconf`** oldalon (`Mentés — Terhelés csak hónapfordulókor`, `Szüneteltetés`, `Lemondás`) — ezek valós havi díjat változtatnak!
  * Éles webhook próbaküldés (`Minta küldése` — `#webhook-submit`, `#zapier-submit`), ha nem kérték.
  * Kéretlen ki-/belépés (`Kilépés` `/admin/logout`) vagy felhasználók/2FA/SMTP módosítása a `/admin/company` oldalon.
* **Adatvédelem és titkok kezelése**:
  * Ne mentsd vagy másold ki naplóba/válaszba a `/admin/company` 2FA titkos kulcsát (`textarea#secret`), SMTP jelszavát, vagy a `/admin/orders` és `/admin/subscription` alatti Google Sheets CSV URL-ek `key=` paraméterét (`[REDACTED]`).
  * Személyes vásárlói adatokat (vevő neve, e-mail, telefonszám, lakcím) csak akkor jeleníts meg a válaszban, ha a felhasználó kifejezetten azt az adott rendelést vagy előfizetést kérte lekérdezni.

---

## 8. Részletes képernyő-referenciák

Részletes mezőnevekért, DOM-szelektorokért, modal-azonosítókért és változókért olvasd be a feladat szerinti al-dokumentumot:

* Terméklista és 4 füles termékszerkesztő (BUMP, ismétlődő, CKEditor, Webhook): [references/product-editor.md](references/product-editor.md)
* Rendelések, Előfizetések és Kuponok kezelése: [references/orders-subscriptions-coupons.md](references/orders-subscriptions-coupons.md)
* Köszönő-/lemondási oldalak, Online link eszközök, Cégbeállítások és `/modconf`: [references/pages-tools-settings.md](references/pages-tools-settings.md)
