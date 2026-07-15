# 00 Stílusguide

Ez a fájl a `01_Brand/` réteg operatív belépési pontja. A Fannihoz kapcsolódó importált írási szabályok kanonikus otthona nem itt van, hanem a `06_AI_Research_and_Skills/01_Stílusguide/` alatt.

## Kötelező olvasási sorrend generatív írásnál

1. `01_Brand/00_Stilusguide.md`
2. a feladathoz tartozó domain style fájl
3. `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Writing_Protocol.md`
4. `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Style_Profile.md` csak akkor, ha személyes, Fanni-hangú output kell
5. generálás a kötelező pipeline szerint
6. anti-slop check

## Két réteg

### Universal layer

A universal layer minden generatív szövegnél kötelező. Ide tartozik:

- briefkényszer;
- vázlatkényszer;
- logic-before-voice sorrend;
- anti-slop audit;
- annak eldöntése, hogy a voice layernek egyáltalán van-e helye.

Kanonikus forrása:
- `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Writing_Protocol.md`

### Voice layer

A voice layer csak akkor töltődik be, ha a szövegnek ténylegesen Fanni által írtnak kell hangzania.

Kanonikus forrása:
- `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Style_Profile.md`

Intézményi default:
- hivatalos KELER outputnál nem töltünk be automatikusan teljes Fanni-hangimitációt;
- a domain style + universal layer az alap;
- a voice layer csak explicit személyes szerzőség esetén kapcsolható be.

## Adapter fájlok a `01_Brand/` rétegben

- `01_Brand/Fanni_personal_style.md`: stabil belépési pont, de nem kanonikus szabályforrás
- `01_Brand/LinkedIn_Honlap_Writing_Protocol.md`: KELER-specifikus adapter LinkedInhez és honlaphoz, nem a Fanni-logika kanonikus otthona

## Kötelező generatív pipeline

Minden érintett generatív workflow ezt a sorrendet követi:

1. brief
2. vázlat
3. első logikai draft
4. második hangolt draft
5. anti-slop audit

A brief minimum mezői:

- `műfaj`
- `regiszter`
- `hossz`
- `központi feszültség`
- `konkrét anyag/példa`
- `mi tilos ebben a szövegben`

## Workflow-határok

### Generatív workflow-k

A jelenlegi kritikus készlet:

- `/sajat-stilus`
- `/linkedin-poszt`
- `/linkedin-honlap-iras`
- `/pr-valasz`
- `/komment-valasz`
- `/nagykovet`
- `/adat-sztori`
- `/email-valasz`

Ezek nem ugorhatnak közvetlenül a „write the text now” fázisra.

### Review és nem-generatív workflow-k

A review-jellegű workflow-k alapértelmezetten diagnosztikai módon működnek, nem ghostwriting-first módban. Default viselkedés:

- slop-diagnózis;
- thought-motion check;
- célzott rewrite csak kérésre vagy mintaként.

Ez a boundary akkor is érvényes, ha egyes review workflow-k teljes refaktorja későbbi hullámra marad.
