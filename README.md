# SalesForm Agent Skills

AI agenteknek készült hivatalos skill-gyűjtemény a SalesForm rendszerhez: egyrészt külső szoftverek fizetési/webhook kódintegrációjához, másrészt a SalesForm admin felületének (`https://{domain}/admin`, pl. `sf.salesform.hu/admin`) megbízható böngészővezérléséhez.

---

## Elérhető skillek

| Skill | Cél és mire való | Hol fut megbízhatóan | Fő fájl |
| :--- | :--- | :--- | :--- |
| **`salesform-payment-integration`** | Külső szoftver (SaaS, webshop, webalkalmazás) összekötése SalesFormmal: fix terméklink paraméterezése, `custom`/`custom2`, `sub=1`, `data` POST JSON webhook (`status=true`/`false`/`cancel`), előfizetés (`trid`/`token`/`recdate`), csomagváltás, kártyacsere és lemondás. | Bárhol (felhő és lokális kódoló agentek) | [`skills/salesform-payment-integration/SKILL.md`](skills/salesform-payment-integration/SKILL.md) |
| **`salesform-admin-browser`** | A SalesForm admin felület vezérlése böngészőben: termék/ajánlat létrehozása és szerkesztése, fix `/t/r/...` link kinyerése, webhook és átirányítás beállítása, BUMP és ismétlődő fizetés/TRIAL, kuponok, rendelések, előfizetések, köszönő-/lemondási oldalak és UTM kampánylinkek. | **Csak lokális, interaktív böngészővel** (felhős headless sandboxban a belépés/2FA miatt jellemzően elbukik) | [`skills/salesform-admin-browser/SKILL.md`](skills/salesform-admin-browser/SKILL.md) |

> **Visszafelé kompatibilitás:** A gyökérkönyvtárban lévő [`salesform_payment_skill.md`](salesform_payment_skill.md) változatlanul megmaradt a korábbi linkek és promptok miatt. Elsődleges szabványos forrásként a `skills/` alatti `SKILL.md` fájlokat használd.

---

## Hogyan működik együtt a két skill?

```text
1. [salesform-admin-browser]
   Az agent megnyitja a lokális böngészőben a https://{salesform_domain}/admin oldalt
   → létrehozza/beállítja a terméket, az árat, a számlázást és a webhook URL-t
   → kinyeri a termék fix rendelési linkjét: https://{salesform_domain}/t/r/{termek_slug}

2. [salesform-payment-integration]
   A fejlesztő agent beépíti a kódbázisba a fix terméklinket
   → URL paraméterekkel (custom, custom2, email, name, sub=1) indítja a fizetést
   → feldolgozza a SalesForm webhook data POST JSON payloadját
   → kizárólag webhook alapján aktivál/frissít jogosultságot és előfizetést
```

---

## Repó szerkezete

```text
salesform/skills/
├── README.md
├── salesform_payment_skill.md                          # Korábbi közvetlen fájl (visszafelé kompatibilitás)
└── skills/
    ├── salesform-payment-integration/
    │   └── SKILL.md                                    # Kódintegrációs skill (YAML frontmatter + teljes spec)
    └── salesform-admin-browser/
        ├── SKILL.md                                    # Böngészővezérlési skill (auth, buktatók, route-ok, playbookok)
        └── references/
            ├── product-editor.md                       # Terméklista + 4 SmartWizard fül, CKEditor 4, ismétlődő/TRIAL, Webhook
            ├── orders-subscriptions-coupons.md         # Rendelések, Előfizetők, Kuponok (létrehozás, generálás, CSV)
            └── pages-tools-settings.md                 # Köszönő-/lemondási oldal, Magic/UTM link, Cégbeállítások, /modconf
```

---

## Használat különböző AI rendszerekben

### Antigravity / Claude Code / Agent Skills kompatibilis eszközök

A `skills/<skill-név>/SKILL.md` könyvtárszerkezet közvetlenül követi a szabványos Agent Skills formátumot. Másold be a kívánt skill mappát (vagy mindkettőt) a projekt vagy a felhasználó `.claude/skills/` / `.gemini/` / workspace `skills/` könyvtárába.

**Kódintegrációhoz (felhőben és lokálisan):**

```text
Mielőtt kódot írsz, olvasd be teljes egészében a skills/salesform-payment-integration/SKILL.md fájlt.
Ne feltételezz SalesForm checkout API-t: fix SalesForm terméklinkeket használj URL paraméterezéssel, és fizetési státuszt kizárólag webhook alapján módosíts. Először vizsgáld meg a projekt meglévő user/order/payment/subscription architektúráját.
```

**Admin böngészővezérléshez (lokális interaktív böngészővel, pl. Antigravity browser, Claude in Chrome, Chrome DevTools MCP):**

```text
Olvasd be a skills/salesform-admin-browser/SKILL.md fájlt és a releváns references/*.md dokumentumot, majd kezeld az sf.salesform.hu/admin felületet.
Ha nincs belépve a böngésző, állj meg és szólj, hogy én lépjek be kézzel. Ne kérj jelszót, és jóváhagyás nélkül ne törölj, ne téríts vissza és ne módosíts /modconf előfizetést.
```

> **Fontos megjegyzés felhős futtatáshoz (pl. Claude Code Web / Codex Cloud):**
> A felhős sandboxokban nincs meg a helyi böngésző-munkameneted és a 2FA-d, ezért az `sf.salesform.hu/admin` bejelentkezés felhőből jellemzően nem fog sikerülni. A `salesform-admin-browser` skillt **lokális** böngészővezérléssel használd, míg a `salesform-payment-integration` kódintegrációs skill felhőben és lokálisan is gond nélkül használható.

### VS Code / Cursor / Windsurf / GitHub Copilot

Helyezd a `skills/` mappát (vagy a `salesform_payment_skill.md` fájlt) a repó gyökerébe, és hivatkozz rá a chatben:

```text
Használd a skills/salesform-payment-integration/SKILL.md fájlt elsődleges specifikációként a SalesForm integrációhoz.
Ne feltételezz SalesForm checkout API-t; fix terméklinkkel és webhook alapú státuszkezeléssel dolgozz.
```

### Lovable

Lovable-ben add meg a projekt knowledge / prompt részében a fizetési integráció alapszabályait:

```text
Use skills/salesform-payment-integration/SKILL.md (or salesform_payment_skill.md) as the payment integration specification.
SalesForm does not create checkout sessions through an API. Redirect users to a fixed SalesForm product URL with URL parameters (custom, custom2, etc.), and update payment/entitlement status strictly from the SalesForm webhook (POST data JSON).
```

---

## Gyors áttekintés: `salesform-payment-integration`

* **Alapelv:** Nincs checkout session API — fix SalesForm terméklinket (`https://{salesform_domain}/t/r/{termek_slug}`) paraméterezünk (`name`, `email`, `telephone`, `invoice_*`, `coupon`, `qty`, `wqty`, `custom`, `custom2`, `sub=1`).
* **Ajánlott SaaS mapping:** `custom = payment_attempt_id`, `custom2 = plan_id / product_id / service_id / tenant_id`.
* **Webhook:** `POST` kérés `data` mezőben JSON-kódolva. Csak webhook alapján szabad jogosultságot aktiválni (`status=true` fizetve, `status=false` sikertelen/átutalás függőben, `status=cancel` lemondva); a sikeres redirect URL kizárólag UX célú.
* **Előfizetés:** mentsd a `trid`, `token`, `recdate`, `day`, `time` mezőket.
  * Csomagváltás: `https://{salesform_domain}/t/r/{uj_termek_slug}/{korabbi_trid}/{korabbi_token}`
  * Bankkártya csere: `https://{salesform_domain}/t/r/repay/{trid}/{token}`
  * Lemondás: `https://{salesform_domain}/index/cancel/{token}`

### Kódintegrációs ellenőrzőlista

* Fix SalesForm terméklink paraméterezve `custom`/`custom2` értékekkel (URL-kódolva)
* `sub=1` csak validált adatokkal használva
* Webhook beolvassa és biztonságosan dekódolja a `data` mezőt (hibás JSON nem aktivál)
* Idempotens feldolgozás (dupla webhook nem aktivál kétszer)
* `status=true` aktivál, `status=false` nem aktivál, `status=cancel` lemondja az előfizetést
* `trid`/`token`/`recdate` mentése előfizetésnél és helyes upgrade URL képzése

---

## Gyors áttekintés: `salesform-admin-browser`

* **Belépés:** Ellenőrzi az `ul.side-nav` / `/admin/logout` jelenlétét; login képernyőnél megáll és kéri a felhasználó kézi belépését.
* **Legfontosabb UI-szabályok:**
  * Termékszerkesztő (`/admin/product/<id>`) 4 SmartWizard fülére és zárt accordionjaira előbb rá kell kattintani.
  * Leírások/e-mailek **CKEditor 4** példányok (`CKEDITOR.instances[...].setData(...)` vagy `Forráskód` gomb).
  * `#otpOption`, `#cibOption`, `#stripeOption` opcióinak `value` attribútuma azonos — **felirat alapján** kell választani + `change` eseményt kiváltani.
  * Fix terméklink vágólap nélkül kiolvasható a `/admin/products` oldalon a `button.copylink` elem `data-clipboard-text` attribútumából.
  * Szigorú jóváhagyás-köteles műveletek: törlések, `Teszt Adatok Törlése`, `Visszatérítés`, `Átutalássá alakít`, előfizetés `Terhelés`/`Törlés`, és `/modconf` mentés/szüneteltetés/lemondás.

---

## Licenc

A repó szabadon használható SalesForm-integrációk és automatizált admin munkafolyamatok készítéséhez, belső dokumentációként vagy AI agent skillként.
