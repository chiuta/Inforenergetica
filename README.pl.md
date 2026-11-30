# Inforenergetica — kurs interaktywny

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna; studium opisowe (bez twierdzeń terapeutycznych) · **Offline:** całkowicie (bez żądań sieciowych)

Języki interfejsu: **rumuński, angielski, francuski, włoski, hiszpański, portugalski (PT), niemiecki, węgierski**

Kurs edukacyjny offline w jednym pliku HTML o inforenergetyce (13 stopni plus poziom IOS), z analizą SWOT/TOWS, słowniczkiem i samooceną.

**Aplikacja online:** https://chiuta.github.io/Inforenergetica/

![Zrzut ekranu](screenshot.en.png)

## Zastrzeżenie

Inforenergetyka jest praktyką niekonwencjonalną **bez naukowego potwierdzenia**: opisane mechanizmy nie zostały potwierdzone w badaniach kontrolowanych, a społeczność naukowa uważa ją za pseudonaukę. Aplikacja opisuje pewną tradycję w celach edukacyjnych i kulturowych. **Nie jest poradą medyczną, diagnozą ani leczeniem** i nie zastępuje lekarza. Nie odkładaj ani nie przerywaj przepisanego leczenia. To samo ostrzeżenie jest stale wyświetlane w aplikacji, w każdej sekcji.

## Czym jest

Opracowanie edukacyjne w języku rumuńskim, zorganizowane w 13 kolejnych stopni i „najwyższy” poziom IOS, które odzwierciedla strukturę wyspecjalizowanej szkoły w Rumunii (atrybucja historyczna przedstawiona w aplikacji, tu niezależnie niezweryfikowana). Aplikacja stwierdza, że nie stanowi oficjalnego materiału żadnej szkoły.

## Funkcje

Zweryfikowane w kodzie i w przeglądarce:
- Nawigacja po sekcjach: Strona główna, Historia i kontekst, Analiza SWOT / TOWS, Pojęcia podstawowe, Stopnie I–XIII, IOS, Dziennik osobisty, Test kalibracyjny, Słowniczek, Samoocena, Zasoby.
- Analiza SWOT i macierz TOWS dziedziny (8 kart: 4 strategie SWOT + 4 strategie TOWS).
- Test kalibracyjny: cztery pozycje, z których w każdej rundzie losowo wybierana jest jedna (generator `crypto.getRandomValues`, z zapasowym `Math.random`); pokazuje rundy, trafienia i odchylenie standardowe oczekiwane z przypadku. Nie mierzy żadnej energii ani zdolności.
- Bezpośrednie linki do sekcji (`#grad-3`, `#swot` itd.) i działające przyciski przeglądarki „Wstecz”/„Dalej” między sekcjami; adres nie zawiera danych osobowych i nic nie jest zapisywane.
- Wyszukiwanie w całym kursie i słowniczku, z pominięciem znaków diakrytycznych.
- Samoocena z 12 pytaniami.
- Dziennik osobisty (pobieranie .txt, kopiowanie do schowka, czyszczenie); opcjonalnie pole „Zachowaj dziennik w tej przeglądarce” (domyślnie wyłączone); ostrzeżenie przy opuszczaniu strony, jeśli jest tekst, który nie został ani pobrany, ani zachowany.
- Rozmiar tekstu: przycisk „Aa” na górnym pasku przełącza cyklicznie 100% / 115% / 130%.
- Motyw jasny/ciemny, czytanie na głos (synteza mowy przeglądarki), utrzymywanie włączonego ekranu (Wake Lock), pełny ekran, drukowanie / eksport całego kursu do PDF.

## Instrukcja użytkownika

1. Otwórz stronę i przeczytaj ostrzeżenie u góry.
2. Wybierz sekcję z menu po lewej stronie (na telefonie: przycisk ☰; Escape zamyka menu).
3. Przejdź przez stopnie po kolei lub wyszukaj termin w „Szukaj w całym kursie”.
4. W „Teście kalibracyjnym” naciśnij jedną pozycję; wynik jest czysto statystyczny, w dłuższej perspektywie ~25%.
5. W „Dzienniku osobistym” zapisz notatki i przed zamknięciem strony naciśnij „Pobierz dziennik”.
6. „Samoocena” sprawdza tylko twoje zrozumienie materiału kursu.
7. Przycisk drukarki otwiera okno drukowania całego kursu.

## Prywatność i sieć

- Przechowywanie: domyślnie aplikacja niczego nie przechowuje (ani `sessionStorage`, IndexedDB, ani ciasteczek). Jedynym wyjątkiem jest opcja „Zachowaj dziennik w tej przeglądarce”, którą włączasz samodzielnie: tekst dziennika jest wtedy zapisywany w `localStorage` (klucze `inforenergetica-jurnal` i `inforenergetica-jurnal-pastrat`), tylko na tym urządzeniu; wyłączenie opcji lub „Wyczyść” go usuwa. Jeśli opcja jest wyłączona, dziennik i postępy giną przy zamknięciu/przeładowaniu, a dziennik zostaje zachowany tylko wtedy, gdy go pobierzesz. Rozmiar tekstu nie jest zapamiętywany.
- Sieć: w kodzie nie znalazłem żadnego `fetch`, skryptu, czcionki, obrazu ani zewnętrznego linku; nie ma zewnętrznych hostów. CSP strony blokuje każde zewnętrzne połączenie.
- Uprawnienia: aplikacja nie żąda żadnych. Opcjonalnie, po naciśnięciu przycisków: synteza mowy, Wake Lock, pełny ekran, schowek, wibracje (na urządzeniach, które je mają), natywne udostępnianie (przycisk „Udostępnij wynik”, tylko jeśli przeglądarka je oferuje).
- Zero telemetrii, bez konta.

## Ograniczenia i ostrzeżenia

- Treść przedstawia twierdzenia tradycji tak, jak ona je formułuje; nie są one naukowo udowodnione.
- „Moc inforenergetyczna”, „diagnoza” i „teleokreślanie” nie są pomiarami fizycznymi.
- Odniesienia historyczne do osób i organizacji w sekcji „Historia i kontekst” pochodzą z tekstu i nie zostały niezależnie zweryfikowane.
- Postęp („X / 14 stopni”) pokazuje tylko sekcje otwarte w bieżącej sesji.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie potrzebuje ani internetu, ani serwera.

## Panel dowodów: źródła (2026-10-27)

Notatka **„Co mówią dowody”** znajduje się teraz pod stałym zastrzeżeniem: nie znaleziono opublikowanych metaanaliz, przeglądów systematycznych ani badań kontrolowanych dotyczących inforenergetyki jako takiej („źródło do uzupełnienia”); pokrewne praktyki „biopola” są cytowane za Jain & Mills, *Int J Behav Med* 2010;17(1):1-16. Żadnego twierdzenia terapeutycznego.

### Weryfikacja źródeł (2026-10-27, 2.0.2)

- **Jain & Mills, Int J Behav Med 2010**: tytuł i DOI 10.1007/s12529-009-9062-4 potwierdzone (rekord eScholarship; streszczenie: mocne dowody na zmniejszenie bólu w populacjach z bólem, umiarkowane w niektórych grupach, niejednoznaczne gdzie indziej, „potrzeba dalszych wysokiej jakości badań”). Tom/numer/strony `17(1):1-16` nie były widoczne na stronach, które mogłem otworzyć, więc pozostają niepotwierdzone.
- **Dodano** (praktyka pokrewna, nie sama inforenergetyka): Memorial Sloan Kettering Cancer Center, „BioResonance Therapy” (strona zaktualizowana 25 lutego 2021): „Terapie biorezonansowe opierają się na niepotwierdzonych teoriach.” Strona została otwarta, a jej treść przeczytana; dotyczy biorezonansu, który jest pokrewny, ale nie identyczny z tym, czego naucza kurs.
- Dla inforenergetyki jako takiej: nadal nie znaleziono metaanalizy, przeglądu systematycznego ani badania kontrolowanego; oznaczone jako „źródło do uzupełnienia”.

## Historia / Dziennik zmian

### 1.2.4 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu. Cele dotykowe/tekst poprawione w aplikacji.

### 1.2.3 — 2026-10-22

fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.2 — 2026-10-22
- Natywne okna przeglądarki confirm()/prompt() zastąpione własnymi oknami dialogowymi przetłumaczonymi na 8 języków (czyszczenie dziennika); tekst co najmniej 12 px na telefonie.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i etykietowanie danych (fff-kit).

### 12 października 2026 — wersja 1.0.0
- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji

### 11 października 2026 (rew. 3)
- Nawigacja między sekcjami jest odzwierciedlona w adresie (`#id`): bezpośrednie linki, działający przycisk „Wstecz”/„Dalej”, nieprawidłowy lub nieznany hash prowadzi na stronę główną. Nie dodaje się żadnego przechowywania. CSP: hash przeliczony ponownie.

### 11 października 2026 (rew. 2)
- Dziennik: opcjonalne (opt-in) lokalne przechowywanie i ostrzeżenie przy opuszczaniu strony z niezapisanym tekstem; pole statusu jest odczytywane przez czytniki ekranu (`role="status"`).
- Przycisk „Aa” rozmiaru tekstu (100/115/130%); górny pasek nie przekracza szerokości przy 360 px.
- Ostrzeżenie o braku naukowego potwierdzenia pozostaje bez zmian.

### 11 października 2026
- Dziennik osobisty: pod polem tekstowym stale wyświetlane są teraz liczba znaków i informacja, że tekst nie jest zapisywany automatycznie (wcześniej pole statusu pozostawało puste do czasu jakiejś akcji).
- Dostępność: górny pasek jest elementem `<header>`; axe-core zgłasza 0 naruszeń przy 1280 i 360 px.
- CSP: `script-src` używa hasha SHA-256 zamiast `'unsafe-inline'` (aplikacja nie ma inline'owych obsługi zdarzeń).
- Ostrzeżenie o braku naukowego potwierdzenia pozostaje bez zmian.

## Licencja

MIT — zobacz plik LICENSE.

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

Inforenergetica to kurs edukacyjny w języku rumuńskim, w jednym pliku i offline, o „inforenergetyce”, praktyce niekonwencjonalnej bez naukowego potwierdzenia (uważanej przez społeczność naukową za pseudonaukę). Obejmuje 13 stopni plus najwyższy poziom, analizę SWOT/TOWS, słowniczek, quiz i oparty na przypadku test „kalibracji”, który niczego nie mierzy. Stałe zastrzeżenie stwierdza, że nie jest to porada medyczna. Bez przechowywania, bez zewnętrznych żądań, bez telemetrii.
