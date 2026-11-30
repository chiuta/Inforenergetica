# Inforenergetica — interaga kurso

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Lasta ĝisdatigo:** 2026-11-22

**Stato:** stabila; priskriba studo (sen terapiaj asertoj) · **Senrete:** plene (neniuj retaj petoj)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Senreta eduka kurso en unu sola HTML-dosiero pri inforenergetiko (13 gradoj plus la nivelo IOS), kun SWOT/TOWS-analizo, glosaro kaj mem-taksado.

**Reta apliko:** https://chiuta.github.io/Inforenergetica/

![Ekrankopio](screenshot.en.png)

## Malgarantio

Inforenergetiko estas nekonvencia praktiko **sen scienca validigo**: la priskribitaj mekanismoj ne estas konfirmitaj de kontrolitaj studoj, kaj la scienca komunumo rigardas ĝin kiel pseŭdoscienco. La apliko priskribas tradicion, por edukaj kaj kulturaj celoj. **Ĝi ne estas medicina konsilo, diagnozo aŭ kuracado** kaj ne anstataŭas kuraciston. Ne prokrastu nek interrompu preskribitan kuracadon. La sama averto estas konstante montrata en la apliko, en ĉiu sekcio.

## Kio ĝi estas

Eduka sintezo en la rumana lingvo, strukturita en 13 sinsekvaj gradoj kaj la "supera" nivelo IOS, kiu sekvas la strukturon de specialigita lernejo en Rumanio (historia atribuo prezentita en la apliko, ĉi tie ne sendepende kontrolita). La apliko deklaras, ke ĝi ne reprezentas la oficialan materialon de iu ajn lernejo.

## Funkcioj

Kontrolitaj en la kodo kaj en la retumilo:
- Navigado laŭ sekcioj: Hejmo, Historio kaj kunteksto, SWOT / TOWS-analizo, Fundamentaj konceptoj, Gradoj I–XIII, IOS, Persona taglibro, Kalibra testo, Glosaro, Mem-taksado, Rimedoj.
- SWOT-analizo de la fako kaj TOWS-matrico (8 kartoj: 4 SWOT + 4 TOWS-strategioj).
- Kalibra testo: kvar pozicioj, unu hazarde elektita en ĉiu raŭndo (generilo `crypto.getRandomValues`, kun rezerva `Math.random`); ĝi montras raŭndojn, trafojn kaj la norman devion atendatan laŭ hazardo. Ĝi mezuras nenian energion nek kapablon.
- Rektaj ligiloj al sekcioj (`#grad-3`, `#swot`, ktp.) kaj funkciantaj retumilaj butonoj "Reen"/"Antaŭen" inter sekcioj; la adreso enhavas neniujn personajn datumojn kaj nenio estas konservata.
- Serĉo tra la tuta kurso kaj la glosaro, ignorante diakritojn.
- Mem-taksado kun 12 demandoj.
- Persona taglibro (elŝuto .txt, kopio al la tondujo, forigo); laŭvole, markobutono "Konservi la taglibron en ĉi tiu retumilo" (defaŭlte malŝaltita); averto dum forlaso de la paĝo, se estas teksto nek elŝutita nek konservita.
- Grandeco de teksto: la butono "Aa" en la supra breto ciklas inter 100% / 115% / 130%.
- Hela/malhela etoso, voĉlegado (la parolsintezo de la retumilo), konservado de la ekrano maldormanta (Wake Lock), plena ekrano, printado / PDF-eksporto de la tuta kurso.

## Uzogvidilo

1. Malfermu la paĝon kaj legu la averton supre.
2. Elektu sekcion el la maldekstra menuo (en poŝtelefono: la butono ☰; Escape fermas ĝin).
3. Trairu la gradojn laŭ ordo aŭ serĉu terminon en "Serĉi en la tuta kurso".
4. En "Kalibra testo" premu pozicion; la rezulto estas pure statistika, ~25% longtempe.
5. En "Persona taglibro" skribu viajn notojn kaj premu "Elŝuti la taglibron" antaŭ ol fermi la paĝon.
6. "Mem-taksado" kontrolas nur vian komprenon de la kursa materialo.
7. La printila butono malfermas la printan dialogon por la tuta kurso.

## Privateco kaj reto

- Konservado: defaŭlte la apliko konservas nenion (nek `sessionStorage`, IndexedDB aŭ kuketojn). La sola escepto estas la opcio "Konservi la taglibron en ĉi tiu retumilo", kiun vi mem ŝaltas: la teksto de la taglibro tiam estas konservata en `localStorage` (ŝlosiloj `inforenergetica-jurnal` kaj `inforenergetica-jurnal-pastrat`), nur en ĉi tiu aparato; malmarkado aŭ "Forigi" forigas ĝin. Se la opcio estas malŝaltita, la taglibro kaj la progreso perdiĝas ĉe fermo/reŝargo, kaj la taglibro estas konservita nur se vi elŝutas ĝin. La grandeco de teksto ne estas memorata.
- Reto: mi trovis en la kodo neniun `fetch`, skripton, tiparon, bildon aŭ eksteran ligilon; ne ekzistas eksteraj gastigantoj. La CSP de la paĝo blokas ajnan eksteran konekton.
- Permesoj: la apliko petas neniun. Laŭvole, kiam vi premas la butonojn: parolsintezo, Wake Lock, plena ekrano, tondujo, vibrado (en aparatoj kiuj havas ĝin), denaska kunhavigo (la butono "Kunhavigi la rezulton", nur se la retumilo ofertas ĝin).
- Nula telemetrio, neniu konto.

## Limoj kaj avertoj

- La enhavo prezentas la asertojn de la tradicio tiel, kiel ĝi formulas ilin; ili ne estas scienc-pruvitaj.
- "Inforenergetika forto", "diagnozo" kaj "teledeterminado" ne estas fizikaj mezuroj.
- La historiaj referencoj al personoj kaj organizoj en la sekcio "Historio kaj kunteksto" venas el la teksto kaj ne estis sendepende kontrolitaj.
- La progreso ("X / 14 gradoj") montras nur la sekciojn malfermitajn en la nuna seanco.

## Loka / senreta rulado

Elŝutu `index.html` kaj malfermu ĝin en retumilo; ĝi bezonas nek interreton nek servilon.

## Panelo de pruvoj: fontoj (2026-10-27)

Noto **"Kion diras la pruvoj"** (ŝlosilo `ev_html`, 8 lingvoj) troviĝas nun sub la konstanta malgarantio: oni ne trovis publikigitajn metaanalizojn, sistemajn reviziojn aŭ kontrolitajn provojn pri inforenergetiko mem ("fonto plenigenda"); rilataj "biokampaj" praktikoj estas citataj per Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Neniu terapia aserto.

### Kontrolo de fontoj (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: titolo kaj DOI 10.1007/s12529-009-9062-4 konfirmitaj (rekordo de eScholarship; resumo: fortaj pruvoj pri doloro-mildigo ĉe dolor-populacioj, modestaj en kelkaj grupoj, neklaraj aliloke, "bezono de pliaj altkvalitaj studoj"). La volumo/numero/paĝoj `17(1):1-16` ne videblis en la paĝoj, kiujn mi povis malfermi, tial ili restas nekonfirmitaj.
- **Aldonita** (rilata praktiko, ne inforenergetiko mem): Memorial Sloan Kettering Cancer Center, "BioResonance Therapy" (paĝo ĝisdatigita la 25-an de februaro 2021): "Bioresonance therapies are based on unproven theories." La paĝo estis malfermita kaj ĝia enhavo legita; ĝi traktas biorezonancon, kiu estas rilata sed ne identa al tio, kion la kurso instruas.
- Pri inforenergetiko mem: ankoraŭ neniu metaanalizo, sistema revizio aŭ kontrolita provo trovita; markita "fonto plenigenda".

## Historio / Ŝanĝoprotokolo

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: tuŝceloj kaj minimuma grandeco de teksto. Tuŝceloj/teksto korektitaj en la apliko.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 kun 600 000 ripetoj, protekto kontraŭ clickjacking.

### 1.2.2 — 2026-10-22
- Denaskaj retumilaj skatoloj confirm()/prompt() anstataŭitaj per propraj dialogoj tradukitaj en 8 lingvojn (forigo de la taglibro); teksto de almenaŭ 12 px en poŝtelefono.

### 1.1.0 — 2026-10-14
- Rezervkopio kaj etikedado de datumoj (fff-kit).

### 12 oktobro 2026 — versio 1.0.0
- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la apliko

### 11 oktobro 2026 (rev. 3)
- Navigado inter sekcioj estas reflektata en la adreso (`#id`): rektaj ligiloj, funkcianta butono "Reen"/"Antaŭen", nevalida aŭ nekonata hash kondukas al Hejmo. Neniu konservado aldonita. CSP: hash rekalkulita.

### 11 oktobro 2026 (rev. 2)
- Taglibro: laŭvola (opt-in) loka konservado kaj averto dum forlaso de la paĝo kun nekonservita teksto; la statuskampo estas anoncata de ekranlegiloj (`role="status"`).
- Butono "Aa" por la grandeco de teksto (100/115/130%); la supra breto ne superas la larĝon ĉe 360 px.
- La averto pri la manko de scienca validigo restas senŝanĝa.

### 11 oktobro 2026
- Persona taglibro: sub la tekstokampo nun estas konstante montrataj la nombro de signoj kaj la fakto, ke la teksto ne estas konservata aŭtomate (antaŭe la statuskampo restis malplena ĝis ago).
- Alirebleco: la supra breto estas `<header>`; axe-core raportas 0 malobservojn ĉe 1280 kaj 360 px.
- CSP: `script-src` uzas SHA-256-hash anstataŭ `'unsafe-inline'` (la apliko ne havas inline-traktilojn).
- La averto pri la manko de scienca validigo restas senŝanĝa.

## Licenco

MIT — vidu la dosieron LICENSE.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

Inforenergetica estas senreta eduka kurso en unu dosiero, en la rumana lingvo, pri "inforenergetiko", nekonvencia praktiko sen scienca validigo (rigardata kiel pseŭdoscienco de la scienca komunumo). Ĝi inkluzivas 13 gradojn plus supran nivelon, SWOT/TOWS-analizon, glosaron, kvizon kaj hazar-bazitan "kalibran" ludon, kiu mezuras nenion. Konstanta malgarantio deklaras, ke ĝi ne estas medicina konsilo. Neniu konservado, neniaj eksteraj petoj, neniu telemetrio.
