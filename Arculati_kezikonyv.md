# KELER CCP Arculati Kézikönyv | Visual Identity Guide

> [!INFO] Státusz
> Ez a dokumentum a `01_Brand/arculat-css` mappában található CSS fájlok alapján készült, és **Obsidian-optimalizált** vizuális elemeket tartalmaz.
> *Utolsó frissítés: 2024. január*

---

## 🎨 Színek (Colors)

A KELER CCP arculata a kék árnyalataira épül, amely a megbízhatóságot és a pénzügyi stabilitást sugározza.

### Elsődleges színek (Primary Palette)

| Szín | Név | Hex | Leírás |
| :---: | :--- | :--- | :--- |
| <div style="background-color: #298FC2; width: 40px; height: 40px; border-radius: 5px;"></div> | **Primary Blue** | `#298FC2` | **Gombok, linkek, aktív elemek.** A KELER CCP fő márkaszíne. |
| <div style="background-color: #4EC3E0; width: 40px; height: 40px; border-radius: 5px;"></div> | **Secondary Cyan** | `#4EC3E0` | **Másodlagos gombok, hangsúlyos elemek.** Frissességet visz a designba. |
| <div style="background-color: #13294B; width: 40px; height: 40px; border-radius: 5px;"></div> | **Tertiary Dark** | `#13294B` | **Szövegszín, címsorok.** A kontraszt és olvashatóság alapja. |

### Árnyalatok (Shades)

| Színmód | Primary (`#298FC2`) | Secondary (`#4EC3E0`) |
| :--- | :--- | :--- |
| **Alap** | <div style="background-color: #298FC2; padding: 10px; color: white;">#298FC2</div> | <div style="background-color: #4EC3E0; padding: 10px; color: black;">#4EC3E0</div> |
| **50%** | <div style="background-color: #3FA8DC; padding: 10px; color: white;">#3FA8DC</div> | <div style="background-color: #6AD3ED; padding: 10px; color: black;">#6AD3ED</div> |
| **25%** | <div style="background-color: #68BEE9; padding: 10px; color: black;">#68BEE9</div> | <div style="background-color: #88DFF4; padding: 10px; color: black;">#88DFF4</div> |

### Kiegészítő színek (Additional)

> [!TIP] Felhasználás
> Ezek a színek biztosítják a felületek strukturálását és a vizuális hierarchiát.

* <span style="background-color: #879DBF; color: white; padding: 2px 5px; border-radius: 3px;">#879DBF</span> **Additional 100** (Szürkéskék) – Ikonok, letiltott gombok, másodlagos szövegek.
* <span style="background-color: #B7C4D8; color: black; padding: 2px 5px; border-radius: 3px;">#B7C4D8</span> **Additional 50** – Elválasztó vonalak, borders.
* <span style="background-color: #DFECF7; color: black; padding: 2px 5px; border-radius: 3px;">#DFECF7</span> **Additional 25** – Panelek háttere, finom kiemelések.
* <span style="background-color: #EFF7FD; color: black; padding: 2px 5px; border-radius: 3px;">#EFF7FD</span> **Additional 10** –  Input mezők háttere, halvány alapok.
* <span style="background-color: #C22929; color: white; padding: 2px 5px; border-radius: 3px;">#C22929</span> **PDF Red** – Csak PDF ikonokhoz és hibaüzenetekhez.

---

## 📐 Formák és Térközök (Shapes & Spacing)

Az arculat kerekített, barátságos, mégis professzionális formákat használ.

### Lekerekítések (Border Radius)

* **Gombok (Buttons)**: `60px` (Teljesen lekerekített, "Pill" forma).
  * *Példa:* <button style="background-color: #298FC2; color: white; border: none; padding: 10px 20px; border-radius: 60px; font-weight: bold;">Gomb felirat</button>
* **Kártyák és Konténerek**: `30px` (Erősen lekerekített sarkok).
  * *Használat:* Fő tartalmi blokkok, dobozok.
* **Belső elemek (pl. fejléc kártyán belül)**: `10px` vagy `12px`.
  * *Kombináció:* Gyakran csak a felső vagy alsó sarkok kerekítettek (`10px 10px 0px 0px`).

### Térközök (Spacing)

* **Padding (Belső margó)**:
  * Gombok: `10px 24px` (függőleges / vízszintes).
  * Kártyák fejléc: `16px 24px`.
  * Kártyák tartalom: `24px`.
* **Gap (Elemek közti rés)**: `10px` vagy `16px`.

---

## 🔤 Tipográfia (Typography)

Az arculat két fő betűtípust használ: a **Trebuchet MS**-t a strukturális elemekhez és az **Inter**-t a kisebb címkékhez.

### Példák

# H1 - Főcím (40px, Bold, #13294B)

## H2 - Alcím (30px, Bold, #13294B)

### H3 - Kiemelés (20px, Bold, #13294B)

**Szövegtörzs (Body)**
Ez egy példa a folyó szövegre (16px, Regular, #13294B). Jól olvasható, tiszta kontraszttal rendelkezik.

### Kiegészítő információ (Caption)

<span style="color: #879DBF; font-size: 13px;">Ez egy példa a másodlagos, kiegészítő szövegre (13px, #879DBF).</span>

---

## 🔘 Gombok és UI Elemek (UI Elements)

> [!example] Gomb Stílusok
> Az alábbi példák HTML/CSS segítségével vannak megjelenítve, hogy érzékeltessék a stílust.

| Típus | Státusz | Megjelenés (Példa) | CSS Leírás |
| :--- | :--- | :--- | :--- |
| **Primary** | Default | <button style="background-color: #298FC2; color: white; border: none; padding: 8px 16px; border-radius: 60px; font-weight: bold;">Primary</button> | `bg: #298FC2`, `text: #FFF` |
| **Secondary** | Default | <button style="background-color: #4EC3E0; color: #EFF7FD; border: none; padding: 8px 16px; border-radius: 60px; font-weight: bold;">Secondary</button> | `bg: #4EC3E0`, `text: #EFF7FD` |
| **Outlined** | Default | <button style="background-color: #EFF7FD; color: #879DBF; border: 2px solid #879DBF; padding: 6px 14px; border-radius: 60px; font-weight: bold;">Outlined</button> | `border: 2px solid #879DBF`, `bg: #EFF7FD` |
| **Disabled** | Inaktív | <button style="background-color: #879DBF; color: #EFF7FD; border: none; padding: 8px 16px; border-radius: 60px; font-weight: bold; cursor: not-allowed;">Disabled</button> | `bg: #879DBF`, `text: #EFF7FD` |

---

## 🖼️ Illusztrációs Stílus (Illustration Style)

> [!TIP] Piacválasztó kártyák & PPT grafikák
> A honlapon és prezentációkban használt vizuális stílus egységes megjelenést biztosít.

### Stílus jellemzők

| Tulajdonság | Leírás |
|:---|:---|
| **Típus** | Flat isometric corporate illustration (izometrikus perspektíva, vektoros érzet) |
| **Textúra** | Halftone pontminta (féltónus árnyékolás) |
| **Geometria** | Épületek, csövek, piacstruktúrák, rendszerelemek, konkrét tárgyalapú jelenetek |
| **Kontúrrendszer** | Erős, tiszta fehér vagy navy szerkezeti vonalak |
| **Kitöltési logika** | Tömör cyan vagy kék felületek, nem puszta outline-only rajz |

### Színvariációk

| Variáció | Háttér | Körvonal/Kitöltés | Használat |
|:---|:---|:---|:---|
| **Dark Mode** | Navy `#13294B` | Fehér + Cyan (`#4EC3E0`) | Honlap kártyák, PPT dark slides |
| **Light Mode** | Fehér `#FFFFFF` | Navy + Cyan (`#298FC2`) | Nyomtatott anyagok, light slides |

### Példák

*Elsődleges etalon assetek:*

* `01_Brand/Asset_Library/energiapiac.svg`
* `01_Brand/Asset_Library/gázpiacok.svg`
* `01_Brand/Asset_Library/tőkepiac.svg`

*További példák:*

*Lásd:* `04_Posztok/Vid_2025_in_numbers/graphics/`

* `Gas_Pipeline_System_Asset_26-01-06.png` – Gázvezeték rendszer (Dark Mode)
* `Financial_Market_Asset_26-01-06.png` – Pénzügyi szimbólumok (Light Mode)
* `gasTrading_General_Asset_26-01-06.png` – Gázkereskedelem (Dark Mode)
* `Securities_Trading_Asset_26-01-06.png` – Értékpapír kereskedés

### Tipográfia illusztrációkon

* **Számok (KPI):** Fehér, Extra Bold, 80-120px
* **Feliratok:** Fehér, Regular, 24-32px, lowercase spacing
* **Elhelyezés:** Középre igazított, az illusztráció fölött vagy mellett

### 🤖 AI Képgenerálás Útmutató (Prompt Guidelines)

> [!WARNING] Fontos szabályok
> Az AI-val generált képeknél ezeket a szabályokat kövesd a KELER stílushoz.

**✅ IGEN (használd):**
* `Flat isometric corporate illustration`
* `Dark mode hybrid KELER asset style`
* `Strong white contour structure`
* `Solid cyan filled shapes (#4EC3E0)`
* `Halftone dot shading only`
* `Concrete object-based scene`
* `Story-first composition`
* `Dark navy blue background (#13294B)`

**❌ NEM (kerüld):**
* `Glow effects`
* `3D realistic rendering`
* `Shadows, lighting effects`
* `Gradients`
* `Thin-outline-only line art`
* `No-fill prompt logic as default`
* `Abstract cyber/network scene as default`
* `Crowded, over-detailed scenes`
* `Photorealistic style`
* `Text, captions, typography`

**Példa prompt (Dark Mode):**

```
Create a square 1:1 isometric corporate illustration in the exact visual language of KELER CCP asset library.
Use the style of energiapiac.svg, gázpiacok.svg and tőkepiac.svg as the primary visual reference.
Dark navy blue background (#13294B). Strong clean white contour structure and solid cyan (#4EC3E0) filled shapes.
Flat vector-like rendering, subtle halftone dot shading only, no glow, no gradients, no soft shading.
Build a concrete object-based scene with one clear focal point and a readable visual story.
No text, no logos, no photorealism, no 3D render look.
```

---

## 📊 PPT Prezentáció Sablon (PowerPoint Template)

> [!INFO] Forrás
> A `01_Brand/arculat-css/sablon.ppt.pptx` fájlból kinyert stílusjellemzők.

### Színséma (KELER Theme)

| Slot | Szín | HEX | Használat |
|:---|:---|:---|:---|
| **Accent 1** | <span style="background-color: #5CC0DE; color: black; padding: 2px 8px; border-radius: 3px;">Cyan</span> | `#5CC0DE` | Fő kiemelés, grafikonok |
| **Accent 2** | <span style="background-color: #338BBF; color: white; padding: 2px 8px; border-radius: 3px;">Blue</span> | `#338BBF` | Másodlagos kiemelés |
| **Accent 3** | <span style="background-color: #1A254B; color: white; padding: 2px 8px; border-radius: 3px;">Navy</span> | `#1A254B` | Háttér, címek |
| **Accent 4** | <span style="background-color: #171715; color: white; padding: 2px 8px; border-radius: 3px;">Black</span> | `#171715` | Szöveg, kontraszt |
| **Accent 5** | <span style="background-color: #555554; color: white; padding: 2px 8px; border-radius: 3px;">Gray</span> | `#555554` | Másodlagos szöveg |
| **Accent 6** | <span style="background-color: #B1B1B2; color: black; padding: 2px 8px; border-radius: 3px;">Light Gray</span> | `#B1B1B2` | Háttérelemek |

### Betűtípusok (Fonts)

| Típus | Betűtípus | Használat |
|:---|:---|:---|
| **Major (Címsorok)** | **Pluto Black** | Slide címek, nagy feliratok |
| **Minor (Szövegtörzs)** | **Poppins** | Bullet points, tartalmi szöveg |

### Slide Layouts (11 db)

A sablon 11 előre definiált elrendezést tartalmaz:

1. Címdia (Title Slide)
2. Tartalomjegyzék
3. Section Header
4. Tartalom + Kép
5. Két oszlopos
6. Grafikon dia
7. Idézet / Highlight
8. Összefoglaló
9-11. Egyéb variációk

### Sablon fájl

📁 **Elérési út:** `01_Brand/arculat-css/sablon.ppt.pptx`

---

## 🔗 Kapcsolódó dokumentumok (Crosslinks)

* [[00_Home]] – Tudástár Kezdőlap
* [[LinkedIn_style.md]] – Kommunikációs stílusguide
* [[Honlap_style]] – Honlap specifikus stílusok
* [[arculat-css/Colors.css]] – Eredeti CSS színkódok
* [[arculat-css/Typography.css]] – Eredeti CSS tipográfia

# arculat #design #css #keler_brand #visual_identity #obsidian_ui