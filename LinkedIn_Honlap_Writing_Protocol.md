# LinkedIn és Honlap Writing Protocol Adapter

Ez a fájl KELER-specifikus adapter LinkedInhez és honlaphoz. Nem a Fanni-logika kanonikus otthona, hanem egy csatornaadapter a `01_Brand/` rétegen belül.

## Kötelező párosítás

LinkedIn vagy honlap szöveg írásánál mindig együtt használd:

1. `01_Brand/00_Stilusguide.md`
2. a megfelelő domain style fájlt
3. `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Writing_Protocol.md`
4. `06_AI_Research_and_Skills/01_Stílusguide/Fanni_Style_Profile.md` csak akkor, ha a szövegnek ténylegesen személyesen Fanni által írtnak kell hangzania

## Intézményi default

Hivatalos LinkedIn- vagy honlapszöveg esetén a default mindig:

- domain style + universal layer
- voice layer kikapcsolva

A teljes Fanni-voice itt nem alapbeállítás.

## LinkedIn-specifikus emlékeztető

A szöveg:

- gyorsan tegye láthatóvá a fő állítást;
- tartalmazzon konkrétumot, adatot vagy következményt;
- kerülje a brochure-hangot és az influenceres punchline-okat;
- mobilon is maradjon jól tagolható.

## Honlap-specifikus emlékeztető

A szöveg:

- információs hierarchiára épüljön;
- ne LinkedIn-ritmusból éljen;
- tájékozódást segítsen, ne hangulatot gyártson;
- terminológiában maradjon szigorúan konzisztens.

## Kötelező pipeline

1. brief
2. vázlat
3. első logikai draft
4. második hangolt draft
5. anti-slop audit
