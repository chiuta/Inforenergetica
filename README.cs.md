# Inforenergetica — interaktivní kurz

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Poslední aktualizace:** 2026-11-22

**Stav:** stabilní; popisná studie (bez terapeutických tvrzení) · **Offline:** úplně (bez síťových požadavků)

Jazyky rozhraní: **rumunština, angličtina, francouzština, italština, španělština, portugalština (PT), němčina, maďarština**

Offline vzdělávací kurz v jediném souboru HTML o inforenergetice (13 stupňů plus úroveň IOS) s analýzou SWOT/TOWS, slovníčkem pojmů a sebehodnocením.

**Živá aplikace:** https://chiuta.github.io/Inforenergetica/

![Snímek obrazovky](screenshot.en.png)

## Upozornění

Inforenergetika je nekonvenční praxe **bez vědeckého ověření**: popsané mechanismy nebyly potvrzeny kontrolovanými studiemi a vědecká obec ji považuje za pseudovědu. Aplikace popisuje jednu tradici pro vzdělávací a kulturní účely. **Není to lékařská rada, diagnóza ani léčba** a nenahrazuje lékaře. Neodkládejte ani nepřerušujte předepsanou léčbu. Stejné upozornění je v aplikaci trvale zobrazeno v každé sekci.

## Co to je

Vzdělávací syntéza v rumunštině, strukturovaná do 13 po sobě jdoucích stupňů a „nejvyšší“ úrovně IOS, která sleduje strukturu specializované školy v Rumunsku (historické přisouzení uvedené v aplikaci, zde nezávisle neověřené). Aplikace uvádí, že nepředstavuje oficiální materiál žádné školy.

## Funkce

Ověřeno v kódu a v prohlížeči:
- Navigace po sekcích: Úvod, Historie a kontext, Analýza SWOT / TOWS, Základní pojmy, Stupně I–XIII, IOS, Osobní deník, Kalibrační test, Slovníček, Sebehodnocení, Zdroje.
- Analýza SWOT a matice TOWS oboru (8 karet: 4 strategie SWOT + 4 strategie TOWS).
- Kalibrační test: čtyři pozice, z nichž se v každém kole náhodně vybere jedna (generátor `crypto.getRandomValues` se záložním `Math.random`); zobrazuje kola, zásahy a směrodatnou odchylku očekávanou náhodou. Neměří žádnou energii ani schopnost.
- Přímé odkazy na sekce (`#grad-3`, `#swot` atd.) a funkční tlačítka prohlížeče „Zpět“/„Vpřed“ mezi sekcemi; adresa neobsahuje osobní údaje a nic se neukládá.
- Vyhledávání v celém kurzu a ve slovníčku bez ohledu na diakritiku.
- Sebehodnocení s 12 otázkami.
- Osobní deník (stažení .txt, kopírování do schránky, vymazání); volitelně zaškrtávací políčko „Ponechat deník v tomto prohlížeči“ (ve výchozím stavu vypnuto); upozornění při opuštění stránky, pokud existuje text, který nebyl ani stažen, ani ponechán.
- Velikost textu: tlačítko „Aa“ v horní liště cyklicky přepíná 100 % / 115 % / 130 %.
- Světlé/tmavé téma, předčítání (syntéza řeči prohlížeče), udržení obrazovky zapnuté (Wake Lock), celá obrazovka, tisk / export celého kurzu do PDF.

## Uživatelská příručka

1. Otevřete stránku a přečtěte si upozornění nahoře.
2. Vyberte sekci z levé nabídky (na mobilu: tlačítko ☰; Escape ji zavře).
3. Projděte stupně popořadě nebo vyhledejte pojem v „Hledat v celém kurzu“.
4. V „Kalibračním testu“ stiskněte jednu pozici; výsledek je čistě statistický, z dlouhodobého hlediska ~25 %.
5. V „Osobním deníku“ si zapište poznámky a před zavřením stránky stiskněte „Stáhnout deník“.
6. „Sebehodnocení“ ověřuje pouze vaše porozumění látce kurzu.
7. Tlačítko tiskárny otevře dialog tisku celého kurzu.

## Soukromí a síť

- Ukládání: ve výchozím stavu aplikace neukládá nic (ani `sessionStorage`, IndexedDB nebo cookies). Jedinou výjimkou je volba „Ponechat deník v tomto prohlížeči“, kterou zapnete sami: text deníku se pak uloží do `localStorage` (klíče `inforenergetica-jurnal` a `inforenergetica-jurnal-pastrat`), pouze na tomto zařízení; vypnutí volby nebo „Vymazat“ jej smaže. Pokud je volba vypnutá, deník a postup se při zavření/opětovném načtení ztratí a deník se zachová jen tehdy, když jej stáhnete. Velikost textu se nepamatuje.
- Síť: v kódu jsem nenašel žádný `fetch`, skript, písmo, obrázek ani externí odkaz; neexistují žádné externí hostitelské servery. CSP stránky blokuje jakékoli externí připojení.
- Oprávnění: aplikace nežádá žádná. Volitelně, když stisknete tlačítka: syntéza řeči, Wake Lock, celá obrazovka, schránka, vibrace (na zařízeních, která ji mají), nativní sdílení (tlačítko „Sdílet výsledek“, pouze pokud je prohlížeč nabízí).
- Nulová telemetrie, žádný účet.

## Omezení a upozornění

- Obsah prezentuje tvrzení tradice tak, jak je sama formuluje; nejsou vědecky prokázána.
- „Inforenergetická síla“, „diagnóza“ a „teleurčení“ nejsou fyzikální měření.
- Historické odkazy na osoby a organizace v sekci „Historie a kontext“ pocházejí z textu a nebyly nezávisle ověřeny.
- Postup („X / 14 stupňů“) ukazuje pouze sekce otevřené v aktuální relaci.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; nepotřebuje ani internet, ani server.

## Panel důkazů: zdroje (2026-10-27)

Poznámka **„Co říkají důkazy“** je nyní pod trvalým upozorněním: pro inforenergetiku jako takovou nebyly nalezeny žádné publikované metaanalýzy, systematické přehledy ani kontrolované studie („zdroj je třeba doplnit“); související praktiky „biopole“ jsou citovány prostřednictvím Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Žádné terapeutické tvrzení.

### Kontrola zdrojů (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: název a DOI 10.1007/s12529-009-9062-4 potvrzeny (záznam eScholarship; abstrakt: silné důkazy pro snížení bolesti v populacích s bolestí, střední u některých skupin, nejednoznačné jinde, „potřeba dalších kvalitních studií“). Ročník/číslo/strany `17(1):1-16` nebyly viditelné na stránkách, které se mi podařilo otevřít, proto zůstávají nepotvrzeny.
- **Přidáno** (související praxe, nikoli samotná inforenergetika): Memorial Sloan Kettering Cancer Center, „BioResonance Therapy“ (stránka aktualizována 25. února 2021): „Biorezonanční terapie jsou založeny na nepodložených teoriích.“ Stránka byla otevřena a její obsah přečten; týká se biorezonance, která je příbuzná, ale není totožná s tím, co kurz učí.
- Pro inforenergetiku jako takovou: stále nebyla nalezena metaanalýza, systematický přehled ani kontrolovaná studie; označeno jako „zdroj je třeba doplnit“.

## Historie / Seznam změn

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: dotykové plochy a minimální velikost textu. Dotykové plochy/text opraveny v aplikaci.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 se 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.2 — 2026-10-22
- Nativní okna prohlížeče confirm()/prompt() nahrazena vlastními dialogy přeloženými do 8 jazyků (vymazání deníku); text o velikosti alespoň 12 px na mobilu.

### 1.1.0 — 2026-10-14
- Záloha a označování dat (fff-kit).

### 12. října 2026 — verze 1.0.0
- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci

### 11. října 2026 (rev. 3)
- Navigace mezi sekcemi se promítá do adresy (`#id`): přímé odkazy, funkční tlačítko „Zpět“/„Vpřed“, neplatný nebo neznámý hash vede na Úvod. Nepřidává se žádné ukládání. CSP: hash přepočítán.

### 11. října 2026 (rev. 2)
- Deník: volitelné (opt-in) lokální ukládání a upozornění při opuštění stránky s neuloženým textem; stavové pole oznamují čtečky obrazovky (`role="status"`).
- Tlačítko „Aa“ pro velikost textu (100/115/130 %); horní lišta nepřesahuje šířku při 360 px.
- Upozornění na absenci vědeckého ověření zůstává beze změny.

### 11. října 2026
- Osobní deník: pod textovým polem se nyní trvale zobrazuje počet znaků a skutečnost, že text se neukládá automaticky (dříve zůstávalo stavové pole prázdné až do nějaké akce).
- Přístupnost: horní lišta je `<header>`; axe-core hlásí 0 porušení při 1280 a 360 px.
- CSP: `script-src` používá hash SHA-256 místo `'unsafe-inline'` (aplikace nemá inline obslužné rutiny).
- Upozornění na absenci vědeckého ověření zůstává beze změny.

## Licence

MIT — viz soubor LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

Inforenergetica je vzdělávací kurz v rumunštině, v jediném souboru a offline, o „inforenergetice“, nekonvenční praxi bez vědeckého ověření (vědeckou obcí považované za pseudovědu). Zahrnuje 13 stupňů plus nejvyšší úroveň, analýzu SWOT/TOWS, slovníček, kvíz a hru „kalibrace“ založenou na náhodě, která nic neměří. Trvalé upozornění uvádí, že nejde o lékařskou radu. Žádné ukládání, žádné externí požadavky, žádná telemetrie.
