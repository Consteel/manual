---
sidebar_position: 2
---
# A Consteel 20 újdonságai

A Consteel 20 új számítási módszereket, stabilitásvizsgálatokat és rugalmasabb modellezési lehetőségeket hoz, és megteszi az első lépéseket a **második generációs (2G) Eurocode-ok** felé. Mivel a végleges 2G szabványok és a legtöbb Nemzeti Melléklet még nem érhető el, az átállás két verzióban történik: a Consteel 20 lerakja az alapokat, és BETA állapotban bevezeti az első 2G EN 1990 és EN 1993 funkciókat, a teljes bevezetés pedig a Consteel 21-ben várható.

## 2G EUROCODE-OK (BETA)

:::info
A 2G Eurocode funkciók BETA állapotban érhetők el, amíg a teljes analízis és szabványos tervezés támogatása el nem készül.
:::

- **Optimalizált EC3 tervezés** – a szabványos tervezési funkciók az új EC3 számításokhoz igazodva át lettek dolgozva, és a vizsgálatok mostantól párhuzamosan, gyorsabban futnak.
- **A kihajlási alakok automatikus osztályozása** – egy új utófeldolgozó lépés szétválasztja a kilengő és nem kilengő alakokat, majd a nem kilengő alakokat típus szerint osztályozza (kihajlás, csavarási kihajlás, elcsavarodó kihajlás, kifordulás), és hozzárendeli őket a 2G EN 1993-1-1 megfelelő kihajlási görbéihez.
- **Nem egyenletes csökkentő tényezők** – a csökkentő tényező a rúd mentén a tényleges kihajlási alakból kerül meghatározásra, így az általános módszer alternatívájaként a GNIA-hoz közeli eredményt ad.
- **Rugalmas-képlékeny keresztmetszeti ellenállás** – a 2. keresztmetszeti osztály határán éppen túl lévő, ún. semi-compact keresztmetszetek az EN 1993-1-1 B melléklete szerint tervezhetők.
- **Frissített teherkombinációk** – az automatikus kombinációgenerálás támogatja a 2G CC1, CC2 és CC3 következményi osztályokat.

Részletek a [Szabványos tervezés](../manual/9_0_standard-design/index.mdx) fejezetben.

![Nem egyenletes csökkentő tényező](img/cs20-non-uniform-reduction-factor.png)


## ÚJ ANALÍZIS ÉS TERVEZÉSI LEHETŐSÉGEK

#### Részmodellek konzisztens analízise

Mostantól minden teherkombinációhoz megadható, hogy csak a kiválasztott rudak vagy modellrészek vegyenek részt a számításban, miközben az eredmények a teljes modellhez kapcsolódnak. Jellemző alkalmazási területek: merevítőrendszerek imperfekciós alakjainak előállítása, építési fázisok egyszerűsített analízise ideiglenes támaszokkal, valamint a szelemenek vagy a burkolat kihagyása a tűzteher-kombinációkból. Lásd az [Analízis beállítások](../manual/8_0_structural-analysis/8_3_analysis-settings.md) fejezetet.

![Részmodellek konzisztens analízise](img/cs20-model-portions.png)


#### TRUSS végeselem

Az új **TRUSS végeselem** a sok alacsony sajátértékű alakkal rendelkező rácsos tartókat és merevítéseket részmodellek megadása nélkül is kezeli. A két végén csuklós rudakra analitikus kihajlásvizsgálatot végez az EN 1993-1-1 szerint, az általános módszer alternatívájaként. Lásd a [Végeselemek](../manual/8_0_structural-analysis/8_1_finite-elements.md) fejezetet.

#### Tömör kör szelvényű rudak stabilitása

A tömör kör szelvényű rudak, amelyek eddig csak húzásra voltak ellenőrizhetők, mostantól stabilitásra is vizsgálhatók az EN 1993-1-1 szerint.

#### Támaszreakciók burkolóábrái

A burkolóábrák megmutatják a szélső támaszreakciókat az összes teherkombinációból, ami megkönnyíti az alapok méretezését. Lásd az [Analízis eredmények](../manual/8_0_structural-analysis/8_5_analysis-results.md#burkoló-ábrák) fejezetet.

![Támaszreakciók burkolóábrái](img/cs20-reaction-force-envelope.png)


## PARAMETRIKUS MODELLEZÉS ÉS DESCRIPT KÖNYVTÁR

A **Project Center** új parametrikus konfigurációkat kínál napelem-tartószerkezetekhez, hidegen alakított acél rácsos tartókhoz és hidegen alakított falpanelekhez. A **Descript könyvtár** új szkriptjei:

- oromfali attikák teherhordó és hosszlyukas, csúszó kapcsolatokkal,
- övmerevítők a főtartók és a szelemenek között,
- darupálya-konzolok,
- rúd- és felületkihúzás FALCON szélszimulációk előkészítéséhez,
- többhajós tetők hóterhe (EN 1991-1-3, 5.3.4),
- nyeregtetős előtetők szélterhe (EN 1991-1-4, 7.3).

## ADATCSERE ÉS MUNKAFOLYAMAT

- A **Smart Link** (okos kapcsolati elem) az adatátvitel során megtartja az elforgatott keresztmetszeteket és a rudak külpontosságának irányát.
- Elérhető a **francia nyelvű felhasználói felület**.
- Frissültek az **integrációk**: IDEA StatiCa Connection 26 és Tekla Structures 2026.
- **Kisebb fejlesztések:** részletesebb hibaüzenetek az analízis során, új, előre definiált zz,w típusú támasz, védelem a másoláskor véletlenül létrejövő duplikációk ellen, valamint online felhasználókezelés és előfizetési adatok a személyes fiókban.