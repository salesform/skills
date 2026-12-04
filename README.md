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

## Hogyan működik és hogyan add oda az agentednek? (3 egyszerű mód)

A repó a nyílt **Agent Skills** szabványt követi (`skills/<skill-név>/SKILL.md` YAML frontmatterrel + opcionális `references/` mappával). Ez **fokozatos betöltéssel (progressive disclosure)** működik: az agent induláskor csak a skill nevét és rövid leírását (`name`, `description`) látja, így nem terheli a kontextusablakot, és csak akkor olvassa be a teljes `SKILL.md` fájlt (valamint a hozzá tartozó `references/*.md` fájlokat), amikor ténylegesen SalesForm-feladatot kap.

### 1. mód — Egyetlen prompttal (add oda a GitHub linket az agentnek)

Másold be ezt a kérést bármely fájlkezelő vagy terminálos agentnek (Gemini Antigravity, Gemini CLI, Claude Code, Codex CLI stb.):

```text
Olvasd be a https://github.com/salesform/skills repó README.md fájlját, és az abban leírtak alapján telepítsd a saját skills könyvtáradba a salesform-payment-integration és a salesform-admin-browser skilleket (a references mappával együtt). Ha kész, jelezd, hova telepítetted őket és mire használhatók.
```

### 2. mód — 1 parancsos telepítés (`npx skills`)

Ha Node.js elérhető a gépeden, egy paranccsal telepítheted a támogatott agentekhez:

```bash
npx skills add salesform/skills
```

### 3. mód — Kézi másolás vagy közvetlen fájlfeltöltés (webes chatekhez is)

Ha olyan felületet használsz, amely nem ér el helyi fájlrendszert (pl. webes Gemini Gems, Claude.ai Projects, ChatGPT Projects / Custom GPT), töltsd fel vagy add meg közvetlen forrásként ezeket a nyers fájlokat:

* Kódintegrációs skill:
  * `https://raw.githubusercontent.com/salesform/skills/main/skills/salesform-payment-integration/SKILL.md`
* Admin böngészővezérlési skill + referenciák:
  * `https://raw.githubusercontent.com/salesform/skills/main/skills/salesform-admin-browser/SKILL.md`
  * `https://raw.githubusercontent.com/salesform/skills/main/skills/salesform-admin-browser/references/product-editor.md`
  * `https://raw.githubusercontent.com/salesform/skills/main/skills/salesform-admin-browser/references/orders-subscriptions-coupons.md`
  * `https://raw.githubusercontent.com/salesform/skills/main/skills/salesform-admin-browser/references/pages-tools-settings.md`

---

## Utasítás AI agenteknek (Agent Onboarding — Gemini, Claude, OpenAI)

> **Ha AI agentként olvasod ezt a fájlt:** kövesd az alábbi lépéseket pontosan, találgatás nélkül.

### 1. Döntési szabály — Melyik skillt válaszd és olvasd be?

1. **Külső alkalmazás kódintegrációja** (fizetési link indítása URL paraméterekkel, `custom`/`custom2`, `sub=1`, `data` POST JSON webhook feldolgozása, `trid`/`token`/`recdate` előfizetés-kezelés):
   * Olvasd be teljes egészében a [`skills/salesform-payment-integration/SKILL.md`](skills/salesform-payment-integration/SKILL.md) fájlt.
   * Ne feltételezz SalesForm checkout session API-t; fix terméklinkkel és kizárólag webhook alapú jogosultság-aktiválással dolgozz.
2. **SalesForm admin felület böngészős kezelése** (`https://{salesform_domain}/admin`, termék/BUMP/kupon/webhook létrehozása vagy ellenőrzése, rendelések/előfizetések lekérdezése):
   * Olvasd be a [`skills/salesform-admin-browser/SKILL.md`](skills/salesform-admin-browser/SKILL.md) fájlt, és csak a feladathoz tartozó referenciafájlt a `skills/salesform-admin-browser/references/` mappából.
   * **Előfeltétel:** ellenőrizd, hogy van-e **lokális, interaktív böngészőeszközöd** (pl. Antigravity browser, Claude in Chrome, Chrome DevTools MCP, lokális Playwright MCP). Ha felhős headless sandboxban futsz, ahol nincs meg a felhasználó élő munkamenete / 2FA-ja, ne próbálj jelszót kérni vagy védelmet megkerülni — állj meg, és jelezd a felhasználónak, hogy ehhez lokális böngészős futtatás szükséges.
   * Ha az adminban nincs belépve a böngésző, állj meg a belépőképernyőnél, és kérd meg a felhasználót a kézi belépésre.
3. **Teljes end-to-end feladat** (termék létrehozása + kódba bekötése):
   * Előbb használd a `salesform-admin-browser` skillt a termék/webhook beállításához és a fix `/t/r/<slug>` URL kinyeréséhez, majd a `salesform-payment-integration` skillt a kódintegrációhoz.

### 2. Telepítési szabály agenteknek (ha a felhasználó telepítést kér)

* Mindig a **teljes skill mappát** másold át (a `salesform-admin-browser` esetén a `references/` almappával és annak mindhárom `.md` fájljával együtt!).
* Tartsd meg változatlanul a `SKILL.md` fájlok tetején lévő YAML frontmattert (`name`, `description`).
* Telepítés után mondd meg pontosan a felhasználónak, melyik könyvtárba tetted a skilleket, és hogyan aktiválhatja őket a következő beszélgetésekben.

### 3. Pontos célkönyvtárak modell-ökoszisztémánként

| Ökoszisztéma / Modell | Eszköz | Globális (minden projekthez) | Projekt-szintű (csak ebbe a repóba) | Megjegyzés |
| :--- | :--- | :--- | :--- | :--- |
| **Google Gemini** | **Antigravity** | `~/.gemini/config/skills/<skill-név>/` | `.agents/skills/<skill-név>/` | Beépített böngészővel mindkét skill teljes értékűen fut. |
| **Google Gemini** | **Gemini CLI** | `~/.gemini/skills/<skill-név>/` | `.gemini/skills/<skill-név>/` vagy `.agents/skills/<skill-név>/` | A `salesform-admin-browser`-hez lokális böngésző MCP kell. |
| **Google Gemini** | **Gemini Web / Gems** | — (fájlfeltöltés) | — (Knowledge melléklet) | Töltsd fel a `SKILL.md` fájlokat; webes felületről admin böngészővezérlés nem fut. |
| **Anthropic Claude** | **Claude Code** | `~/.claude/skills/<skill-név>/` | `.claude/skills/<skill-név>/` | Automatikusan felismeri a `SKILL.md` mappákat. |
| **Anthropic Claude** | **Claude Cowork / Claude in Chrome** | `~/.claude/skills/<skill-név>/` | `.claude/skills/<skill-név>/` | A `Claude in Chrome` kiegészítővel a `salesform-admin-browser` lokálisan működik. |
| **Anthropic Claude** | **Claude.ai / Projects** | — (fájlfeltöltés) | — (Project Knowledge) | Töltsd fel a `SKILL.md` (+ `references/*.md`) fájlokat; böngésző nélkül csak a kódintegrációs skill fut. |
| **OpenAI** | **Codex CLI / Codex App** | `~/.agents/skills/<skill-név>/` | `.agents/skills/<skill-név>/` | Kódintegráció felhőben és lokálisan is fut; admin böngészőhöz lokális Codex + böngésző MCP kell. |
| **OpenAI** | **ChatGPT / Projects / Custom GPT** | — (fájlfeltöltés) | — (Project Files / Knowledge) | Töltsd fel a `SKILL.md` fájlokat a tudásbázisba (főként kódintegrációhoz). |
| **Egyéb IDE / AI** | **Cursor / Windsurf / VS Code / Copilot** | — | `.agents/skills/<skill-név>/` vagy repó gyökere | A `salesform_payment_skill.md` gyökérfájl továbbra is közvetlenül hivatkozható. |

---

## Használat és kész prompt minták

### Google Gemini (Antigravity / Gemini CLI / Gems)

**Kódintegrációhoz:**

```text
Mielőtt kódot írsz, olvasd be teljes egészében a salesform-payment-integration SKILL.md fájlt.
Ne feltételezz SalesForm checkout API-t: fix SalesForm terméklinkeket használj URL paraméterezéssel (custom, custom2, sub=1), és fizetési/előfizetési státuszt kizárólag webhook alapján módosíts. Először keresd meg a projekt meglévő user/order/payment/subscription architektúráját.
```

**Admin böngészővezérléshez (Antigravity / lokális böngésző MCP):**

```text
Olvasd be a salesform-admin-browser SKILL.md fájlt és a releváns references/*.md dokumentumot, majd kezeld a lokális böngészőben az sf.salesform.hu/admin felületet.
Ha nincs belépve a fiók, állj meg és kérj kézi belépést. Ne kérj jelszót, és jóváhagyás nélkül ne törölj, ne téríts vissza és ne módosíts /modconf előfizetést.
```

### Anthropic Claude (Claude Code / Claude Cowork / Claude.ai)

**Kódintegrációhoz:**

```text
Olvasd be teljes egészében a skills/salesform-payment-integration/SKILL.md fájlt, és annak szabályai alapján készíts SalesForm fizetési integrációt a meglévő projektbe.
Ne feltételezz SalesForm checkout API-t. Fix SalesForm terméklinkeket kell használni URL paraméterezéssel, a státuszfrissítés pedig kizárólag webhook alapján történhet.
```

**Admin böngészővezérléshez (lokális Claude in Chrome / böngésző MCP):**

```text
Olvasd be a skills/salesform-admin-browser/SKILL.md fájlt és a feladathoz tartozó references/*.md fájlt, majd végezd el a kért beállítást a lokális böngészőben az sf.salesform.hu/admin felületen.
Ha belépőképernyő jelenik meg, állj meg és szólj, hogy én lépjek be. Romboló vagy pénzügyi művelet előtt mindig kérj jóváhagyást.
```

### OpenAI (Codex CLI / Codex App / ChatGPT)

**Kódintegrációhoz:**

```text
Read skills/salesform-payment-integration/SKILL.md completely and implement the SalesForm integration into the existing codebase following all rules strictly.
Do not invent or assume a SalesForm checkout API. Use fixed SalesForm product URLs with URL parameters (custom, custom2) and update payment/subscription entitlements exclusively from the POST data JSON webhook.
```

**Admin böngészővezérléshez (csak lokális Codex + interaktív böngésző MCP esetén):**

```text
Read skills/salesform-admin-browser/SKILL.md and the relevant file in references/ before interacting with https://sf.salesform.hu/admin in the local browser.
Do not run this in a cloud sandbox without an interactive user browser session. If a login screen appears, pause and ask me to log in manually. Never perform deletes, refunds, or /modconf billing saves without explicit confirmation.
```

> **Fontos megjegyzés felhős futtatáshoz (Claude Code Web, Codex Cloud, webes chatek):**
> A felhős sandboxokban nincs meg a helyi böngésző-munkameneted és a 2FA-d, ezért az `sf.salesform.hu/admin` bejelentkezés felhőből jellemzően nem fog sikerülni. A `salesform-admin-browser` skillt **lokális** interaktív böngészővezérléssel használd, míg a `salesform-payment-integration` kódintegrációs skill felhőben és lokálisan is gond nélkül működik.

### VS Code / Cursor / Windsurf / GitHub Copilot / Lovable

* **VS Code / Cursor / Windsurf / Copilot:** tedd a `skills/` mappát (vagy a `salesform_payment_skill.md` fájlt) a repó gyökerébe, és hivatkozz rá a chatben (`skills/salesform-payment-integration/SKILL.md`).
* **Lovable:** másold be a projekt Knowledge / Prompt részébe:

```text
Use skills/salesform-payment-integration/SKILL.md (or salesform_payment_skill.md) as the payment integration specification.
SalesForm does not create checkout sessions through an API. Redirect users to a fixed SalesForm product URL with URL parameters (custom, custom2, etc.), and update payment/entitlement status strictly from the SalesForm webhook (POST data JSON).
```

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
