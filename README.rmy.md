# Inforenergetica — interaktivno kurso

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.1.3 · **Applesko nevipe:** 22 novembro 2026

**Statuso:** stabilo; ramosardo xanipe (bi sastyarde phenimata) · **Offline:** sa (bi rețeaki mangimata)

Čhibi e interfaceske: **Româna, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jekh offline sikljovipnaskero kurso ande jekh HTML file pal e inforenergetica (13 grada vaś e IOS-ski nivela), e SWOT/TOWS analizasa, glosaro thaj korkoro-pharuvipen.

**Aplikacia ande rețea:** https://chiuta.github.io/Inforenergetica/

![Screenshot](screenshot.en.png)

## Dikhipnaskero lilorro

E inforenergetica si jekh na-tradicionalo praktika **bi nauki dokazimaski**: e mehanizmi so si ramome naj dokazime e kontrolimen xanimatenca, thaj e naukakiri komuniteta dikhel la sar pseudonauka. E aplikacia ramosarel jekh tradicia, vaś sikljovipnaskere thaj kulturakere kamimata. **Naj sastyarde sfato, diagnoza vai sastyaripen** thaj našti te ćhivel than e doktorosko. Ma ačhar vai ma phagr jekh sastyaripen so sas dino. O isto dikhipnaskero lilorro sikavel pes ande aplikacia sa o than, pe sa e jekhe sekciji.

## So si

Jekh sikljovipnaskero sinteza pe rumunikani čhib, avdisardi ande 13 pala-peske grada thaj e "bari" nivela IOS, savi del palal e struktura jekhe specializime školakiri ande Romania (e istoriko ramomos si sikavdo ande aplikacia, kathe naj kontrolime korkoro). E aplikacia phenel kaj naj oficialo materialo ni jekhe školakiro.

## Šajdimata

Kontrolime ande kodo thaj ande browseri:
- Navigacia pe sekciji: Kher, Istoria thaj kontekst, SWOT / TOWS analiza, Fundamentalo gindurja, Grada I–XIII, IOS, Personalo djurnalo, Kalibrimaski proba, Glosaro, Korkoro-pharuvipen, Resursi.
- E SWOT analiza e domeniosko thaj e TOWS matrica (8 kartonuri: 4 SWOT + 4 TOWS stratiji).
- Kalibrimaski proba: štar than, jekh lino pe intamplarea ande sa o raundo (generatoro `crypto.getRandomValues`, e `Math.random` sar rezerva); sikavel e raundurja, e jekhetanimata thaj e standardo diferenca so ašteptinel pes pe intamplarea. Na masurinel khanči energia vai kapacitate.
- Direktno linkuri pe sekciji (`#grad-3`, `#swot` thaj aver) thaj e browserosko "Pale"/"Angle" butoni so kerel buti maškar e sekciji; e adresa naj personalo datenca thaj khanči na ačhol rakhimo.
- Rodipe pe sa o kurso thaj e glosaro, bi te dikhen e diakritikuri.
- Korkoro-pharuvipen e 12 puči.
- Personalo djurnalo (xuvipe .txt, kopiripe ande clipboard, thovipe); alternativo, jekh checkbox "Rakh o djurnalo ando kava browseri" (vaćardo implicito); dikhipnaskero lilorro kana nikljol e pagina te si text so naj ni xuvdo ni rakhlo.
- Marimea e textoski: o buton "Aa" ande opral e bar ćirkulinel 100% / 115% / 130%.
- Resnjardi/kalo tema, genipe pe glaso (e browserosko sintezo e vakeriskoro), ačhel o ekrano phandado (Wake Lock), pherdo ekrano, printipe / exporto PDF pe sa o kurso.

## Ghidi e xasnaripnaskero

1. Putrde e pagina thaj genen o dikhipnaskero lilorro opral.
2. Alosaren jekh sekcia andar o kharo menu (pe mobilo: o buton ☰; Escape phandel les).
3. Phiren e grada pe rindo vai rodan jekh termeno ande "Rodipe pe sa o kurso".
4. Ande "Kalibrimaski proba" našaven jekh than; o rezultato si numai statistiko, ~25% pe lungo vrama.
5. Ande "Personalo djurnalo" ramon tumare notiji thaj našaven "Xuv o djurnalo" angla te phandel e pagina.
6. O "Korkoro-pharuvipen" dikhel numai sar achaves o materialo e kursosko.
7. O buton e printereskoro putrel o dialogo e printiriskoro pe sa o kurso.

## Privatnost thaj rețea

- Rakhipe: implicito e aplikacia khanči na rakhel (ni `sessionStorage`, ni IndexedDB, ni cookies). E jekh exceptia si e opcia "Rakh o djurnalo ando kava browseri", savi tume korkore ćhivena la: tegani o text e djurnalosko rakhel pes ande `localStorage` (e ćavi `inforenergetica-jurnal` thaj `inforenergetica-jurnal-pastrat`), numai pe kava aparato; kana nakhaves o semno vai "Thov" khoslarel les. Te si e opcia vaćardi, o djurnalo thaj o progreso našavel pes kana phandes/neve ćhives, thaj o djurnalo ačhol numai te xuves les. E marimea e textoski na ličarel pes.
- Rețea: ande kodo na arakhlem ni `fetch`, ni script, ni font, ni imaginea, ni avrutni linka; naj avrutne hosturi. E CSP e paginakiri phandel sa avrutni lićarimos.
- Permisiji: e aplikacia na mangel khanči. Alternativo, kana našaves e butoni: sintezo e vakeriskoro, Wake Lock, pherdo ekrano, clipboard, vibracia (pe aparatura so si lenđe), nativno xutipe ("Xut o rezultato" buton, numai te del les o browseri).
- Zero telemetria, bi kontosko.

## Limiti thaj dikhipnaskere lilorra

- O content sikavel e phenimata e tradiciake sar bičhalel len ola; naj dokazime naukakere.
- "Inforenergetikani zor", "diagnoza" thaj "teledeterminarea" naj fizikane masurimata.
- E istorike referenci pal manuša thaj organizaciji ande sekcia "Istoria thaj kontekst" avena andar o text thaj naj kontrolime korkoro.
- O progreso ("X / 14 grada") sikavel numai e sekciji putrde ande akhanutni sesia.

## Te čhives lokalo / offline

Xuven o `index.html` thaj putren les ande jekh browseri; naj les trubul ni internet ni server.

## Dovada-panelo: izvora (2026-10-27)

Jekh nota **"So phenen e dovadi"** (ćavi `ev_html`, 8 čhiba) si akana tel o permanento dikhipnaskero lilorro: na arakhle ni meta-analizi, ni sistematikane dikhimata, ni kontrolime probi pal e inforenergetica sar kodoj ("izvoro te pherdol"); e phare praktiki "biofield" si phenme pal Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Naj sastyarimaski phenimata.

### Kontrolo e izvoreskoro (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: o anav thaj o DOI 10.1007/s12529-009-9062-4 si sigurime (ramomos eScholarship; abstrakto: zorali dovada pal o khamipe e dukhako ande grupi e dukhaleske, mešti ande varesave grupi, na sigurno ande averen, "trubul but kvalitativne explorimata"). O volumo/numero/pagini `17(1):1-16` na sas dikhle pe e pagini so šaj putrdem, vaś kava ačhol na sigurimo.
- **Ćhivdo** (phari praktika, na e inforenergetica korkori): Memorial Sloan Kettering Cancer Center, "BioResonance Therapy" (e pagina neve kerdi 25 feb 2021): "E bioresonanca sastyarimata si ando pe na-dokazime teorii." E pagina sas putrdi thaj o content genimo; ela dikhel e bioresonanca, savi si phari, numa na isto sar so sikavel o kurso.
- Pal e inforenergetica sar kodoj: ači na arakhlo ni meta-analiza, ni sistematiko dikhipe, ni kontrolimo probe; markime "izvoro te pherdol".

## Istoria / Changelog

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: touch targeti thaj minimalo marimea e textoski. Touch targeti/text rodime ande aplikacia.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 e 600.000 iteraciensa, aparipe anti-clickjacking.

### 1.2.2 — 2026-10-22
- E nativne browserosko confirm()/prompt() kutiji nakhle ande peskere dialogi, sikavde ande 8 čhiba (thovipe e djurnalosko); text sar kamlo 12 px pe mobilo.

### 1.1.0 — 2026-10-14
- Backup thaj etiketirimos e datengo (fff-kit).

### 12 oktombro 2026 — versia 1.0.0
- 1.0.0 — 2026-10-12: e versia thaj e data e applesko nevipeske sikavel pes ande aplikacia

### 11 oktombro 2026 (rev. 3)
- E navigacia maškar e sekciji sikavel pes ande adresa (`#id`): direktno linkuri, e butoni "Pale"/"Angle" keren buti, jekh hash na-valido vai na-džanlo ledžal ando Kher. Naj ćhivdo khanči rakhipe. CSP: o hash neve kalkulime.

### 11 oktombro 2026 (rev. 2)
- Djurnalo: opcionalo (opt-in) lokalo rakhipe thaj dikhipnaskero lilorro kana nikljol e pagina le text so naj rakhlo; e statusosko than phenel pes katar e ekrano-genipnaskere programi (`role="status"`).
- O buton "Aa" vaś e marimea e textoski (100/115/130%); e opral e bar na nakhel e phuvipe pe 360 px.
- O dikhipnaskero lilorro pal e na-existimos e naukakere dokazimaski ačhol bi nevipe.

### 11 oktombro 2026
- Personalo djurnalo: tel o than e textoski sikavel pes akana permanento o numero e semnengo thaj kaj o text na rakhel pes korkoro (maj angle o than e statusosko ačhelas chuče dži kaj jekh akcia).
- Accessibilitate: e opral e bar si `<header>`; axe-core phenel 0 violaciji pe 1280 thaj 360 px.
- CSP: `script-src` xasnarel jekh hash SHA-256 ando than e `'unsafe-inline'` (e aplikacia naj inline handleri).
- O dikhipnaskero lilorro pal e na-existimos e naukakere dokazimaski ačhol bi nevipe.

## Licenca

MIT — dikh o file LICENSE.

## Autoro

Alexio — Alexandru-Ionuț Chiuța, kontakto: alexio@trom.tf

## Sumaro

Inforenergetica si jekh kurso ande jekh file, offline, pe rumunikani čhib, pal "inforenergetica", jekh na-konvencionalo praktika bi naukaki dokazimos (e naukakiri komuniteta dikhel la sar pseudonauka). Si ande leste 13 grada vaś jekh opralutni nivela, SWOT/TOWS analiza, glosaro, jekh kviz thaj jekh "kalibrimaski" xelipe pe intamplarea so khanči na masurinel. Jekh permanento dikhipnaskero lilorro phenel kaj naj sastyarde sfato. Bi rakhipe, bi avrutne mangimata, bi telemetria.
