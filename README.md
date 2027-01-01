# Legislația României, versionată

Legislația României în Markdown, un fișier per articol. Fiecare modificare a unei legi este un
commit datat cu ziua intrării în vigoare, deci `git log` și `git diff` arată istoricul legii.

Textele de aici sunt documente de lucru. Autentic este doar textul din Monitorul Oficial.

- `acte/<act>/art-<n>.md`: articolele, în forma în vigoare; anexele, unde există, sunt în `anexa….md`, iar punctele
  normelor metodologice în `titlul-<t>-pct-<n>.md`
- `acte/<act>/act.json`: data intrării în vigoare, actul modificator (o listă, când sunt mai multe
  în aceeași zi), sursa și cuprinsul

`git log -- acte/cod-muncii` arată istoricul unei legi, iar `git log -p -- acte/cod-muncii/art-56.md`
pe cel al unui articol.

## Constituția

| Formă | În vigoare din | Publicare |
|---|---|---|
| inițială, 152 de articole | 8 decembrie 1991 (referendum) | M.Of. 233/21.11.1991 |
| revizuită prin Legea 429/2003, 156 de articole | 29 octombrie 2003 | M.Of. 758/29.10.2003, republicată în M.Of. 767/31.10.2003 |

Textele vin de pe [Portalul Legislativ](https://legislatie.just.ro). Greșelile de transcriere ale
portalului au fost corectate după Monitorul Oficial 767/2003 și după cdep.ro (pentru 1991).
Forma din 1991 păstrează ortografia de atunci (`sînt`, `pînă`).

Articolele au fost renumerotate la republicarea din 2003: `art-41.md` din 1991 nu este același
articol cu `art-41.md` din 2003.

## Codul muncii

71 de forme, de la cea inițială (Legea nr. 53/2003, în vigoare din 1 martie 2003) până la cea din
27 aprilie 2026. Articolele au fost renumerotate la republicarea din 18 mai 2011.

- Formele consolidate vin din [surse-oficiale-ro-data](https://github.com/foreverworks/surse-oficiale-ro-data)
  (Forever Works, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), care le preia de pe
  Portalul Legislativ. Au fost modificate: notele editoriale au fost scoase, iar diacriticele lipsă
  din formele de dinainte de 2011 au fost completate automat, deci acolo pot rămâne greșeli de scriere.
- Forma inițială, cea republicată și fiecare paragraf modificat au fost comparate cu textele din
  API-ul oficial al Portalului Legislativ.
- Corectate față de portal: art. 52 alin. (1) lit. c^1) apare din 1 februarie 2014 (portalul o pusese
  întâi la art. 51), iar art. 264 alin. (4) este abrogat din 7 august 2017 (portalul: iulie 2018).
- Deciziile Curții Constituționale care au suspendat sau au lipsit de efecte o prevedere apar ca
  forme separate, cu o notă (`> ...`) la articolul respectiv.

## Codul civil

15 forme, de la intrarea în vigoare (Legea nr. 287/2009, republicată, 1 octombrie 2011) până la cea din
3 mai 2026.

- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0). Au fost scoase
  notele editoriale, iar împărțirea în paragrafe (§) vine din textul oficial republicat.
- Forma republicată și fiecare paragraf modificat au fost comparate cu textele din API-ul oficial.
- Art. 164 alin. (1), declarat neconstituțional, și-a păstrat textul, cu o notă, până la înlocuirea lui
  din 18 august 2022 (portalul scrie doar „Încetare aplicabilitate”).
- Legea de punere în aplicare (nr. 71/2011) și deciziile Înaltei Curți de Casație și Justiție nu sunt
  incluse, nici mențiunea despre transpunerea directivelor adăugată la final de Legea nr. 122/2024.

## Codul penal

66 de forme, de la intrarea în vigoare (Legea nr. 286/2009, 1 februarie 2014) până la cea din
26 decembrie 2026.

- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale.
- Textul publicat în 2009, fiecare paragraf modificat și deciziile Curții Constituționale au fost comparate
  cu textele din API-ul oficial.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege (portalul
  le-a șters din art. 301 și 336). Notele despre deciziile nr. 518/2017 (art. 298), 603/2015 (art. 308) și
  651/2018 (art. 4) lipsesc din sursă și au fost adăugate după textul oficial al deciziilor.
- Deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Codul fiscal

161 de forme, de la intrarea în vigoare (Legea nr. 227/2015, 1 ianuarie 2016) până la cea din 1 ianuarie 2027.

- Formele din 2016-2020 (63) au fost construite din textele din API-ul oficial: codul publicat în 2015, apoi
  modificările din fiecare act, în ordinea intrării lor în vigoare. Rezultatul a fost comparat cu formele consolidate
  din 2016 și din 1 ianuarie 2021, iar datele modificărilor cu notele editoriale ale portalului.
- Anexele titlului II din 2016-2020 sunt cele din forma de la 1 ianuarie 2021: niciun act nu le-a modificat, iar din
  textul oficial din 2015 lipsesc denumirile în bulgară și greacă.
- Rectificarea Legii nr. 239/2020 (18 noiembrie 2020) este aplicată de la început: art. 76 alin. (4) lit. x).
- Formele de după 1 ianuarie 2021 vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale.
  Titlurile articolelor și structura vin din textul oficial din 2015 și din actele modificatoare.
- Paragrafele și tabelele modificate au fost comparate cu actele modificatoare din API-ul oficial.
- Corectate față de sursă: art. 316 alin. (6^1) și (6^2) apar din 1 aprilie 2021 (sursa: iulie 2021), iar din
  art. 25, 334 și 359 și din anexa nr. 2 la titlul VIII au fost scoase texte repetate sau care țin de normele
  metodologice. Au mai fost corectate art. 150 (titlul), 168 alin. (9^3), 474 alin. (1), 495^2 și anexa nr. 1 la titlul VIII.
- Deciziile Curții Constituționale nr. 650/2022 și 724/2024 apar ca forme separate, cu o notă la articolele atinse.
- Deciziile Înaltei Curți de Casație și Justiție nu sunt incluse. Normele metodologice sunt separat, mai jos.

## Normele metodologice ale Codului fiscal

32 de forme, de la publicare (Hotărârea Guvernului nr. 1/2016, 13 ianuarie 2016) până la cea din 31 martie 2026. Normele au
puncte în loc de articole, numerotate de la 1 în fiecare titlu, deci un fișier pentru fiecare punct.

- Forma inițială vine din API-ul oficial al Portalului Legislativ. Celelalte sunt formele consolidate ale portalului, preluate din
  [romanian-law-data](https://github.com/scriptogre/romanian-law-data) (Christian Tanul, CC BY 4.0), fără notele editoriale.
- Formele din 9 februarie 2016, 6 martie 2023, 30 aprilie și 30 mai 2024, 1 august 2025 și 2 februarie 2026 lipsesc din sursă.
  Au fost refăcute din forma următoare, în care punctele schimbate de fiecare hotărâre se pot separa.
- Punctele schimbate în fiecare formă au fost comparate cu cele numite în hotărârile de modificare din API-ul oficial.
- Punctele anulate de instanțe apar ca forme separate, cu o notă (VIII 79 și 82, VII 42) sau fără textul anulat (VIII 94).
- Corectate față de portal: IX 83 alin. (1) lit. d), rămas fără sfârșit, și VIII 164, abrogat din 16 octombrie 2020.
  Tabelele și exemplele de la II 17, 18 și 25 și VII 28 au fost reașezate; celelalte tabele sunt păstrate ca rânduri de text.
- Cele 57 de anexe în vigoare (modele de formulare) și cele abrogate vin din API-ul oficial: forma inițială și hotărârile care le-au
  schimbat. Au fost comparate cu formele consolidate ale portalului. Celulele unite sunt păstrate ca celule goale, iar căsuțele de bifat
  sunt scrise „[ ]”. Anexa nr. 18 la titlul VIII a fost reașezată manual.
- Modelele din anexele nr. 33 și 34 la titlul VIII sunt publicate din 30 aprilie 2024 doar ca imagini, deci textul lor lipsește. Din anexa
  nr. 40 la titlul VIII (machetele timbrelor) sunt păstrate dimensiunile, nu și desenele.

## Codul de procedură fiscală

75 de forme, de la intrarea în vigoare (Legea nr. 207/2015, 1 ianuarie 2016) până la cea din 1 ianuarie 2027.

- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale.
  Structura vine din textul publicat în 2015 și din actele modificatoare.
- Textul publicat în 2015 și fiecare paragraf modificat au fost comparate cu textele din API-ul oficial. Prima formă
  cuprinde și Ordonanța de urgență a Guvernului nr. 50/2015, în vigoare din aceeași zi.
- Corectate față de sursă: art. 336 alin. (1) lit. g) este modificat din 7 ianuarie 2023 (sursa: 3 februarie), art. 304
  alin. (4^1) apare din 10 decembrie 2025 (sursa îl pusese întâi la art. 303), iar art. 163 alin. (8) este abrogat din
  1 ianuarie 2018. Din câteva forme lipseau texte pe care niciun act nu le-a scos, puse la loc: art. 80 alin. (2) și (3),
  mențiunile despre directive de la art. 354 și un punct din anexa nr. 1.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege: art. 350 (Decizia
  nr. 72/2019), art. 213 alin. (8) (Decizia nr. 581/2019) și art. 25 alin. (3) (Decizia nr. 49/2025).
- Articolele a căror aplicare a fost amânată sau suspendată au o notă: art. 30 alin. (3^1) în 2018, art. 270, 272 și 274
  în 2020-2022 și art. 7 alin. (10) până la 31 decembrie 2026.
- Prorogările unor termene de raportare (art. 62 alin. (3) în 2016, art. 291^4 în 2020), derogările din alte acte și deciziile
  Înaltei Curți de Casație și Justiție nu sunt incluse.

## Codul de procedură civilă

38 de forme, de la intrarea în vigoare (Legea nr. 134/2010, republicată, 15 februarie 2013) până la cea din
14 decembrie 2025. Articolele au fost renumerotate la republicarea din 10 aprilie 2015.

- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale.
  Împărțirea în paragrafe (§) vine din textul oficial republicat.
- Cele două forme republicate (2012 și 2015) și fiecare paragraf modificat au fost comparate cu textele din
  API-ul oficial.
- Din sursă lipseau articole în șase forme: 18 în cele din 31 august și 19 octombrie 2014, 15 în cele din
  18 august și 11 decembrie 2022 și 304 în cele din 9 martie 2023 și 8 octombrie 2024. Au fost completate din
  formele vecine.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege. Decizia
  nr. 479/2024 nu apare: privește art. 493, abrogat din 21 decembrie 2018.
- Legea de punere în aplicare (nr. 76/2012), prorogările din Legea nr. 2/2013 și deciziile Înaltei Curți de
  Casație și Justiție nu sunt incluse.

## Codul de procedură penală

141 de forme, de la intrarea în vigoare (Legea nr. 135/2010, 1 februarie 2014) până la cea din 13 iunie 2026.

- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale.
  Structura vine din textul publicat în 2010 și din actele modificatoare.
- Textul publicat în 2010, fiecare paragraf modificat și deciziile Curții Constituționale au fost comparate cu
  textele din API-ul oficial.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege (portalul a șters
  o parte dintre ele). Decizia nr. 496/2015 (art. 335) lipsește din sursă și a fost adăugată după textul oficial.
- Nu apar deciziile care privesc un text deja modificat la publicarea lor: nr. 712/2014, 51/2016, 501/2016, 704/2016,
  18/2017 și 233/2021.
- Corectate față de portal: art. 518 este separat de art. 517 în toate formele, iar titlul art. 345 este cel din
  Legea nr. 75/2016.
- Legea de punere în aplicare (nr. 255/2013) și deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Codul rutier

91 de forme, de la cea din 1 decembrie 2006 până la cea din 20 decembrie 2026 (Ordonanța de urgență a Guvernului
nr. 195/2002 privind circulația pe drumurile publice, republicată).

- **Istoricul începe la 1 decembrie 2006**, când a intrat în vigoare forma republicată. Formele din 2003-2006 lipsesc.
- Nu vine din surse-oficiale-ro-data, care nu are acest act. Fiecare formă a fost construită din textele din API-ul
  oficial: forma republicată în 2006, apoi modificările din fiecare act, în ordinea intrării lor în vigoare.
- Rezultatul a fost comparat cu două forme consolidate publicate de primăriile din Lupeni (1 septembrie 2017) și
  Apahida (14 martie 2024), apoi cu formele consolidate de pe Portalul Legislativ, până la cea din 27 martie 2026, adunate în
  [romanian-law-data](https://github.com/scriptogre/romanian-law-data) (Christian Tanul, CC BY 4.0).
- Expresiile înlocuite de Ordonanța Guvernului nr. 21/2014 („tractor agricol sau forestier”, „substanțe psihoactive”)
  apar în toate locurile vizate de ea, la forma gramaticală potrivită.
- „Subcategoriile” de vehicule au devenit „categorii” la 19 ianuarie 2013 (Legea nr. 203/2012), în toate locurile, ca pe portal.
- **Denumirile ministerelor** sunt cele din forma consolidată de pe portal, care le-a înlocuit la 1 septembrie 2014. Schimbările
  vin din acte de reorganizare (OUG nr. 24/2007, 221/2008, 115/2009 și 96/2012), aplicate deci cu întârziere. Unele denumiri
  sunt și azi cele vechi.
- Modificarea art. 106^2 alin. (1) prin OUG nr. 7/2026 apare din 1 iulie 2026. Ordonanța spune „data de 1 a lunii
  calendaristice calculate la 5 luni de la data publicării” (25 februarie 2026), ceea ce se poate citi și ca 1 august.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege.
- Diacriticele lipsă din textul oficial din 2006 au fost completate.
- Anexa nr. 2 (indicatoare, marcaje și semnale), mențiunea despre transpunerea directivelor, regulamentul de aplicare
  (Hotărârea Guvernului nr. 1.391/2006) și deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Regulamentul Codului rutier

Regulamentul de aplicare a OUG nr. 195/2002, aprobat prin HG nr. 1.391/2006: 13 forme, de la 26 octombrie 2006 la 19 iulie 2024.

- Forma inițială vine din API-ul oficial al Portalului Legislativ. Celelalte sunt formele consolidate ale portalului, preluate din
  [romanian-law-data](https://github.com/scriptogre/romanian-law-data) (Christian Tanul, CC BY 4.0), fără notele editoriale.
- Schimbările dintre forme au fost comparate cu notele portalului, care arată actul modificator al fiecărui articol.
- Forma din 14 februarie 2015 pierduse litere de la art. 142 și 149, pe care niciun act nu le-a abrogat; au fost puse la loc.
- Art. 25 alin. (1), în forma dată de HG nr. 815/2023, se aplică de la intrarea în vigoare a ordinului ministrului afacerilor interne
  prevăzut de OG nr. 11/2023.
- Diacriticele lipsă din formele vechi au fost completate automat, deci pot rămâne greșeli de scriere.
- Anexele nr. 1A-1H (modele de procese-verbale și dovezi) vin din API-ul oficial: forma inițială și hotărârile care le-au schimbat.

## Legea societăților

37 de forme, de la cea republicată la 17 noiembrie 2004 până la cea din 18 decembrie 2025 (Legea nr. 31/1990).

- **Istoricul începe la 17 noiembrie 2004**, când legea a fost republicată cu articolele renumerotate. Formele din
  1990-2004 lipsesc: sursa are doar o parte dintre ele.
- Forma din 2004 este textul oficial republicat. Celelalte vin tot din surse-oficiale-ro-data (Forever Works,
  CC BY 4.0), fără notele editoriale. Structura vine din textul republicat și din actele modificatoare.
- Forma republicată și fiecare paragraf modificat au fost comparate cu textele din API-ul oficial.
- Corectate față de sursă: trimiterile din art. 66^1, 251^14 și 251^18 (2015-2018), care pierduseră indicele, iar
  art. 196^1 alin. (4) apare ca abrogat din 17 aprilie 2009 (sursa: „Eliminat”).
- Decizia Curții Constituționale nr. 382/2018 apare ca formă separată, cu o notă la art. 114.
- Deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Codul administrativ

68 de forme, de la intrarea în vigoare (Ordonanța de urgență a Guvernului nr. 57/2019, 5 iulie 2019) până la cea din
1 ianuarie 2027.

- **Nouă anexe au doar titlul**: nr. 1, 6, 6^1, 6^2, 8, 9, 10, 11 și 12. Conținutul lor lipsește și din sursă, și din
  API-ul oficial, deci nici modificările lor nu apar. Anexele nr. 2, 3, 4, 5, 5^1, 7 și 13 sunt complete.
- Formele consolidate vin tot din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale. Structura
  vine din textul publicat în 2019 și din actele modificatoare.
- Textul publicat în 2019 și fiecare paragraf modificat au fost comparate cu textele din API-ul oficial.
- Articolele suspendate prin alte acte au o notă: art. 210 (indemnizația pentru limită de vârstă a aleșilor locali),
  suspendat din 2020, și părți din art. 467, 467^1, 469 și 482, suspendate din 28 decembrie 2023.
- Corectate față de sursă: art. 398 este abrogat din 1 aprilie 2025 (sursa: februarie 2026), iar abrogările din art. 63,
  art. 390 și anexa nr. 5 prin Legea nr. 296/2023 apar din 1 noiembrie 2023 (sursa: 30 octombrie).
- Unele articole se aplică de la o dată ulterioară, prevăzută la art. 597.
- Deciziile Curții Constituționale nr. 240/2020 (art. 151) și 112/2021 (art. 517) apar ca forme separate, cu o notă.
  Decizia nr. 206/2025 nu apare: privește art. 494 alin. (9), abrogat din 11 iunie 2021.
- Derogările temporare din alte acte și deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Legea învățământului preuniversitar

19 forme, de la intrarea în vigoare (Legea nr. 198/2023, 3 septembrie 2023) până la cea din 19 decembrie 2026.

- Toate formele sunt construite din texte oficiale: legea publicată și actele care o modifică, luate din API-ul oficial al
  Portalului Legislativ. Fiecare paragraf nou a fost căutat în textul actului.
- Prima formă cuprinde și Ordonanța de urgență a Guvernului nr. 72/2023 (art. 85 și anexa), în vigoare din aceeași zi.
- Art. 10 alin. (2) spune că modificările făcute prin lege intră în vigoare din anul școlar următor. Aici apar de la data
  obișnuită, trei zile de la publicare, aceeași cu cea din API-ul oficial. Pentru cine aplică regula din art. 10, cele șapte legi
  din 2023-2026 care nu derogă de la ea ar avea efect mai târziu; textul de azi este același.
- Articolele a căror aplicare a fost amânată sau suspendată prin alte acte au o notă, cu actul și termenul. Începutul anului
  școlar este socotit la 1 septembrie.
- Legea nr. 56/2026 (art. 93, manualele gratuite) se aplică din anul școlar 2027-2028, deci nu apare încă.
- Derogările din alte acte nu sunt incluse. Cea mai importantă: între anii școlari 2025-2026 și 2028-2029, norma didactică de la
  art. 207 alin. (4) lit. c)-h) este înlocuită de cea din art. LVIII al Legii nr. 141/2025. Nici deciziile Înaltei Curți de
  Casație și Justiție nu sunt incluse.

## Legea învățământului superior

16 forme, de la intrarea în vigoare (Legea nr. 199/2023, 3 septembrie 2023) până la cea din 19 decembrie 2026.

- Toate formele sunt construite din texte oficiale: legea publicată și actele care o modifică, luate din API-ul oficial al
  Portalului Legislativ. Fiecare paragraf nou a fost căutat în textul actului.
- Prima formă cuprinde și Ordonanța de urgență a Guvernului nr. 72/2023 (art. 57, 98 și 128), în vigoare din aceeași zi.
- Art. 260 alin. (16) spune că modificările făcute prin lege intră în vigoare din anul universitar următor. Aici apar de la data
  obișnuită, trei zile de la publicare, aceeași cu cea din API-ul oficial. După regula din art. 260, modificările făcute în 2026
  prin Legile nr. 16, 17 și 133 s-ar aplica din octombrie 2026, iar cele din anii anteriori, din luna octombrie următoare; textul
  de azi este același.
- Legea nr. 17/2026 schimbă cerințele pentru locurile de practică (art. 52 și 54) abia din anul universitar 2029-2030, deci schimbarea nu
  apare încă.
- Aplicarea art. 147 (minimum 15% din cheltuielile bugetului general consolidat pentru educație) a fost amânată de trei ori, acum
  până la 1 ianuarie 2028. Articolul are o notă.
- Derogările din alte acte nu sunt incluse: tariful redus al studenților la transport, în locul celui din art. 128 alin. (3), în
  2025-2027; valoarea standard a fondului de burse, art. 149 alin. (21) și (22), până la începutul anului universitar 2028-2029; cuantumul
  burselor din 2026, art. 107 alin. (3). Nici deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Codul urbanismului

2 forme, de la intrarea în vigoare (Legea nr. 169/2026, 25 august 2026) până la cea din 14 octombrie 2026, când a fost
publicată rectificarea lui. Înlocuiește, între altele, legile nr. 350/2001 și nr. 50/1991.

- Ambele forme sunt construite din textele din API-ul oficial al Portalului Legislativ: codul publicat și rectificarea.
  Articolele au fost comparate și cu cele din [romania-law](https://github.com/lexifina/romania-law).
- Tabelele din anexele nr. 6, 7 și 8 și-au pierdut forma în API-ul oficial și au fost refăcute.

## Codul silvic

7 forme, de la intrarea în vigoare (Legea nr. 331/2024, 12 ianuarie 2025) până la cea din 10 decembrie 2026.

- Toate formele sunt construite din textele din API-ul oficial al Portalului Legislativ: legea publicată și cele 6 acte modificatoare.
- Tabelele din anexele nr. 2 și 3 și-au pierdut forma în API-ul oficial și au fost refăcute.

## Alte legi, cu istoric

57 de legi, cu 1.180 de forme. Formele cu data mai târzie decât ziua de azi nu sunt incluse.

### Din surse-oficiale-ro-data

| Act | Forme | Prima formă | Forma de azi |
|---|---|---|---|
| Legea insolvenței (Legea nr. 85/2014) | 14 | 28 iunie 2014 | 18 decembrie 2025 |
| Legea registrului comerțului (Legea nr. 265/2022) | 3 | 26 noiembrie 2022 | 11 decembrie 2026 |
| Activitatea PFA, a întreprinderilor individuale și familiale (OUG nr. 44/2008) | 7 | 25 aprilie 2008 | 26 noiembrie 2022 |
| Sistemul RO e-Factura (OUG nr. 120/2021) | 11 | 7 octombrie 2021 | 1 iunie 2026 |
| Sistemul RO e-Transport (OUG nr. 41/2022) | 11 | 11 aprilie 2022 | 1 ianuarie 2026 |
| Codul vamal (Legea nr. 86/2006) | 14 | 18 iunie 2006 | 18 decembrie 2025 |
| Legea asociațiilor de proprietari (Legea nr. 196/2018) | 2 | 28 septembrie 2018 | 19 decembrie 2025 |

- Textele vin din surse-oficiale-ro-data (Forever Works, CC BY 4.0), fără notele editoriale. Forma inițială este cea din API-ul oficial
  al Portalului Legislativ.
- Actele modificatoare ale fiecărei forme sunt cele indicate de romania-law (Lexifina, CC0) și de textele oficiale.
- Din Codul vamal au rămas în vigoare 61 de articole; restul au fost abrogate, regulile fiind acum cele din codul vamal al Uniunii Europene.
- Termenul de la art. 106 din Legea asociațiilor de proprietari a fost prorogat până la 1 ianuarie 2022.
- Derogările din alte acte (de exemplu cele de la e-Factura din Ordonanța Guvernului nr. 6/2026) și deciziile Înaltei Curți de Casație
  și Justiție nu sunt incluse.

### Din romania-law

Pe site și în `act.json` (`anexe_lipsa`) scrie câte anexe lipsesc.

| Act | Forme | Prima formă | Forma de azi | Anexe lipsă |
|---|---|---|---|---|
| Regimul contravențiilor (OG nr. 2/2001) | 27 | 24 august 2001 | 27 martie 2026 |  |
| Legea contenciosului administrativ (Legea nr. 554/2004) | 31 | 6 ianuarie 2005 | 10 iulie 2025 |  |
| Statutul judecătorilor și procurorilor (Legea nr. 303/2022) | 6 | 16 decembrie 2022 | 19 decembrie 2026 |  |
| Legea organizării judiciare (Legea nr. 304/2022) | 4 | 16 decembrie 2022 | 31 decembrie 2025 |  |
| Legea Consiliului Superior al Magistraturii (Legea nr. 305/2022) | 2 | 16 decembrie 2022 | 31 octombrie 2023 |  |
| Legea Curții Constituționale (Legea nr. 47/1992) | 12 | 22 mai 1992 | 8 decembrie 2023 |  |
| Legea tehnicii legislative (Legea nr. 24/2000) | 11 | 31 martie 2000 | 15 decembrie 2022 |  |
| Legea contabilității (Legea nr. 82/1991) | 24 | 26 august 2002 | 4 februarie 2025 |  |
| Legea achizițiilor publice (Legea nr. 98/2016) | 23 | 26 mai 2016 | 1 ianuarie 2026 |  |
| Legea securității și sănătății în muncă (Legea nr. 319/2006) | 6 | 1 octombrie 2006 | 25 iulie 2021 |  |
| Legea dialogului social (Legea nr. 367/2022) | 4 | 25 decembrie 2022 | 2 decembrie 2023 |  |
| Legea fondului funciar (Legea nr. 18/1991) | 42 | 20 februarie 1991 | 26 decembrie 2026 |  |
| Legea cadastrului (Legea nr. 7/1996) | 53 | 24 iunie 1996 | 13 iulie 2026 |  |
| Legea drepturilor copilului (Legea nr. 272/2004) | 32 | 1 ianuarie 2005 | 30 decembrie 2026 |  |
| Protecția consumatorilor (OG nr. 21/1992) | 10 | 28 martie 2007 | 11 noiembrie 2023 |  |
| Aplicarea GDPR (Legea nr. 190/2018) | 2 | 31 iulie 2018 | 1 decembrie 2019 |  |
| Legea dreptului de autor (Legea nr. 8/1996) | 22 | 24 iunie 1996 | 1 mai 2022 |  |
| Accesul la informații publice (Legea nr. 544/2001) | 6 | 22 decembrie 2001 | 17 iulie 2016 |  |
| Transparența decizională (Legea nr. 52/2003) | 4 | 4 aprilie 2003 | 2 martie 2022 |  |
| Legea evaziunii fiscale (Legea nr. 241/2005) | 10 | 26 august 2005 | 16 mai 2024 |  |
| Legea spălării banilor (Legea nr. 129/2019) | 14 | 21 iulie 2019 | 26 octombrie 2025 |  |
| Legea salarizării bugetarilor (Legea-cadru nr. 153/2017) | 63 | 1 iulie 2017 | 19 decembrie 2026 |  |
| Drepturile consumatorilor în contracte (OUG nr. 34/2014) | 10 | 13 iunie 2014 | 27 septembrie 2026 |  |
| Legea persoanelor cu handicap (Legea nr. 448/2006) | 67 | 1 ianuarie 2007 | 1 ianuarie 2027 |  |
| Legea violenței domestice (Legea nr. 217/2003) | 26 | 27 august 2003 | 28 martie 2026 |  |
| Punerea în aplicare a Codului civil (Legea nr. 71/2011) | 13 | 1 octombrie 2011 | 30 august 2025 |  |
| Punerea în aplicare a Codului penal (Legea nr. 187/2012) | 3 | 1 februarie 2014 | 9 iulie 2023 |  |
| Punerea în aplicare a Codului de procedură civilă (Legea nr. 76/2012) | 4 | 15 februarie 2013 | 19 octombrie 2014 |  |
| Punerea în aplicare a Codului de procedură penală (Legea nr. 255/2013) | 2 | 1 februarie 2014 | 28 iunie 2014 |  |
| Legea IMM-urilor (Legea nr. 346/2004) | 19 | 1 august 2004 | 12 decembrie 2025 |  |
| Legea privind faptele de corupție (Legea nr. 78/2000) | 13 | 18 mai 2000 | 23 iulie 2022 |  |
| Cooperarea judiciară internațională în materie penală (Legea nr. 302/2004) | 17 | 30 august 2004 | 19 octombrie 2025 |  |
| Legea executării pedepselor (Legea nr. 254/2013) | 14 | 1 februarie 2014 | 24 martie 2024 |  |
| Executarea pedepselor neprivative de libertate (Legea nr. 253/2013) | 4 | 1 februarie 2014 | 21 mai 2021 |  |
| Protecția mediului (OUG nr. 195/2005) | 21 | 29 ianuarie 2006 | 7 aprilie 2022 |  |
| Indemnizația de creștere a copilului (OUG nr. 111/2010) | 20 | 1 ianuarie 2011 | 19 septembrie 2023 |  |
| Creditele pentru consumatori (OUG nr. 50/2010) | 9 | 21 iunie 2010 | 17 martie 2024 |  |
| Legea alegerilor parlamentare (Legea nr. 208/2015) | 16 | 27 iulie 2015 | 8 octombrie 2024 |  |
| Legea alegerilor locale (Legea nr. 115/2015) | 7 | 23 mai 2015 | 27 iulie 2023 |  |
| Codul aerian (Legea nr. 21/2020) | 2 | 19 iunie 2020 | 2 martie 2022 |  |
| Concediile medicale (OUG nr. 158/2005) | 38 | 1 ianuarie 2006 | 1 iulie 2026 |  |
| Legea integrității (Legea nr. 176/2010) | 17 | 5 septembrie 2010 | 31 august 2026 |  |
| Legea șomajului (Legea nr. 76/2002) | 37 | 1 martie 2002 | 9 martie 2026 |  |
| Legea drepturilor pacientului (Legea nr. 46/2003) | 15 | 28 februarie 2003 | 16 noiembrie 2026 |  |
| Legea drogurilor (Legea nr. 143/2000) | 15 | 3 august 2000 | 30 decembrie 2026 | 3 |
| Casele de marcat (OUG nr. 28/1999) | 32 | 31 martie 1999 | 2 februarie 2026 |  |
| Legea finanțelor publice locale (Legea nr. 273/2006) | 44 | 1 ianuarie 2007 | 19 decembrie 2026 |  |
| Legea sănătății (Legea nr. 95/2006) | 215 | 1 mai 2006 | 29 decembrie 2026 |  |
| Legea pensiilor (Legea nr. 360/2023) | 4 | 1 septembrie 2024 | 1 ianuarie 2027 |  |
| Legea finanțelor publice (Legea nr. 500/2002) | 26 | 1 ianuarie 2003 | 1 ianuarie 2027 |  |

- Textele vin din [romania-law](https://github.com/lexifina/romania-law) (Lexifina, CC0), care le preia de pe Portalul Legislativ. Forma
  inițială și republicările au fost comparate, cuvânt cu cuvânt, cu textele din API-ul oficial.
- În forma de azi, fiecare paragraf a fost căutat în textul inițial, în republicări și în actele modificatoare. Excepție fac denumirile
  înlocuite prin alte legi, verificate separat, și câteva sume: pragurile din 2026 de la art. 7 și 19 din Legea achizițiilor publice
  și cei 32 de lei de la art. 129 din Legea drepturilor copilului, pentru care actul care le-a stabilit nu a fost găsit.
- Diacriticele lipsă din formele vechi au fost completate automat, deci pot rămâne greșeli de scriere.
- Istoricul începe mai târziu decât legea la Legea contabilității (republicarea din 2002) și la Protecția consumatorilor (republicarea din
  2007). La legile de punere în aplicare a codurilor începe la intrarea în vigoare a întregii legi.
- Unele date sunt cele la care portalul a înregistrat modificarea, nu cele din actul modificator. Se întâmplă la denumirile de ministere,
  la sumele trecute în lei noi și la câteva modificări ajunse în text abia la republicare. Commiturile fără act modificator identificat au
  titlul „text actualizat în evidența oficială”.
- La Legea drogurilor, modificările din 1 februarie 2014 (Legile nr. 187/2012 și 255/2013) apar abia la republicarea din 6 martie 2014.
- Corectate față de portal, după actele oficiale: art. 6 din Legea evaziunii fiscale (pedeapsa este închisoare de la un an la 6 ani din
  1 februarie 2014), art. 21-31 din Legea nr. 78/2000 (abrogate sau modificate la 1 februarie 2014, nu în 2017), art. 23-25 din Legea violenței
  domestice (modificate în ianuarie 2004, nu în 2009), art. 98 din OUG nr. 195/2005 (1 februarie 2014, nu 2015), art. 11 și 31 din OUG
  nr. 111/2010 (paragrafe pierdute între 2012 și 2016) și modificările aduse de Legea nr. 76/2012 Legii dreptului de autor și Legii
  nr. 544/2001 (15 februarie 2013, nu 1 februarie). Au fost îndreptate și texte care dispăreau sau apăreau din greșeală între două forme.
- Textele declarate neconstituționale sunt păstrate, cu o notă, până la modificarea lor prin lege, chiar dacă portalul le-a șters.
- Legile nr. 71/2011 și 187/2012 citează articolele din alte legi pe care le-au modificat. Sursa înlocuiește uneori citatul cu forma de azi
  a legii citate; aici, articolele pe care niciun act nu le-a modificat direct au textul din Monitorul Oficial.
- Anexele Legii-cadru nr. 153/2017 (tabelele de salarii) vin din textul publicat și din cele 49 de forme consolidate ale portalului. Tabelele au
  fost refăcute, iar fiecare modificare apare la data la care a intrat în vigoare. Sumele sunt cele din lege, pentru anul 2022. Salariile
  plătite efectiv sunt stabilite și prin alte acte, de exemplu OUG nr. 128/2023, 19/2024 și 54/2026. Menținerea lor în 2027 apare ca notă la articole.
- Modificările aduse de OUG nr. 58/2026 legilor nr. 304/2022 și 305/2022 se aplică abia după intrarea în vigoare a legii bugetului
  de stat pe 2027 și nu sunt incluse.
- Derogările din alte acte nu sunt incluse.
- Legea sănătății a fost republicată în 2015 cu articolele renumerotate. Textul art. 266 alin. (1) și art. 281 alin. (1) lit. g) din
  2011-2013 nu a fost găsit în forma lui originală. Legea nr. 61/2026, care o modifică, se aplică abia la 30 de zile după intrarea în
  vigoare a legii bugetului de stat pe 2027 și nu este inclusă.
- Istoricul Legii pensiilor începe la 1 septembrie 2024, când a intrat în vigoare aproape toată legea.
- Anexele au fost comparate, cuvânt cu cuvânt, cu textele oficiale. Rândurile de puncte din formulare pot avea altă lungime, iar căsuțele
  de completat sunt scrise `/_/`. Formula dobânzii anuale efective din OUG nr. 50/2010 a fost rescrisă pe un singur rând.

## Legi cu forma actuală

20 de legi, cu 42 de forme. La Legea nr. 196/2016 istoricul e complet. La celelalte începe cu forma din care au fost preluate și urmează să fie
completat.

| Act | Forme | Prima formă | Forma de azi |
|---|---|---|---|
| Asociațiile și fundațiile (OG nr. 26/2000) | 4 | 8 octombrie 2024 | 6 noiembrie 2026 |
| Legea ordinii și liniștii publice (Legea nr. 61/1991) | 1 | 13 iunie 2026 | 13 iunie 2026 |
| Transparența în exercitarea demnităților publice (Legea nr. 161/2003) | 5 | 29 mai 2023 | 14 decembrie 2026 |
| Legea locuinței (Legea nr. 114/1996) | 1 | 30 iulie 2022 | 30 iulie 2022 |
| Combaterea discriminării (OG nr. 137/2000) | 1 | 2 iulie 2022 | 2 iulie 2022 |
| Legea cetățeniei (Legea nr. 21/1991) | 3 | 15 martie 2025 | 30 noiembrie 2026 |
| Asigurarea obligatorie auto, RCA (Legea nr. 132/2017) | 1 | 13 decembrie 2025 | 13 decembrie 2025 |
| Legea partidelor politice (Legea nr. 14/2003) | 1 | 10 iunie 2015 | 10 iunie 2015 |
| Legea avocaților (Legea nr. 51/1995) | 2 | 15 aprilie 2023 | 6 iulie 2026 |
| Venitul minim de incluziune (Legea nr. 196/2016) | 4 | 1 aprilie 2023 | 14 aprilie 2026 |
| Finanțarea partidelor politice și a campaniilor electorale (Legea nr. 334/2006) | 3 | 19 septembrie 2020 | 13 februarie 2021 |
| Legea alegerilor prezidențiale (Legea nr. 370/2004) | 1 | 10 mai 2024 | 10 mai 2024 |
| Legea alegerilor europarlamentare (Legea nr. 33/2007) | 3 | 15 februarie 2013 | 13 februarie 2014 |
| Actele de stare civilă (Legea nr. 119/1996) | 2 | 27 martie 2025 | 6 iulie 2026 |
| Libera circulație în străinătate și pașapoartele (Legea nr. 248/2005) | 1 | 15 martie 2025 | 15 martie 2025 |
| Legea concurenței (Legea nr. 21/1996) | 2 | 26 iunie 2025 | 13 martie 2026 |
| Legea notarilor publici (Legea nr. 36/1995) | 1 | 6 decembrie 2024 | 6 decembrie 2024 |
| Legea Poliției Române (Legea nr. 218/2002) | 1 | 25 august 2022 | 25 august 2022 |
| Legea energiei electrice și a gazelor naturale (Legea nr. 123/2012) | 3 | 19 decembrie 2025 | 26 iulie 2026 |
| Regimul deșeurilor (OUG nr. 92/2021) | 2 | 15 mai 2025 | 11 iulie 2026 |

- Textele vin din [romania-law](https://github.com/lexifina/romania-law) (Lexifina, CC0), iar Legea nr. 196/2016 din
  [romanian-law-data](https://github.com/scriptogre/romanian-law-data) (Christian Tanul, CC BY 4.0). Au fost comparate între ele și cu
  actele modificatoare din API-ul oficial al Portalului Legislativ. Capitolele și anexele vin din textele oficiale.
- Modificările mai noi decât sursa au fost aplicate după textul oficial al actelor.
- Art. 34^2 din Legea cetățeniei (dosarul electronic) se aplică din 30 noiembrie 2026: Legea nr. 104/2026 a amânat termenul de la 30 iunie.
- Legea nr. 33/2007 a fost republicată în august 2012, dar textul republicat se aplică din 15 februarie 2013, odată cu Codul de procedură civilă.
  Formele ei sunt refăcute din textul publicat și din cele două acte care l-au modificat, apoi comparate cu forma de pe portal.
- Lipsesc anexele publicate doar ca imagine: cele 12 modele de acte din Legea nr. 119/1996 și anexele 4 și 5 din OUG nr. 92/2021.
- Din Legea nr. 161/2003 lipsește Cartea a II-a, care doar modifică alte legi.
- Legea nr. 196/2016 a fost modificată de mai multe ori înainte să se aplice; istoricul începe la 1 aprilie 2023, cu aceste modificări incluse.
- Mențiunile despre transpunerea directivelor europene și deciziile Înaltei Curți de Casație și Justiție nu sunt incluse.

## Licență

Textele oficiale ale legilor nu sunt protejate de drepturi de autor (Legea nr. 8/1996, art. 9).
Structura, metadatele și istoricul din acest repo sunt sub licența [CC BY 4.0](LICENSE).
