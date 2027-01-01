# Inforenergetica — interaktivni tečaj

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna; deskriptivna studija (bez terapijskih tvrdnji) · **Izvan mreže:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **rumunjski, engleski, francuski, talijanski, španjolski, portugalski (PT), njemački, mađarski**

Obrazovni tečaj izvan mreže u jednoj HTML datoteci o inforenergetici (13 stupnjeva plus razina IOS), sa SWOT/TOWS analizom, pojmovnikom i samoprocjenom.

**Aplikacija uživo:** https://chiuta.github.io/Inforenergetica/

![Snimka zaslona](screenshot.en.png)

## Napomena

Inforenergetika je nekonvencionalna praksa **bez znanstvene potvrde**: opisani mehanizmi nisu potvrđeni kontroliranim studijama, a znanstvena zajednica je smatra pseudoznanošću. Aplikacija opisuje jednu tradiciju u obrazovne i kulturne svrhe. **Nije liječnički savjet, dijagnoza ni liječenje** i ne zamjenjuje liječnika. Ne odgađajte i ne prekidajte propisano liječenje. Isto je upozorenje stalno prikazano u aplikaciji, u svakom odjeljku.

## Što je to

Obrazovna sinteza na rumunjskom jeziku, strukturirana u 13 uzastopnih stupnjeva i „vrhovnu“ razinu IOS, koja slijedi strukturu jedne specijalizirane škole u Rumunjskoj (povijesna atribucija prikazana u aplikaciji, ovdje neovisno neprovjerena). Aplikacija navodi da ne predstavlja službeni materijal nijedne škole.

## Značajke

Provjereno u kodu i u pregledniku:
- Navigacija po odjeljcima: Početna, Povijest i kontekst, SWOT / TOWS analiza, Temeljni pojmovi, Stupnjevi I–XIII, IOS, Osobni dnevnik, Kalibracijski test, Pojmovnik, Samoprocjena, Izvori.
- SWOT analiza i TOWS matrica područja (8 kartica: 4 SWOT + 4 TOWS strategije).
- Kalibracijski test: četiri položaja, od kojih se u svakom krugu nasumično bira jedan (generator `crypto.getRandomValues`, s rezervnim `Math.random`); prikazuje krugove, pogotke i standardno odstupanje očekivano slučajno. Ne mjeri nikakvu energiju ni sposobnost.
- Izravne veze na odjeljke (`#grad-3`, `#swot` itd.) i ispravne tipke preglednika „Natrag“/„Naprijed“ među odjeljcima; adresa ne sadrži osobne podatke i ništa se ne pohranjuje.
- Pretraga cijelog tečaja i pojmovnika, bez obzira na dijakritike.
- Samoprocjena s 12 pitanja.
- Osobni dnevnik (preuzimanje .txt, kopiranje u međuspremnik, brisanje); neobavezno, okvir „Zadrži dnevnik u ovom pregledniku“ (zadano isključeno); upozorenje pri napuštanju stranice ako postoji tekst koji nije ni preuzet ni zadržan.
- Veličina teksta: tipka „Aa“ u gornjoj traci kružno mijenja 100% / 115% / 130%.
- Svijetla/tamna tema, čitanje naglas (sinteza govora preglednika), održavanje zaslona budnim (Wake Lock), cijeli zaslon, ispis / izvoz cijelog tečaja u PDF.

## Korisnički vodič

1. Otvorite stranicu i pročitajte upozorenje na vrhu.
2. Odaberite odjeljak iz izbornika s lijeve strane (na mobitelu: tipka ☰; Escape ga zatvara).
3. Prođite stupnjeve redom ili potražite pojam u „Pretraži cijeli tečaj“.
4. U „Kalibracijskom testu“ pritisnite jedan položaj; rezultat je čisto statistički, ~25 % na dugi rok.
5. U „Osobnom dnevniku“ zapišite bilješke i pritisnite „Preuzmi dnevnik“ prije zatvaranja stranice.
6. „Samoprocjena“ provjerava samo vaše razumijevanje gradiva tečaja.
7. Tipka pisača otvara dijalog za ispis cijelog tečaja.

## Privatnost i mreža

- Pohrana: aplikacija prema zadanim postavkama ne pohranjuje ništa (ni `sessionStorage`, IndexedDB ni kolačiće). Jedina je iznimka opcija „Zadrži dnevnik u ovom pregledniku“, koju sami uključujete: tekst dnevnika tada se sprema u `localStorage` (ključevi `inforenergetica-jurnal` i `inforenergetica-jurnal-pastrat`), samo na ovom uređaju; isključivanje opcije ili „Očisti“ briše ga. Ako je opcija isključena, dnevnik i napredak gube se pri zatvaranju/ponovnom učitavanju, a dnevnik se zadržava samo ako ga preuzmete. Veličina teksta se ne pamti.
- Mreža: u kodu nisam pronašao nijedan `fetch`, skriptu, font, sliku ni vanjsku vezu; nema vanjskih poslužitelja. CSP stranice blokira svaku vanjsku vezu.
- Dopuštenja: aplikacija ne traži nijedno. Neobavezno, kad pritisnete tipke: sinteza govora, Wake Lock, cijeli zaslon, međuspremnik, vibracija (na uređajima koji je imaju), izvorno dijeljenje (tipka „Podijeli rezultat“, samo ako ga preglednik nudi).
- Nula telemetrije, bez računa.

## Ograničenja i upozorenja

- Sadržaj iznosi tvrdnje tradicije onako kako ih ona formulira; one nisu znanstveno dokazane.
- „Inforenergetska snaga“, „dijagnoza“ i „teleodređivanje“ nisu fizikalna mjerenja.
- Povijesne reference na osobe i organizacije u odjeljku „Povijest i kontekst“ potječu iz teksta i nisu neovisno provjerene.
- Napredak („X / 14 stupnjeva“) prikazuje samo odjeljke otvorene u trenutačnoj sesiji.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba mu ni internet ni poslužitelj.

## Ploča dokaza: izvori (2026-10-27)

Napomena **„Što kažu dokazi“** sada stoji ispod trajnog upozorenja: nisu pronađene objavljene metaanalize, sustavni pregledi ni kontrolirana ispitivanja za inforenergetiku kao takvu („izvor treba dopuniti“); srodne prakse „biopolja“ navode se putem Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Bez terapijske tvrdnje.

### Provjera izvora (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: naslov i DOI 10.1007/s12529-009-9062-4 potvrđeni (zapis eScholarship; sažetak: snažni dokazi za smanjenje boli u populacijama s boli, umjereni u nekim skupinama, nejasni drugdje, „potreba za daljnjim visokokvalitetnim studijama“). Volumen/broj/stranice `17(1):1-16` nisu bili vidljivi na stranicama koje sam mogao otvoriti pa ostaju nepotvrđeni.
- **Dodano** (srodna praksa, ne sama inforenergetika): Memorial Sloan Kettering Cancer Center, „BioResonance Therapy“ (stranica ažurirana 25. veljače 2021.): „Biorezonantne terapije temelje se na nedokazanim teorijama.“ Stranica je otvorena i njezin sadržaj pročitan; odnosi se na biorezonanciju, koja je srodna, ali nije istovjetna onomu što tečaj poučava.
- Za inforenergetiku kao takvu: još uvijek nije pronađena metaanaliza, sustavni pregled ni kontrolirano ispitivanje; označeno kao „izvor treba dopuniti“.

## Povijest / Dnevnik promjena

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dodirne površine i najmanja veličina teksta. Dodirne površine/tekst ispravljeni u aplikaciji.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.2.2 — 2026-10-22
- Izvorni prozori preglednika confirm()/prompt() zamijenjeni vlastitim dijalozima prevedenima na 8 jezika (brisanje dnevnika); tekst od najmanje 12 px na mobitelu.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 12. listopada 2026. — verzija 1.0.0
- 1.0.0 — 2026-10-12: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (rev. 3)
- Navigacija među odjeljcima odražava se u adresi (`#id`): izravne veze, ispravna tipka „Natrag“/„Naprijed“, nevažeći ili nepoznati hash vodi na Početnu. Ne dodaje se nikakva pohrana. CSP: hash ponovno izračunat.

### 11. listopada 2026. (rev. 2)
- Dnevnik: neobavezna (opt-in) lokalna pohrana i upozorenje pri napuštanju stranice s nespremljenim tekstom; polje statusa čitači zaslona objavljuju (`role="status"`).
- Tipka „Aa“ za veličinu teksta (100/115/130%); gornja traka ne prelazi širinu pri 360 px.
- Upozorenje o nedostatku znanstvene potvrde ostaje nepromijenjeno.

### 11. listopada 2026.
- Osobni dnevnik: ispod polja za tekst sada se trajno prikazuju broj znakova i činjenica da se tekst ne sprema automatski (prije je polje statusa ostajalo prazno do neke radnje).
- Pristupačnost: gornja traka je `<header>`; axe-core prijavljuje 0 povreda pri 1280 i 360 px.
- CSP: `script-src` koristi SHA-256 hash umjesto `'unsafe-inline'` (aplikacija nema inline rukovatelja).
- Upozorenje o nedostatku znanstvene potvrde ostaje nepromijenjeno.

## Licencija

MIT — vidi datoteku LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

Inforenergetica je obrazovni tečaj na rumunjskom jeziku, u jednoj datoteci i izvan mreže, o „inforenergetici“, nekonvencionalnoj praksi bez znanstvene potvrde (koju znanstvena zajednica smatra pseudoznanošću). Uključuje 13 stupnjeva plus najvišu razinu, SWOT/TOWS analizu, pojmovnik, kviz i igru „kalibracije“ temeljenu na slučajnosti koja ništa ne mjeri. Trajno upozorenje navodi da nije liječnički savjet. Bez pohrane, bez vanjskih zahtjeva, bez telemetrije.
