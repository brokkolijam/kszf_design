# 🎨 Stílusguide

A KELER CCP kommunikációs stílusainak és arculati elemeinek gyűjteménye.

---

## 📋 Mikor melyik fájlt használd?

```mermaid
flowchart TD
    A[Mit készítesz?] --> B{Platform?}
    B -->|LinkedIn| C{Személyes vagy céges?}
    B -->|Weboldal| D[[Honlap_style.md]]
    B -->|Mindkettő| E[[Honlap_vs_LinkedIn_comparison.md]]
    
    C -->|Céges @KELER CCP| F[[LinkedIn_style.md]]
    C -->|Személyes profil| G{Kinek?}
    
    G -->|Fanni| H[[Fanni_personal_style.md]]
    G -->|Vezetők/Sales| I[08_Automation_prompts/Regiszterek]
    
    A --> J{Vizuális elem?}
    J -->|Igen| K[[Arculati_kezikonyv.md]]
    
    A --> L{Fordítás/terminológia?}
    L -->|Igen| M[[CCP_Glossary_HU-EN.md]]
    
    A --> N{Szabályozási hivatkozás?}
    N -->|Igen| O[[Regulatory_references.md]]
```

---

## 📁 Fájlok áttekintése

### Kommunikációs stílusok

| Fájl | Mikor használd? |
|------|-----------------|
| [[AI_Slop_Utmutato.md\|AI Slop Útmutató]] | Szöveg, kép és vizuális elemek generálásakor (Tiltólisták, anti-slop) |
| [[LinkedIn_style.md\|LinkedIn Style]] | Céges LinkedIn posztok, cikkek |
| [[Honlap_style.md\|Honlap Style]] | Weboldal szövegezés (magyar) |
| [[Honlap_vs_LinkedIn_comparison.md\|Összehasonlítás]] | Ha mindkét platformra írsz |
| [[Fanni_personal_style.md\|Fanni personal]] | Személyes stílusok (akadémiai, esszé, professzionális) |
| [[Fanni_thinkingflow.md\|Fanni thinkingflow]] | Nyers, asszociatív, filozofikus gondolatmenet |

### Vizuális és arculati

| Fájl | Mikor használd? |
|------|-----------------|
| [[Arculati_kezikonyv.md\|Arculati kézikönyv]] | Logók, színek, tipográfia |
| [[arculat-css/\|CSS tokenek]] | Webes implementáció |

### Referencia anyagok

| Fájl | Mikor használd? |
|------|-----------------|
| [[CCP_Glossary_HU-EN.md|Fogalomtár HU-EN]] | Fordítás, szakkifejezések |
| [[Regulatory_references.md|Szabályozás]] | EMIR, REMIT, ACER hivatkozások |
| [[Comms_strategy.md|Stratégia]] | Hosszú távú célok, KPI-ok |

---

## ⚡ Gyorsindítás

| Feladat | Kezdd itt |
|---------|-----------|
| LinkedIn poszt írása | [[LinkedIn_style.md]] + [[../08_Automation_prompts/00_Automation_prompts_guide|Promptok]] |
| Honlap szöveg | [[Honlap_style.md]] |
| Prezentáció | [[Arculati_kezikonyv.md]] (színek, logók) |
| Fordítás | [[../06_Fogalomtár/Master_Glossary_HU-EN.md]] |
| Szabályozási hivatkozás | [[Regulatory_references.md]] |

---

**Kapcsolódó:** [[../00_Home\|🏠 Home]] | [[../08_Automation_prompts/00_Automation_prompts_guide\|🤖 Automation Prompts]]
