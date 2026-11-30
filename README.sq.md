# Inforenergetica — kurs interaktiv

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësimi i fundit:** 2026-11-22

**Statusi:** i qëndrueshëm; studim përshkrues (pa pretendime terapeutike) · **Jashtë linje:** i plotë (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një kurs arsimor jashtë linje, në një skedar të vetëm HTML, mbi inforenergjetikën (13 gradë plus niveli IOS), me analizë SWOT/TOWS, fjalor shpjegues dhe vetëvlerësim.

**Aplikacioni në linjë:** https://chiuta.github.io/Inforenergetica/

![Pamje ekrani](screenshot.en.png)

## Mohim përgjegjësie

Inforenergjetika është një praktikë jokonvencionale **pa vlerësim shkencor**: mekanizmat e përshkruar nuk janë konfirmuar nga studime të kontrolluara dhe komuniteti shkencor e konsideron pseudoshkencë. Aplikacioni përshkruan një traditë, për qëllime arsimore dhe kulturore. **Nuk është këshillë mjekësore, diagnozë apo trajtim** dhe nuk zëvendëson mjekun. Mos e shtyni dhe mos e ndërprisni një trajtim të përshkruar. I njëjti paralajmërim shfaqet përgjithmonë në aplikacion, në çdo seksion.

## Çfarë është

Një sintezë arsimore në gjuhën rumune, e strukturuar në 13 gradë të njëpasnjëshme dhe në nivelin "suprem" IOS, që ndjek strukturën e një shkollë të specializuar në Rumani (atribuim historik i paraqitur në aplikacion, i pa verifikuar në mënyrë të pavarur këtu). Aplikacioni deklaron se nuk përfaqëson materialin zyrtar të asnjë shkolle.

## Veçoritë

Verifikuar në kod dhe në shfletues:
- Navigim sipas seksioneve: Ballina, Historia dhe konteksti, Analiza SWOT / TOWS, Konceptet themelore, Gradat I–XIII, IOS, Ditari personal, Testi i kalibrimit, Fjalori, Vetëvlerësimi, Burimet.
- Analiza SWOT e fushës dhe matrica TOWS (8 karta: 4 SWOT + 4 strategji TOWS).
- Testi i kalibrimit: katër pozicione, një i zgjedhur rastësisht në çdo raund (gjenerator `crypto.getRandomValues`, me rezervë `Math.random`); shfaq raundet, goditjet dhe devijimin standard të pritur rastësisht. Nuk mat asnjë energji apo aftësi.
- Lidhje të drejtpërdrejta me seksionet (`#grad-3`, `#swot`, etj.) dhe butona "Prapa"/"Para" të shfletuesit që funksionojnë mes seksioneve; adresa nuk përmban të dhëna personale dhe nuk ruhet asgjë.
- Kërkim në të gjithë kursin dhe në fjalor, duke shpërfillur diakritikët.
- Vetëvlerësim me 12 pyetje.
- Ditar personal (shkarkim .txt, kopjim në kujtesën e fragmenteve, pastrim); opsionalisht, një kuti zgjedhjeje "Mbaje ditarin në këtë shfletues" (e çaktivizuar si parazgjedhje); një paralajmërim kur largoheni nga faqja nëse ka tekst që nuk është shkarkuar as ruajtur.
- Madhësia e tekstit: butoni "Aa" në shiritin e sipërm kalon ciklikisht mes 100% / 115% / 130%.
- Temë e çelët/e errët, leximi me zë të lartë (sinteza e të folurit e shfletuesit), mbajtja e ekranit të ndezur (Wake Lock), ekran i plotë, printim / eksport PDF i të gjithë kursit.

## Udhëzues përdorimi

1. Hapni faqen dhe lexoni paralajmërimin në krye.
2. Zgjidhni një seksion nga menyja majtas (në celular: butoni ☰; Escape e mbyll).
3. Kaloni nëpër gradat sipas radhës ose kërkoni një term te "Kërko në të gjithë kursin".
4. Te "Testi i kalibrimit" shtypni një pozicion; rezultati është thjesht statistikor, ~25% në afat të gjatë.
5. Te "Ditari personal" shkruani shënimet tuaja dhe shtypni "Shkarko ditarin" para se të mbyllni faqen.
6. "Vetëvlerësimi" kontrollon vetëm të kuptuarit tuaj të materialit të kursit.
7. Butoni i printerit hap dialogun e printimit për të gjithë kursin.

## Privatësia dhe rrjeti

- Ruajtja: si parazgjedhje aplikacioni nuk ruan asgjë (as `sessionStorage`, IndexedDB apo cookies). I vetmi përjashtim është opsioni "Mbaje ditarin në këtë shfletues", që e aktivizoni vetë: teksti i ditarit ruhet atëherë në `localStorage` (çelësat `inforenergetica-jurnal` dhe `inforenergetica-jurnal-pastrat`), vetëm në këtë pajisje; heqja e zgjedhjes ose "Pastro" e fshin. Nëse opsioni është i çaktivizuar, ditari dhe progresi humbin me mbylljen/rifreskimin, dhe ditari ruhet vetëm nëse e shkarkoni. Madhësia e tekstit nuk mbahet mend.
- Rrjeti: në kod nuk gjeta asnjë `fetch`, skript, shkronjë, imazh apo lidhje të jashtme; nuk ka hoste të jashtëm. CSP-ja e faqes bllokon çdo lidhje të jashtme.
- Leje: aplikacioni nuk kërkon asnjë. Opsionalisht, kur shtypni butonat: sinteza e të folurit, Wake Lock, ekrani i plotë, kujtesa e fragmenteve, dridhja (në pajisjet që e kanë), ndarja native ("Ndaje rezultatin", vetëm nëse shfletuesi e ofron).
- Zero telemetri, pa llogari.

## Kufizime dhe paralajmërime

- Përmbajtja paraqet pretendimet e traditës ashtu siç i formulon ajo; ato nuk janë provuar shkencërisht.
- "Fuqia inforenergjetike", "diagnoza" dhe "teledeterminimi" nuk janë matje fizike.
- Referencat historike për persona dhe organizata në seksionin "Historia dhe konteksti" vijnë nga teksti dhe nuk janë verifikuar në mënyrë të pavarur.
- Progresi ("X / 14 gradë") tregon vetëm seksionet e hapura në seancën aktuale.

## Ekzekutimi lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në një shfletues; nuk ka nevojë as për internet, as për server.

## Paneli i provave: burimet (2026-10-27)

Një shënim **"Çfarë thonë provat"** (çelësi `ev_html`, 8 gjuhë) gjendet tani nën mohimin e përhershëm të përgjegjësisë: nuk u gjetën meta-analiza, rishikime sistematike apo prova të kontrolluara të publikuara për inforenergjetikën si të tillë ("burim për t'u plotësuar"); praktikat e lidhura "biofushë" citohen përmes Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Asnjë pretendim terapeutik.

### Kontrolli i burimeve (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: titulli dhe DOI 10.1007/s12529-009-9062-4 u konfirmuan (regjistrimi eScholarship; abstrakti: prova të forta për zbutjen e dhimbjes te popullatat me dhimbje, të moderuara në disa grupe, të paqarta gjetkë, "nevoja për studime të mëtejshme me cilësi të lartë"). Vëllimi/numri/faqet `17(1):1-16` nuk u panë në faqet që munda t'i hap, ndaj mbeten të pakonfirmuara.
- **Shtuar** (praktikë e lidhur, jo vetë inforenergjetika): Memorial Sloan Kettering Cancer Center, "BioResonance Therapy" (faqja përditësuar më 25 shkurt 2021): "Bioresonance therapies are based on unproven theories." Faqja u hap dhe përmbajtja e saj u lexua; ajo trajton biorezonancën, që është e lidhur por jo e njëjtë me atë që mëson kursi.
- Për inforenergjetikën si të tillë: ende nuk u gjet meta-analizë, rishikim sistematik apo provë e kontrolluar; shënuar "burim për t'u plotësuar".

## Historiku / Regjistri i ndryshimeve

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: zona prekëse dhe madhësia minimale e tekstit. Zonat prekëse/teksti u korrigjuan në aplikacion.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 me 600.000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.2 — 2026-10-22
- Kutitë native confirm()/prompt() të shfletuesit u zëvendësuan me dialogë të vetët të përkthyer në 8 gjuhë (pastrimi i ditarit); tekst prej të paktën 12 px në celular.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 12 tetor 2026 — versioni 1.0.0
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (rev. 3)
- Navigimi mes seksioneve pasqyrohet në adresë (`#id`): lidhje të drejtpërdrejta, butona "Prapa"/"Para" që funksionojnë, një hash i pavlefshëm ose i panjohur çon te Ballina. Nuk shtohet asnjë ruajtje. CSP: hash-i u rillogarit.

### 11 tetor 2026 (rev. 2)
- Ditari: ruajtje lokale opsionale (opt-in) dhe një paralajmërim kur largoheni nga faqja me tekst të paruajtur; fusha e statusit shpallet nga lexuesit e ekranit (`role="status"`).
- Butoni "Aa" për madhësinë e tekstit (100/115/130%); shiriti i sipërm nuk e tejkalon gjerësinë në 360 px.
- Paralajmërimi për mungesën e vlerësimit shkencor mbetet i pandryshuar.

### 11 tetor 2026
- Ditari personal: nën fushën e tekstit shfaqen tani përgjithmonë numri i karaktereve dhe fakti që teksti nuk ruhet automatikisht (më parë fusha e statusit mbetej bosh deri në një veprim).
- Qasshmëria: shiriti i sipërm është `<header>`; axe-core raporton 0 shkelje në 1280 dhe 360 px.
- CSP: `script-src` përdor një hash SHA-256 në vend të `'unsafe-inline'` (aplikacioni nuk ka mbajtës inline).
- Paralajmërimi për mungesën e vlerësimit shkencor mbetet i pandryshuar.

## Licenca

MIT — shihni skedarin LICENSE.

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

Inforenergetica është një kurs arsimor në një skedar të vetëm, jashtë linje, në gjuhën rumune, mbi "inforenergjetikën", një praktikë jokonvencionale pa vlerësim shkencor (e konsideruar pseudoshkencë nga komuniteti shkencor). Përfshin 13 gradë plus një nivel të lartë, një analizë SWOT/TOWS, fjalor, një kuiz dhe një lojë "kalibrimi" të bazuar në rastësi që nuk mat asgjë. Një mohim i përhershëm përgjegjësie thotë se nuk është këshillë mjekësore. Pa ruajtje, pa kërkesa të jashtme, pa telemetri.
