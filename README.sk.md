# Inforenergetica — interaktívny kurz

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná; opisná štúdia (bez terapeutických tvrdení) · **Offline:** úplne (bez sieťových požiadaviek)

Jazyky rozhrania: **rumunčina, angličtina, francúzština, taliančina, španielčina, portugalčina (PT), nemčina, maďarčina**

Offline vzdelávací kurz v jedinom súbore HTML o inforenergetike (13 stupňov plus úroveň IOS) s analýzou SWOT/TOWS, slovníkom pojmov a sebahodnotením.

**Živá aplikácia:** https://chiuta.github.io/Inforenergetica/

![Snímka obrazovky](screenshot.en.png)

## Upozornenie

Inforenergetika je nekonvenčná prax **bez vedeckého overenia**: opísané mechanizmy neboli potvrdené kontrolovanými štúdiami a vedecká obec ju považuje za pseudovedu. Aplikácia opisuje jednu tradíciu na vzdelávacie a kultúrne účely. **Nie je to lekárska rada, diagnóza ani liečba** a nenahrádza lekára. Neodkladajte ani neprerušujte predpísanú liečbu. Rovnaké upozornenie je v aplikácii trvalo zobrazené v každej sekcii.

## Čo to je

Vzdelávacia syntéza v rumunčine, štruktúrovaná do 13 po sebe nasledujúcich stupňov a „najvyššej“ úrovne IOS, ktorá sleduje štruktúru špecializovanej školy v Rumunsku (historické pripísanie prezentované v aplikácii, tu nezávisle neoverené). Aplikácia uvádza, že nepredstavuje oficiálny materiál žiadnej školy.

## Funkcie

Overené v kóde a v prehliadači:
- Navigácia po sekciách: Úvod, História a kontext, Analýza SWOT / TOWS, Základné pojmy, Stupne I–XIII, IOS, Osobný denník, Kalibračný test, Slovník, Sebahodnotenie, Zdroje.
- Analýza SWOT a matica TOWS oblasti (8 kariet: 4 stratégie SWOT + 4 stratégie TOWS).
- Kalibračný test: štyri pozície, z ktorých sa v každom kole náhodne vyberie jedna (generátor `crypto.getRandomValues` so záložným `Math.random`); zobrazuje kolá, zásahy a štandardnú odchýlku očakávanú náhodou. Nemeria žiadnu energiu ani schopnosť.
- Priame odkazy na sekcie (`#grad-3`, `#swot` atď.) a funkčné tlačidlá prehliadača „Späť“/„Vpred“ medzi sekciami; adresa neobsahuje osobné údaje a nič sa neukladá.
- Vyhľadávanie v celom kurze a v slovníku bez ohľadu na diakritiku.
- Sebahodnotenie s 12 otázkami.
- Osobný denník (stiahnutie .txt, kopírovanie do schránky, vymazanie); voliteľne políčko „Uchovať denník v tomto prehliadači“ (predvolene vypnuté); upozornenie pri opúšťaní stránky, ak existuje text, ktorý nebol ani stiahnutý, ani uchovaný.
- Veľkosť textu: tlačidlo „Aa“ v hornej lište cyklicky prepína 100 % / 115 % / 130 %.
- Svetlá/tmavá téma, čítanie nahlas (syntéza reči prehliadača), udržiavanie obrazovky zapnutej (Wake Lock), celá obrazovka, tlač / export celého kurzu do PDF.

## Používateľská príručka

1. Otvorte stránku a prečítajte si upozornenie navrchu.
2. Vyberte sekciu z ľavého menu (na mobile: tlačidlo ☰; Escape ho zatvorí).
3. Prejdite stupne po poradí alebo vyhľadajte pojem v „Hľadať v celom kurze“.
4. V „Kalibračnom teste“ stlačte jednu pozíciu; výsledok je čisto štatistický, z dlhodobého hľadiska ~25 %.
5. V „Osobnom denníku“ si zapíšte poznámky a pred zatvorením stránky stlačte „Stiahnuť denník“.
6. „Sebahodnotenie“ overuje iba vaše porozumenie látke kurzu.
7. Tlačidlo tlačiarne otvorí dialóg tlače celého kurzu.

## Súkromie a sieť

- Ukladanie: aplikácia predvolene neukladá nič (ani `sessionStorage`, IndexedDB, ani súbory cookie). Jedinou výnimkou je možnosť „Uchovať denník v tomto prehliadači“, ktorú zapnete sami: text denníka sa potom uloží do `localStorage` (kľúče `inforenergetica-jurnal` a `inforenergetica-jurnal-pastrat`), iba na tomto zariadení; vypnutie možnosti alebo „Vymazať“ ho odstráni. Ak je možnosť vypnutá, denník a pokrok sa pri zatvorení/opätovnom načítaní stratia a denník sa zachová iba vtedy, ak ho stiahnete. Veľkosť textu sa nepamätá.
- Sieť: v kóde som nenašiel žiadny `fetch`, skript, písmo, obrázok ani externý odkaz; neexistujú žiadne externé hostitelia. CSP stránky blokuje akékoľvek externé pripojenie.
- Oprávnenia: aplikácia nežiada žiadne. Voliteľne, keď stlačíte tlačidlá: syntéza reči, Wake Lock, celá obrazovka, schránka, vibrácie (na zariadeniach, ktoré ich majú), natívne zdieľanie (tlačidlo „Zdieľať výsledok“, iba ak ho prehliadač ponúka).
- Nulová telemetria, žiadny účet.

## Limity a upozornenia

- Obsah prezentuje tvrdenia tradície tak, ako ich formuluje; nie sú vedecky dokázané.
- „Inforenergetická sila“, „diagnóza“ a „teleurčenie“ nie sú fyzikálne merania.
- Historické odkazy na osoby a organizácie v sekcii „História a kontext“ pochádzajú z textu a neboli nezávisle overené.
- Pokrok („X / 14 stupňov“) ukazuje iba sekcie otvorené v aktuálnej relácii.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; nepotrebuje ani internet, ani server.

## Panel dôkazov: zdroje (2026-10-27)

Poznámka **„Čo hovoria dôkazy“** je teraz pod trvalým upozornením: pre inforenergetiku ako takú neboli nájdené žiadne publikované metaanalýzy, systematické prehľady ani kontrolované štúdie („zdroj treba doplniť“); súvisiace praktiky „biopoľa“ sú citované cez Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Žiadne terapeutické tvrdenie.

### Kontrola zdrojov (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: názov a DOI 10.1007/s12529-009-9062-4 potvrdené (záznam eScholarship; abstrakt: silné dôkazy o znížení bolesti v populáciách s bolesťou, stredné v niektorých skupinách, nejednoznačné inde, „potreba ďalších vysokokvalitných štúdií“). Ročník/číslo/strany `17(1):1-16` neboli viditeľné na stránkach, ktoré som mohol otvoriť, preto zostávajú nepotvrdené.
- **Pridané** (súvisiaca prax, nie samotná inforenergetika): Memorial Sloan Kettering Cancer Center, „BioResonance Therapy“ (stránka aktualizovaná 25. februára 2021): „Biorezonančné terapie sú založené na nepreukázaných teóriách.“ Stránka bola otvorená a jej obsah prečítaný; týka sa biorezonancie, ktorá je príbuzná, ale nie totožná s tým, čo kurz učí.
- Pre inforenergetiku ako takú: stále nebola nájdená žiadna metaanalýza, systematický prehľad ani kontrolovaná štúdia; označené ako „zdroj treba doplniť“.

## História / Zoznam zmien

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu. Dotykové plochy/text opravené v aplikácii.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 so 600 000 iteráciami, ochrana proti clickjackingu.

### 1.2.2 — 2026-10-22
- Natívne okná prehliadača confirm()/prompt() nahradené vlastnými dialógmi preloženými do 8 jazykov (vymazanie denníka); text s veľkosťou aspoň 12 px na mobile.

### 1.1.0 — 2026-10-14
- Záloha a označovanie údajov (fff-kit).

### 12. október 2026 — verzia 1.0.0
- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. október 2026 (rev. 3)
- Navigácia medzi sekciami sa odráža v adrese (`#id`): priame odkazy, funkčné tlačidlo „Späť“/„Vpred“, neplatný alebo neznámy hash vedie na Úvod. Nepridáva sa žiadne ukladanie. CSP: hash prepočítaný.

### 11. október 2026 (rev. 2)
- Denník: voliteľné (opt-in) lokálne ukladanie a upozornenie pri opúšťaní stránky s neuloženým textom; stavové pole oznamujú čítačky obrazovky (`role="status"`).
- Tlačidlo „Aa“ pre veľkosť textu (100/115/130 %); horná lišta nepresahuje šírku pri 360 px.
- Upozornenie na absenciu vedeckého overenia zostáva nezmenené.

### 11. október 2026
- Osobný denník: pod textovým poľom sa teraz trvalo zobrazuje počet znakov a skutočnosť, že text sa neukladá automaticky (predtým zostávalo stavové pole prázdne až do nejakej akcie).
- Prístupnosť: horná lišta je `<header>`; axe-core hlási 0 porušení pri 1280 a 360 px.
- CSP: `script-src` používa hash SHA-256 namiesto `'unsafe-inline'` (aplikácia nemá inline obslužné rutiny).
- Upozornenie na absenciu vedeckého overenia zostáva nezmenené.

## Licencia

MIT — pozri súbor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

Inforenergetica je vzdelávací kurz v rumunčine, v jedinom súbore a offline, o „inforenergetike“, nekonvenčnej praxi bez vedeckého overenia (ktorú vedecká obec považuje za pseudovedu). Zahŕňa 13 stupňov plus najvyššiu úroveň, analýzu SWOT/TOWS, slovník, kvíz a hru „kalibrácie“ založenú na náhode, ktorá nič nemeria. Trvalé upozornenie uvádza, že nejde o lekársku radu. Žiadne ukladanie, žiadne externé požiadavky, žiadna telemetria.
