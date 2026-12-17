# 🚀 MISSIONpossible – projektterv

> **EXPLORE. CREATE. COLLABORATE. LEVEL UP.**
> *Fedezz fel! Alkoss! Működj együtt! Lépj szintet!*

Játékosított, küldetésalapú készségfejlesztő webalkalmazás fiataloknak a **Tech4Study** arculatához igazítva. A felhasználók egyénileg, párban vagy csapatban küldetéseket vállalnak, a sikeres teljesítésért virtuális jutalompontot, **Budgetet (B)** kapnak, a platform pedig láthatóvá teszi az aktivitásukat és a fejlődésüket.

**Csapat:** _[csapatnév]_ · **Tagok:** _[nevek]_ · **Évfolyam:** 9. · **Dátum:** _[dátum]_

---

## Tartalom

1. [Koncepció dióhéjban](#1-koncepció-dióhéjban)
2. [Módszertan: Design Thinking](#2-módszertan-design-thinking)
3. [MISSION 01 – DISCOVER: felhasználói igényfelmérés](#3-mission-01--discover-felhasználói-igényfelmérés)
4. [MISSION 02 – INVENT: 12 küldetés](#4-mission-02--invent-12-küldetés)
5. [MISSION 03 – THINK SYSTEM: rendszerterv](#5-mission-03--think-system-rendszerterv)
6. [MISSION 04 – DESIGN: arculat és képernyőtervek](#6-mission-04--design-arculat-és-képernyőtervek)
7. [MISSION 05 – PROTOTYPE: kattintható prototípus](#7-mission-05--prototype-kattintható-prototípus)
8. [MISSION 06 – TEST & IMPROVE: tesztelés](#8-mission-06--test--improve-tesztelés)
9. [MISSION 07 – PITCH](#9-mission-07--pitch)
10. [Csapatmunka dokumentációja](#10-csapatmunka-dokumentációja)
11. [Egyéni önreflexió (sablon)](#11-egyéni-önreflexió-sablon)
12. [Leadandók ellenőrzőlistája](#12-leadandók-ellenőrzőlistája)

---

## 1. Koncepció dióhéjban

**Probléma.** A készségfejlesztés sokszor monoton, nehezen mérhető, a fiatalok nem kapnak azonnali visszajelzést, és nem látják, mennyit fejlődtek.

**Megoldás.** Egy webalkalmazás, ahol a tanulás **küldetésekből** áll:

- a küldetések három típusba tartoznak: **STEM**, **Soft skill**, **Hybrid**;
- a teljesítést a diák igazolja (link, fájl, reflexió), egy **mentor** ellenőrzi, és jóváhagyás után a rendszer **Budgetet** ír jóvá;
- a diák látja a saját egyenlegét, a teljesített küldetéseit és a **kompetenciaprofilját** (miben erős, mit érdemes még fejlesztenie).

**Egyedi érték.**

| Jellemző | Miért számít? |
|---|---|
| Kompetenciaprofil, nem csak pontgyűjtés | A Budget mellett látszik, *milyen készséget* fejlesztettél. |
| Mentori visszajelzés | A visszaküldés indoklással tanít, nem csak elutasít. |
| Bővíthető adatmodell | Új küldetés és mentor kódolás nélkül, az admin felületen vehető fel. |
| Csapat- és egyéni út | Mindenki megtalálja a számára kényelmes formát. |
| Átlátható, csalásbiztos jóváírás | Ugyanazért a teljesítésért nem lehet kétszer jutalmat kapni. |

**Kettős tanulási hatás.** A diákok küldetéseket terveznek másoknak, miközben saját maguk is egy komplex készségfejlesztő küldetést teljesítenek.

---

## 2. Módszertan: Design Thinking

| Lépés | Mit jelent 9. évfolyamon? | Melyik MISSION? |
|---|---|---|
| 01 · Empatizálás | Ismerd meg, kinek készül az app. Kérdezz, hallgass. | 01 |
| 02 · Definiálás | Fogalmazd meg egy mondatban a problémát. | 01–03 |
| 03 · Ötletelés | Gyűjts sok megoldást, utána válassz indokoltan. | 02, 04 |
| 04 · Prototípus | Tedd láthatóvá, kattintható legyen. | 04–05 |
| 05 · Tesztelés | Próbáld ki másokkal, javíts a visszajelzés alapján. | 06–07 |

```mermaid
flowchart LR
  A["01 Empatizálás"] --> B["02 Definiálás"] --> C["03 Ötletelés"] --> D["04 Prototípus"] --> E["05 Tesztelés"]
  E -. "visszajelzés → újragondolás → továbbfejlesztés" .-> A
```

**Problémamegfogalmazás (POV-mondat):**
> A 9–13. évfolyamos diákoknak olyan, játékos formában működő felületre van szükségük, ahol a készségfejlesztésük **látható, visszajelzéssel kísért és jutalmazott**, mert így motiváltabbak maradnak és vissza is térnek.

---

## 3. MISSION 01 – DISCOVER: felhasználói igényfelmérés

### 3.1 Célcsoport

Elsődlegesen 9–13. évfolyamos diákok. Másodlagosan mentorok (tanárok, diákmentorok) és az adminisztrátorok.

### 3.2 Kérdőív (kb. 3 perc kitöltés)

| # | Kérdés | Típus |
|---|---|---|
| 1 | Hányadik évfolyamra jársz? | egy választás |
| 2 | Mennyire szeretsz iskolán kívül új dolgokat tanulni? | 1–5 skála |
| 3 | Mi motiválna leginkább egy küldetés teljesítésére? | többes választás: pont/jutalom, ranglista, jegyre vagy igazolásra való beszámítás, barátokkal közös munka, saját fejlődés láthatósága, egyéb |
| 4 | Melyik küldetéstípus érdekelne? | többes választás: STEM, soft skill, hybrid |
| 5 | Egyedül, párban vagy csapatban dolgoznál szívesebben? | egy választás |
| 6 | Mennyi időt szánnál egy küldetésre? | egy választás: ≤30 perc, 30–90 perc, 1–3 óra, több nap |
| 7 | Mi tartana vissza a részvételtől? | nyitott |
| 8 | Mitől térnél vissza az alkalmazásba hetente? | nyitott |
| 9 | Melyik eszközön használnád leginkább? | telefon / laptop / mindkettő |
| 10 | Mit szeretnél látni a profilodban a fejlődésedről? | nyitott |

### 3.3 Mini-interjú (3–5 fő, 10 perc)

1. Mesélj egy olyan alkalomról, amikor valami új dolgot tanultál és büszke voltál rá!
2. Mi volt a legunalmasabb tanulási feladat, és miért?
3. Milyen visszajelzést szeretsz kapni, és kitől?
4. Mit gondolsz egy pontgyűjtős rendszerről? Mikor motivál, és mikor idegesítő?
5. Mi lenne a tökéletes jutalom egy küldetés után?

### 3.4 Eredmények (a felmérés után töltendő ki)

| Kérdés | Válaszadók száma | Fő tanulság |
|---|---|---|
| _[pl. 3. kérdés]_ | _[N]_ | _[…]_ |
| _[pl. 6. kérdés]_ | _[N]_ | _[…]_ |
| _[pl. 7. kérdés]_ | _[N]_ | _[…]_ |

**Összegzés (3–5 mondat):** _[Mit tanultatok? Milyen döntést hoztatok emiatt?]_

### 3.5 Perszónák (a valós eredmények alapján véglegesítendő)

Az alábbi két perszóna **kiinduló hipotézis**. Az igényfelmérés után írjátok át a valós adatokra.

| | **„Dani" – a felfedező** | **„Réka" – a szervező** |
|---|---|---|
| Évfolyam | 9. | 11. |
| Cél | Új készségeket kipróbálni, látni a fejlődését | Csapatot vezetni, referenciát gyűjteni |
| Motiváció | Pont, ranglista, kihívás | Igazolható eredmény, mentori visszajelzés |
| Frusztráció | Túl hosszú, unalmas feladatok | Átláthatatlan jóváhagyás, nincs visszajelzés |
| Eszköz | Telefon | Telefon és laptop |

---

## 4. MISSION 02 – INVENT: 12 küldetés

### 4.1 Budget-számítási irányelv

> **B = időigény (perc) ÷ 3 × nehézségi szorzó** (könnyű ×1,0 · közepes ×1,25 · nehéz ×1,5), 5-re kerekítve. Csapatküldetésnél az érték **fejenként** jár, ha a személyes hozzájárulás igazolt.

A főadmin ezt az értéket küldetésenként felülbírálhatja.

### 4.2 Áttekintés

| # | Név | Kategória | Forma | Idő | Budget |
|---|---|---|---|---|---|
| 1 | Bughunter | STEM · informatika | egyéni | 90 perc | 30 B |
| 2 | Logikai labirintus | STEM · matek/logika | páros | 60 perc | 25 B |
| 3 | Tojásmentő mérnökök | STEM · mérnöki tervezés | csapat (3–4) | 120 perc | 50 B |
| 4 | Házi laboratórium | STEM · természettudomány | egyéni | 60 perc | 25 B |
| 5 | MI-detektív | STEM · MI-használat | egyéni | 45 perc | 20 B |
| 6 | Mini-óra | Soft · tudásmegosztás | egyéni | 90 perc | 30 B |
| 7 | Hét nap, hét mondat | Soft · önismeret | egyéni | 7 × 5 perc | 15 B |
| 8 | Osztályprogram-szervezők | Soft · szervezőkészség | csapat (3–5) | 180 perc | 60 B |
| 9 | 60 másodperces sztori | Soft · kreativitás | páros | 90 perc | 30 B |
| 10 | Robot a mindennapokra | Hybrid | csapat (4–5) | 5 óra | 100 B |
| 11 | Startup-pitch 3 percben | Hybrid | csapat (3–4) | 4 óra | 80 B |
| 12 | Iskolai problémavadászat | Hybrid | csapat (3–5) | 4 óra | 80 B |

### 4.3 A küldetések kidolgozása

#### 🔬 1. Bughunter
- **Kategória:** STEM · informatika
- **Feladat:** Kapsz egy rövid (20–40 soros), szándékosan hibás programot (a mentor ad hozzá). Találd meg és javítsd ki a hibákat, majd írd le, hogyan kerested őket.
- **Kompetenciák:** algoritmikus gondolkodás, problémamegoldás, kritikus gondolkodás
- **Forma / idő:** egyéni · 90 perc
- **Budget:** 30 B
- **Feltétel és igazolás:** a javított kód lefut a tesztbemenetekkel (link vagy fájl) + 3–5 mondatos hibanapló (mit találtál, hogyan).

#### 🔬 2. Logikai labirintus
- **Kategória:** STEM · matematika/logika
- **Feladat:** Készítsetek 5 különböző nehézségű logikai feladványt megoldókulccsal, majd oldjátok meg egy másik pár feladványait.
- **Kompetenciák:** logikai gondolkodás, absztrakció, együttműködés
- **Forma / idő:** páros · 60 perc
- **Budget:** 25 B fejenként
- **Feltétel és igazolás:** feladatlap + megoldókulcs feltöltve; a másik pár visszaigazolja, hogy megoldotta és érthető volt.

#### 🔬 3. Tojásmentő mérnökök
- **Kategória:** STEM · mérnöki tervezés
- **Feladat:** Tervezzetek és építsetek olyan szerkezetet, amely épségben megvéd egy nyers tojást 1–2 méteres esésnél. Rendelkezésre álló anyagok: papír, szívószál, ragasztószalag, zsineg.
- **Kompetenciák:** mérnöki gondolkodás, prototipizálás, csapatmunka, iteráció
- **Forma / idő:** csapat (3–4) · 120 perc
- **Budget:** 50 B fejenként
- **Feltétel és igazolás:** vázlat/rajz + a próba videója + rövid szerepleírás (ki mit csinált). A küldetés a próba kimenetelétől függetlenül teljesíthető, ha dokumentált a tanulságok levonása.

#### 🔬 4. Házi laboratórium
- **Kategória:** STEM · természettudomány
- **Feladat:** Végezz el egy biztonságos otthoni kísérletet (pl. sűrűségtorony, savak-bázisok indikátora vöröskáposztával), tegyél fel hipotézist, és magyarázd meg az eredményt.
- **Kompetenciák:** megfigyelés, hipotézisalkotás, tudományos kommunikáció
- **Forma / idő:** egyéni · 60 perc
- **Budget:** 25 B
- **Feltétel és igazolás:** fotó/videó + kitöltött kísérleti lap (kérdés, hipotézis, eredmény, magyarázat). A mentor előzetesen jóváhagyja a kísérlet biztonságát.

#### 🔬 5. MI-detektív
- **Kategória:** STEM · mesterséges intelligencia alkalmazása
- **Feladat:** Tegyél fel egy tényszerű kérdést egy MI-asszisztensnek, majd ellenőrizd a választ legalább 3 megbízható forrásból. Keresd meg, mi volt pontos, mi pontatlan, és mi hiányzott.
- **Kompetenciák:** kritikus gondolkodás, forráskezelés, digitális műveltség
- **Forma / idő:** egyéni · 45 perc
- **Budget:** 20 B
- **Feltétel és igazolás:** a kérdés, az MI válasza, a 3 forrás linkje és az ellenőrzés eredménye egy rövid beszámolóban.

#### 🤝 6. Mini-óra
- **Kategória:** Soft skill · tudásmegosztás, kommunikáció
- **Feladat:** Taníts meg 3–5 társadat valamire (játékszabály, programozási trükk, rajzolási technika) egy 10 perces mini-órán.
- **Kompetenciák:** magyarázás, prezentálás, empátia
- **Forma / idő:** egyéni · 90 perc (felkészülés + tartás)
- **Budget:** 30 B
- **Feltétel és igazolás:** vázlat + a résztvevők rövid visszajelzése (3 kérdés) + 1 fotó vagy jelenléti lista.

#### 🤝 7. Hét nap, hét mondat
- **Kategória:** Soft skill · önismeret
- **Feladat:** Hét napon át naponta írj 3 mondatot: mi ment jól, mi nehéz, mit tanultál magadról. A hét végén foglald össze az erősségeidet.
- **Kompetenciák:** önismeret, reflektivitás, kitartás
- **Forma / idő:** egyéni · 7 × 5 perc
- **Budget:** 15 B
- **Feltétel és igazolás:** a napló beküldése (a mentor csak a teljesítés tényét és az összegzést látja, a napi bejegyzések privátak maradhatnak) + 3 mondatos összegzés.

#### 🤝 8. Osztályprogram-szervezők
- **Kategória:** Soft skill · szervezőkészség, csapatmunka
- **Feladat:** Szervezzetek egy 30 perces közösségi programot az osztálynak (kvíz, tematikus játék, közös projekt). Tervezzetek költségvetést, feladatkiosztást és időbeosztást.
- **Kompetenciák:** tervezés, felelősségvállalás, kommunikáció, konfliktuskezelés
- **Forma / idő:** csapat (3–5) · 180 perc elosztva
- **Budget:** 60 B fejenként
- **Feltétel és igazolás:** programterv + feladatkiosztási táblázat + a lebonyolítás fotója + a résztvevők rövid értékelése.

#### 🤝 9. 60 másodperces sztori
- **Kategória:** Soft skill · kreativitás
- **Feladat:** Készítsetek 60 másodperces videót vagy plakátsorozatot egy iskolai ügyről (pl. szelektív gyűjtés, tanulótárs-segítés).
- **Kompetenciák:** kreativitás, történetmesélés, együttműködés
- **Forma / idő:** páros · 90 perc
- **Budget:** 30 B fejenként
- **Feltétel és igazolás:** kész alkotás (link/fájl) + 3 mondat arról, ki mit csinált.

#### 🚀 10. Robot a mindennapokra
- **Kategória:** Hybrid
- **Feladat:** Tervezzetek egy robotot, amely megoldana egy hétköznapi problémát az iskolában vagy otthon. Készítsetek vázlatot, működési leírást, alkatrészlistát, és igény szerint 3D-modellt vagy szimulációt (pl. blokkprogramozással).
- **Kompetenciák:** mérnöki tervezés, programozási logika, csapatmunka, prezentáció
- **Forma / idő:** csapat (4–5) · 5 óra
- **Budget:** 100 B fejenként
- **Feltétel és igazolás:** tervdokumentum (a probléma, a megoldás, a működés lépései) + prototípus-bemutató (kép/videó/szimuláció) + szerepek leírása.

#### 🚀 11. Startup-pitch 3 percben
- **Kategória:** Hybrid
- **Feladat:** Találjatok ki egy innovatív termék- vagy szolgáltatásötletet, vizsgáljátok meg a célcsoportot, és mutassátok be 3 percben.
- **Kompetenciák:** innováció, felhasználóközpontúság, kommunikáció, kritikus gondolkodás
- **Forma / idő:** csapat (3–4) · 4 óra
- **Budget:** 80 B fejenként
- **Feltétel és igazolás:** pitch-diasor vagy videó + minimum 5 fős célcsoport-kérdezés eredménye + a bemutatás (élőben vagy rögzítve).

#### 🚀 12. Iskolai problémavadászat
- **Kategória:** Hybrid
- **Feladat:** Azonosítsatok egy valós problémát az iskolában (pl. hosszú sorok az ebédlőben, kevés szemetes), vizsgáljátok meg okait adatokkal, és javasoljatok megvalósítható megoldást.
- **Kompetenciák:** problémafelismerés, adatgyűjtés, rendszerszemlélet, érvelés
- **Forma / idő:** csapat (3–5) · 4 óra
- **Budget:** 80 B fejenként
- **Feltétel és igazolás:** rövid jelentés (probléma, adat, megoldási javaslat) + minimum 10 fős megfigyelés/kérdezés + a javaslat bemutatása a mentornak.

---

## 5. MISSION 03 – THINK SYSTEM: rendszerterv

### 5.1 Szerepkörök és jogosultságok

| Funkció | Diák | Mentoradmin | Főadmin |
|---|:---:|:---:|:---:|
| Regisztráció, bejelentkezés, saját profil | ✅ | ✅ | ✅ |
| Küldetések böngészése és szűrése | ✅ | ✅ | ✅ |
| Küldetés vállalása (egyéni/csapat) | ✅ | ❌ | ❌ |
| Teljesítés beküldése | ✅ | ❌ | ❌ |
| Saját Budget és kompetenciaprofil megtekintése | ✅ | ❌ | ❌ |
| Hozzárendelt küldetések és beküldések megtekintése | ❌ | ✅ (csak a sajátjai) | ✅ (mind) |
| Beküldés jóváhagyása / visszaküldése indoklással | ❌ | ✅ (csak a sajátjai) | ✅ |
| Budget-jóváírás kezdeményezése | ❌ | ✅ (jóváhagyással) | ✅ |
| Küldetés létrehozása és módosítása | ❌ | ❌ | ✅ |
| Budgetérték, kategória, kompetencia kezelése | ❌ | ❌ | ✅ |
| Mentoradminok kezelése, küldetések hozzárendelése | ❌ | ❌ | ✅ |
| Rendszeráttekintés, naplók | ❌ | ❌ | ✅ |

**Alapelvek:** a legkisebb jogosultság elve; a mentor **nem hagyhatja jóvá a saját beküldését**; a jogosultságot mindig a szerver ellenőrzi, nem csak a felület.

### 5.2 Rendszervázlat

```mermaid
flowchart LR
  subgraph Kliens["Webes felületek (mobilbarát)"]
    S["Diákfelület"]
    M["Mentoradmin-felület"]
    A["Főadminfelület"]
  end
  subgraph Szerver["Alkalmazásszerver (API)"]
    AU["Azonosítás és jogosultság"]
    MM["Küldetésmodul"]
    SM["Beküldés- és ellenőrzésmodul"]
    BM["Budget-modul (főkönyv)"]
    NM["Értesítések"]
  end
  subgraph Adat["Adatréteg"]
    DB[("Adatbázis")]
    FS[("Fájltár a beküldésekhez")]
  end
  S --> AU
  M --> AU
  A --> AU
  AU --> MM
  AU --> SM
  AU --> BM
  SM --> NM
  MM --> DB
  SM --> DB
  SM --> FS
  BM --> DB
```

### 5.3 Egy küldetés életútja (folyamatábra)

```mermaid
flowchart TD
  A["Főadmin létrehozza a küldetést: kategória, kompetenciák, Budget, feltételek"] --> B["Főadmin mentoradmint rendel hozzá"]
  B --> C["Küldetés megjelenik a katalógusban"]
  C --> D["Diák vagy csapat vállalja"]
  D --> E["Állapot: Vállalva"]
  E --> F["Diák beküldi az igazolást"]
  F --> G["Állapot: Beküldve"]
  G --> H{"Mentor ellenőrzi"}
  H -- "hiányos vagy hibás" --> I["Visszaküldés indoklással"]
  I --> J["Állapot: Javítandó"]
  J --> F
  H -- "megfelel" --> K["Jóváhagyás"]
  K --> L{"Már van jóváírás erre a vállalásra?"}
  L -- "igen" --> M["Elutasítva: nincs kettős jóváírás"]
  L -- "nem" --> N["Budget jóváírása egy tranzakcióban"]
  N --> O["Állapot: Jutalmazva"]
  O --> P["Diák értesítést kap, frissül az egyenleg és a kompetenciaprofil"]
```

### 5.4 Állapotgép

```mermaid
stateDiagram-v2
  state "Vállalva" as Enrolled
  state "Beküldve" as Submitted
  state "Javítandó" as Returned
  state "Jóváhagyva" as Approved
  state "Jutalmazva" as Rewarded
  state "Lemondva" as Cancelled
  [*] --> Enrolled
  Enrolled --> Submitted : beküldés
  Submitted --> Returned : mentor visszaküldi
  Returned --> Submitted : újrabeküldés
  Submitted --> Approved : mentor jóváhagyja
  Approved --> Rewarded : Budget jóváírva
  Enrolled --> Cancelled : diák lemond
  Rewarded --> [*]
  Cancelled --> [*]
```

A **Jutalmazva** és a **Lemondva** záróállapot: onnan nincs visszalépés.

### 5.5 Adatmodell

```mermaid
erDiagram
  USER ||--o{ TEAM_MEMBER : "tagja"
  TEAM ||--o{ TEAM_MEMBER : "tagjai"
  CATEGORY ||--o{ MISSION : "csoportosít"
  MISSION ||--o{ MISSION_COMPETENCY : "fejleszt"
  COMPETENCY ||--o{ MISSION_COMPETENCY : "része"
  MISSION ||--o{ MISSION_MENTOR : "hozzárendelés"
  USER ||--o{ MISSION_MENTOR : "mentorál"
  MISSION ||--o{ ENROLLMENT : "vállalások"
  USER |o--o{ ENROLLMENT : "egyéni vállalás"
  TEAM |o--o{ ENROLLMENT : "csapatvállalás"
  ENROLLMENT ||--o{ SUBMISSION : "beküldések"
  SUBMISSION ||--o| REVIEW : "ellenőrzés"
  ENROLLMENT ||--o{ BUDGET_TRANSACTION : "jutalom"
  USER ||--o{ BUDGET_TRANSACTION : "egyenleg"

  USER {
    int id PK
    string name
    string email
    string password_hash
    string role "student | mentor | admin"
  }
  MISSION {
    int id PK
    int category_id FK
    string title
    text description
    string mode "individual | pair | team"
    int est_minutes
    int budget_value
    json completion_rules
    string status "draft | published | archived"
  }
  ENROLLMENT {
    int id PK
    int mission_id FK
    int user_id FK
    int team_id FK
    string state
  }
  SUBMISSION {
    int id PK
    int enrollment_id FK
    text content
    string file_ref
    datetime submitted_at
  }
  REVIEW {
    int id PK
    int submission_id FK
    int mentor_id FK
    string decision "approved | returned"
    text feedback
  }
  BUDGET_TRANSACTION {
    int id PK
    int user_id FK
    int enrollment_id FK
    int amount
    string type "reward | adjustment"
    string idempotency_key "UNIQUE"
  }
```

**Miért bővíthető újraprogramozás nélkül?**
Küldetések, kategóriák, kompetenciák és mentori hozzárendelések **adatbázissor**ok, nem kódba égetett elemek. Az admin felület közvetlenül ezeket szerkeszti. Az egyedi teljesítési szabályok a `completion_rules` mezőben tárolódnak (pl. „link kötelező", „max. 500 karakter reflexió").

### 5.6 Hogyan előzzük meg a kettős jutalmazást?

1. **Állapotgép:** csak a `Jóváhagyva → Jutalmazva` átmenet ír jóvá Budgetet, a `Jutalmazva` állapotból nincs visszaút.
2. **Idempotencia-kulcs:** minden jóváírás kulcsa `mission_id : enrollment_id : user_id`. Az adatbázis **UNIQUE** megkötése miatt ugyanaz a kulcs másodszor nem szúrható be.
3. **Tranzakció:** az állapotváltás és a jóváírás egyetlen adatbázis-tranzakcióban történik, így vagy mindkettő megtörténik, vagy egyik sem.
4. **Egyenleg = főkönyv összege:** az egyenleg nem külön szerkeszthető szám, hanem a tranzakciók összege, így nem csúszhat el.
5. **Párhuzamos kattintás ellen:** a jóváhagyó gomb a kattintás után letiltódik, a szerver pedig újraellenőrzi az állapotot.
6. **Egy vállalás = egy jutalom:** ugyanazt a küldetést ugyanaz a diák/csapat csak akkor vállalhatja újra, ha a küldetés „ismételhető" jelölésű (alapból nem az).
7. **Naplózás:** minden jóváhagyás és jóváírás időbélyeggel és felhasználóval naplózódik (audit log).

### 5.7 Adatvédelem és biztonság

- **Adatminimalizálás:** csak a működéshez szükséges adatot tároljuk (név vagy becenév, e-mail, évfolyam). Nincs lakcím, telefonszám, kép kötelezően.
- **Kiskorúak védelme:** a ranglistán alapértelmezetten becenév látszik, valódi név nem. Minden diák dönthet a ranglistán való megjelenéséről.
- **Hitelesítés:** jelszavak csak hash-elve (pl. bcrypt/argon2) tárolódnak, a kommunikáció HTTPS-en megy.
- **Jogosultság-ellenőrzés a szerveren,** nem csak a felületen.
- **Feltöltések:** méret- és típuskorlát, a fájlokat csak a beküldő, a hozzárendelt mentor és a főadmin látja.
- **Privát bejegyzések:** az önismereti küldetések napi bejegyzéseit a mentor nem látja, csak az összegzést.
- **Adattörlés:** a diák kérheti a fiókja és adatai törlését.
- **MI-használat:** az MI alkotótárs, a döntésekért és a leadott tartalomért a csapat felel (lásd a [MI-használati naplót](#103-mi-használati-napló)).

---

## 6. MISSION 04 – DESIGN: arculat és képernyőtervek

> A Tech4Study hivatalos arculati elemeit (logó, színek, betűk) építsétek be, ha rendelkezésre állnak. Az alábbi **javaslat** a fiatalos, innovatív hangulatot adja.

### 6.1 Vizuális arculat (javaslat)

| Elem | Javaslat |
|---|---|
| Alapszín | Éjkék `#0B1437` |
| Elsődleges | Elektromos kék `#2F6BFF` |
| Kiemelő | Türkiz `#19E3C2` · lila `#7C4DFF` |
| **Budget-szín** | Napsárga `#FFC83D` (a pontok mindig ezzel jelennek meg) |
| Háttér | Világos `#F4F7FF` |
| Betűk | Címsor: Poppins · szöveg: Inter |
| Kategóriajelölés | STEM 🔬 kék · Soft skill 🤝 türkiz · Hybrid 🚀 lila |
| Hangvétel | Közvetlen, bátorító, tegező |

**Komponensek:** küldetéskártya (kategóriaszín, idő, B-érték), állapotjelvény (Vállalva / Beküldve / Javítandó / Jutalmazva), Budget-számláló, kompetenciaradar, folyamatjelző.

### 6.2 Akadálymentesség és mobilhasználat

- Szöveg–háttér kontraszt legalább **4,5 : 1** (ellenőrizzétek kontrasztvizsgáló eszközzel, különösen a kék gombokon).
- Az információt **nem csak színnel** adjuk át: a kategória és az állapot ikonnal és szöveggel is megjelenik.
- Minimum 16 px törzsszöveg, 44 × 44 px érintési célpont.
- Billentyűzettel is bejárható, látható fókuszkerettel; képekhez alternatív szöveg.
- **Mobile first:** egy oszlop, alsó navigációs sáv (Főoldal · Küldetések · Budget · Profil).
- Egyszerű navigáció: legfeljebb 3 kattintás bármelyik funkcióig.
- Animációk csökkenthetők (`prefers-reduced-motion`).

### 6.3 A 8 képernyőterv (drótvázak)

**1. Nyitóoldal**
```
┌──────────────────────────────┐
│ LOGÓ            [Belépés]    │
│                              │
│  🚀 MISSIONpossible          │
│  Fedezz fel! Alkoss!         │
│  Működj együtt! Lépj szintet!│
│  [ Regisztrálok ]            │
│                              │
│  🔬 STEM  🤝 Soft  🚀 Hybrid │
│  Hogyan működik? 1·2·3       │
│  Aktív küldetések: 124       │
└──────────────────────────────┘
```

**2. Diák-dashboard**
```
┌──────────────────────────────┐
│ Szia, Dani!        💰 240 B  │
│ Szint: Felfedező ▓▓▓▓░ 80%   │
│ ── Folyamatban ──            │
│ [Bughunter · Beküldve]       │
│ [Mini-óra · Vállalva]        │
│ ── Ajánlott ──              │
│ [MI-detektív 20B] [Logikai…] │
│ ── Legutóbbi jóváírás ──     │
│ +30 B · Házi laboratórium    │
│ [Főoldal][Küldetések][B][👤] │
└──────────────────────────────┘
```

**3. Küldetéskatalógus**
```
┌──────────────────────────────┐
│ 🔍 Keresés                   │
│ Szűrők: [Mind][STEM][Soft]   │
│         [Hybrid] Forma ▼     │
│         Idő ▼  Budget ▼      │
│ ┌──────────────────────────┐ │
│ │ 🔬 MI-detektív           │ │
│ │ Egyéni · 45 perc · 20 B  │ │
│ │ [Részletek]              │ │
│ └──────────────────────────┘ │
│ ┌──────────────────────────┐ │
│ │ 🚀 Robot a mindennapokra │ │
│ │ Csapat · 5 óra · 100 B   │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

**4. Küldetés adatlapja**
```
┌──────────────────────────────┐
│ ← Vissza                     │
│ 🔬 Bughunter       30 B      │
│ STEM · Egyéni · 90 perc      │
│ Leírás …                     │
│ Fejlesztett kompetenciák:    │
│ [Algoritmikus][Kritikus gond]│
│ Teljesítés feltétele: …      │
│ Igazolás módja: link + napló │
│ Mentor: K. Anna              │
│ [ Küldetést vállalom ]       │
└──────────────────────────────┘
```

**5. Saját Budget**
```
┌──────────────────────────────┐
│ Egyenleg:  💰 240 B          │
│ Ez a hónap: +55 B            │
│ ── Tranzakciók ──            │
│ +30 B Házi laboratórium      │
│ +25 B Logikai labirintus     │
│ Függőben: 30 B (Bughunter)   │
└──────────────────────────────┘
```

**6. Saját kompetenciaprofil**
```
┌──────────────────────────────┐
│ Kompetenciaprofilom          │
│        Kreativitás           │
│   Önismeret ◆ Csapatmunka    │
│  Logika  ·  ·  Kommunikáció  │
│ Erősségeim: logika, kreativ. │
│ Fejlődési terület: csapatmunka│
│ Javasolt: [Osztályprogram…]  │
└──────────────────────────────┘
```

**7. Mentori ellenőrzőfelület**
```
┌──────────────────────────────┐
│ Beküldések (3 új)            │
│ ┌──────────────────────────┐ │
│ │ Bughunter · Dani · ma    │ │
│ │ Csatolmány: kod.py       │ │
│ │ Feltételek: ☑ lefut      │ │
│ │             ☑ hibanapló  │ │
│ │ Visszajelzés: [_______]  │ │
│ │ [Jóváhagy] [Visszaküld]  │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘
```

**8. Adminisztrációs felület**
```
┌──────────────────────────────┐
│ Főadmin                      │
│ [Küldetések][Kategóriák]     │
│ [Mentorok][Hozzárendelés]    │
│ [Budgetértékek][Áttekintés]  │
│ ── Rendszer ──               │
│ Aktív küldetések: 42         │
│ Ellenőrzésre vár: 7          │
│ Kiosztott B (hó): 3 450      │
│ [ + Új küldetés ]            │
└──────────────────────────────┘
```

---

## 7. MISSION 05 – PROTOTYPE: kattintható prototípus

**Javasolt eszköz:** Figma (vagy Canva / Penpot) – a képernyők „hotspot" kapcsolataival.

**Prototípus linkje:** _[ide kerül a link]_

### 7.1 Bemutatott útvonal: egy küldetés teljes életútja

| Lépés | Ki? | Képernyő | Kattintás / művelet |
|---|---|---|---|
| 1 | Főadmin | Admin | „+ Új küldetés" → űrlap kitöltése → „Közzététel" |
| 2 | Főadmin | Admin | Mentor hozzárendelése |
| 3 | Diák | Katalógus | Szűrés STEM-re → kártya megnyitása |
| 4 | Diák | Adatlap | „Küldetést vállalom" → állapot: Vállalva |
| 5 | Diák | Dashboard | „Beküldés" → link és reflexió → „Elküld" |
| 6 | Mentor | Ellenőrző | Beküldés megnyitása → először „Visszaküld" indoklással |
| 7 | Diák | Dashboard | Értesítés → javítás → újrabeküldés |
| 8 | Mentor | Ellenőrző | „Jóváhagy" |
| 9 | Diák | Saját Budget | Új tranzakció: +30 B, frissül a kompetenciaprofil |

### 7.2 Prototípus-ellenőrzőlista

- [ ] mind a 8 képernyő elkészült
- [ ] a 9 lépés végigkattintható
- [ ] mobilnézet is van
- [ ] a visszaküldés ága is működik
- [ ] a hibaállapotok (üres mező, hiányzó fájl) szerepelnek

---

## 8. MISSION 06 – TEST & IMPROVE: tesztelés

### 8.1 Tesztelési terv

- **Résztvevők:** legalább 5 diák a célcsoportból, a csapaton kívülről.
- **Módszer:** „gondolkodj hangosan": a tesztelő feladatot kap, mi csendben megfigyelünk és jegyzetelünk, nem segítünk.
- **Idő:** egy tesztelő kb. 10–15 perc.

**Tesztfeladatok:**
1. Regisztrálj, és keress egy STEM küldetést!
2. Vállald el, majd add be a teljesítést!
3. Nézd meg, mennyi Budgeted van!
4. Keresd meg, miben vagy erős a profilod alapján!
5. Mentorként: küldj vissza egy beküldést indoklással!

**Kérdések a végén:**
- Érted, hogyan működik? (1–5)
- Könnyen megtaláltad a funkciókat? (1–5)
- Vállalnál szívesen küldetéseket? (igen / talán / nem, miért?)
- Mi volt zavaró vagy hiányzott?

### 8.2 Eredménytáblázat

| Tesztelő | Feladat | Sikerült? | Idő | Észrevétel |
|---|---|---|---|---|
| T1 | 1 | _[igen/nem]_ | _[perc]_ | _[…]_ |
| T2 | 2 | _[…]_ | _[…]_ | _[…]_ |
| T3 | 3 | _[…]_ | _[…]_ | _[…]_ |

### 8.3 Iterációs napló (visszajelzés → döntés → változtatás)

| # | Visszajelzés | Hányan jelezték | Döntés | Mi változott? |
|---|---|---|---|---|
| 1 | _[pl. „Nem találom, hol vállalhatom a küldetést"]_ | _[N]_ | _[Javítjuk / Elvetjük, mert …]_ | _[pl. a gomb a kártyára is kerül]_ |
| 2 | _[…]_ | _[…]_ | _[…]_ | _[…]_ |

Mutassatok **előtte–utána** képet a legfontosabb változtatásról.

---

## 9. MISSION 07 – PITCH

**Hossz:** 2–3 perc · **Szerepek:** a csapat minden tagja szólaljon meg.

| Idő | Rész | Mondanivaló | Ki? |
|---|---|---|---|
| 0:00–0:20 | Kapocs | „Mi lenne, ha a tanulás küldetésekből állna?" Egy mondatos probléma. | _[név]_ |
| 0:20–0:50 | Koncepció | Mi a MISSIONpossible, ki használja, mit kap a diák (Budget, profil). | _[név]_ |
| 0:50–1:25 | Küldetések | 2–3 legizgalmasabb küldetés bemutatása (pl. Robot a mindennapokra, MI-detektív). | _[név]_ |
| 1:25–2:00 | Működés | Szerepkörök + a küldetés életútja, a kettős jutalmazás elleni védelem. | _[név]_ |
| 2:00–2:30 | Terv és prototípus | Képernyők, kattintható demó, a tesztelés tanulságai. | _[név]_ |
| 2:30–3:00 | Zárás | Egyedi érték + „Miért érdemes megvalósítani?" | _[név]_ |

**Egyedi érték egy mondatban:**
> A MISSIONpossible nem pontgyűjtő játék, hanem fejlődést mutató rendszer: **a Budget mellett a kompetenciaprofil is látszik, a mentori visszajelzés tanít, a jóváírás pedig csalásbiztos.**

**Pitch-tippek:** ne olvassátok fel a diát; mutassatok élő demót; tartsátok az időt (próbáljátok el stopperrel); gyakoroljatok egy kérdés-válasz kört.

---

## 10. Csapatmunka dokumentációja

### 10.1 Szerepek és felelősségek

| Csapattag | Fő felelősség | Saját leadandó | Elkészült? |
|---|---|---|---|
| _[név]_ | Kutatás és UX | igényfelmérés, perszónák, tesztelés | ☐ |
| _[név]_ | Küldetésszerkesztő | 12 küldetés | ☐ |
| _[név]_ | Rendszertervező | szerepkörök, rendszervázlat, folyamatábra, adatmodell | ☐ |
| _[név]_ | Vizuális tervező | arculat, képernyőtervek | ☐ |
| _[név]_ | Prototípus és pitch | kattintható prototípus, pitch | ☐ |

Kisebb csapatnál egy tag több szerepet is vihet. Minden szerephez **egy** felelős tartozik, a döntéseket közösen hozzátok.

### 10.2 Döntési napló

| Dátum | Döntés | Indoklás | Alternatívák | Ki vett részt? |
|---|---|---|---|---|
| _[dátum]_ | _[pl. mobile first felépítés]_ | _[pl. a felmérésben a legtöbben telefonon használnák]_ | _[pl. csak asztali nézet]_ | _[…]_ |

### 10.3 MI-használati napló

Az MI alkotótárs, **de a döntésekért és a leadott tartalomért mi felelünk.**

| Mire használtuk? | Mit kaptunk? | Mit ellenőriztünk? | Mit változtattunk rajta? |
|---|---|---|---|
| _[pl. küldetésötletek gyűjtése]_ | _[10 ötlet]_ | _[megvalósíthatóság, idő]_ | _[3 elvetve, 2 átírva]_ |

### 10.4 Időterv

Az időkeret még nyitott, ezért a lépéseket **sprintekre** érdemes bontani:

| Sprint | Fókusz | MISSION |
|---|---|---|
| 1 | Megismerés és meghatározás | 01 |
| 2 | Küldetések és rendszer | 02, 03 |
| 3 | Terv és prototípus | 04, 05 |
| 4 | Tesztelés, javítás, pitch | 06, 07 |

### 10.5 Csapatmunka-ellenőrzés (retrospektív sprintenként)

- Mi ment jól? · Mi nem? · Mit változtatunk a következő sprintben?

---

## 11. Egyéni önreflexió (sablon)

Mindenki saját szavaival, 8–12 mondatban válaszoljon:

1. Mi volt a **saját feladatom** és felelősségem a csapatban?
2. Min dolgoztam a legszívesebben, és miért?
3. Mi volt a **legnehezebb**, és hogyan oldottam meg?
4. Hogyan használtam az MI-t, és mit ellenőriztem rajta?
5. Milyen visszajelzést kaptam, és mit tanultam belőle?
6. Mely készségeim fejlődtek (pl. csapatmunka, kommunikáció, rendszerszemlélet)?
7. Mi a következő fejlődési területem?
8. Mit csinálnék másként, ha újrakezdenénk?

**Kompetenciatáblázat (önértékelés 1–5):**

| Kompetencia | Projekt előtt | Projekt után | Példa, ami alátámasztja |
|---|:---:|:---:|---|
| Problémafelismerés | | | |
| Rendszerszemlélet | | | |
| Algoritmikus gondolkodás | | | |
| Kreativitás | | | |
| Kritikus gondolkodás | | | |
| Csapatmunka és együttműködés | | | |
| Kommunikáció | | | |
| Felhasználóközpontú gondolkodás | | | |
| Önismeret | | | |

---

## 12. Leadandók ellenőrzőlistája

- [ ] Felhasználói igényfelmérés (kérdőív + eredmények)
- [ ] Alkalmazáskoncepció
- [ ] Minimum 10 kidolgozott küldetés (ebben a tervben 12)
- [ ] Felhasználói szerepkörök és jogosultságok terve
- [ ] Rendszervázlat
- [ ] Működési folyamatábra
- [ ] Vizuális arculat
- [ ] Képernyőtervek (8 db)
- [ ] Kattintható prototípus (link)
- [ ] Felhasználói visszajelzések és iterációs napló
- [ ] Csapatmunka dokumentációja
- [ ] Pitch (2–3 perc)
- [ ] Egyéni önreflexió (mindenkitől)
---

*MISSIONpossible · Tech4Study · A következő szintet TI tervezitek meg! 🚀*
