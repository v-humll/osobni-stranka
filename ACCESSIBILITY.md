# Zpráva o přístupnosti

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 100 | 100 |
| WAVE (Errors a Contrast Errors) | 0 chyb kontrastu overeno axe core 1 problem s textem odkazu | 0 chyb a 0 chyb kontrastu overeno axe core a DevTools |
| Test klávesnicí | 7 prvku zamereno klavesou Tab funkcni skip link maly klikaci prostor odkazu | Vsech 7 interaktivnich prvku viditelne zamereno bez pasti funkcni skip link |

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| Nizky kontrast okraju tlacitek navigace a karet | Kontrola kontrastu v DevTools | `7b72330` | 1.4.11 |
| Mala klikaci plocha odkazu v kontaktu a navigaci pod 24px | Mereni rozmeru prvku v DevTools | `8e3edd8` | 2.5.8 |
| Nejasny text odkazu odkaz pro GitHub profil | Kontrola textu odkazu pri testu klavesnici | `f75404f` | 2.4.4 |

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Pozadi ztmavlo na tmave sedou text zesvetlal a posuvniky se prizpusobily | Ano |
| prefers-contrast: more | Cisty bily podklad cerny text tmave modre podtrzene odkazy a silnejsi okraje | Ano |
| prefers-reduced-motion: reduce | Plynule rolovani zmeneno na auto animace a prechody karet vypnuty | Ano |
| prefers-reduced-transparency: reduce | Karty maji plnou barvu pozadi bez rozostreni backdrop filter | Ano |
| forced-colors: active | Okraje karet tabulky i tlacitek pouzivaji systemove barvy a focus je viditelny | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Vsechny ctyri obrazky v index html maji vystizny atribut alt |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Na strance neni zadne audio ani video |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Na strance neni zadne predem nahrane video |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Na strance neni zadne predem nahrane video |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Na strance neni zadny zivy prenos |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Na strance neni zadne predem nahrane video |
| 1.3.1 | Info and Relationships | A | Splněno | Pouzity semanticke prvky header nav main section article footer a tabulka s caption a scope |
| 1.3.2 | Meaningful Sequence | A | Splněno | Poradi prvku v HTML odpovida logickemu poradi cteni od zahlavi po paticku |
| 1.3.3 | Sensory Characteristics | A | Splněno | Pokyny a odkazy nespolehaji na tvar polohu ani barvu |
| 1.3.4 | Orientation | AA | Splněno | Stranka funguje na vysku i na sirku bez omezeni orientace |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Na strance neni zadny formular se vstupnimi poli |
| 1.4.1 | Use of Color | A | Splněno | Odkazy jsou podtrzene a navigacni prvky maji okraje nejen rozdilnou barvu |
| 1.4.2 | Audio Control | A | Nevztahuje se | Na strance nehraje zadny automaticky zvuk |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text i odkazy maji ve svetlem i tmavem rezimu kontrast presahujici pomer 4 ku 5 |
| 1.4.4 | Resize Text | AA | Splněno | Pismo i mezery jsou v jednotkach rem a pri zvetseni na 200 procent se nic neztrati |
| 1.4.5 | Images of Text | AA | Splněno | Obrazky neobsahuji text krome jednoducheho znaku na ilustraci notebooku |
| 1.4.10 | Reflow | AA | Splněno | Pri sirce 320px i priblizeni 400 procent neni vodorovny posuvnik a text se zalamuje |
| 1.4.11 | Non-text Contrast | AA | Splněno | Okraje navigacnich odkazu a karet maji kontrast presahujici 3 ku 1 |
| 1.4.12 | Text Spacing | AA | Splněno | Overeno v DevTools zvetsenim radkovani a mezer bez prekryvani nebo ztraty textu |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Pri najeti mysi nebo zamereni se nezobrazuje zadny skryty doplnkovy obsah |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Vsechny odkazy vcetne skip linku lze ovladat klavesami Tab a Enter |
| 2.1.2 | No Keyboard Trap | A | Splněno | Focus prochazi celou strankou plynule a nikde neuvizne |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stranka nepouziva zadne jednopismenne klavesove zkratky |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Na strance neni zadny casovy limit |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Na strance neni zadny blikajici ani automaticky se pohybujici obsah |
| 2.3.1 | Three Flashes or Below Threshold | A | Splněno | Stranka neobsahuje zadne blikajici prvky |
| 2.4.1 | Bypass Blocks | A | Splněno | Na zacatku stranky je skip link Prejit na obsah vedouci na prvek main |
| 2.4.2 | Page Titled | A | Splněno | Dokument ma vystizny prvek title Vojtech Huml osobni stranka |
| 2.4.3 | Focus Order | A | Splněno | Poradi focusu odpovida poradi prvku v HTML od skip linku po kontakt |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Kazdy odkaz ma jasny text vcetne odkazu na email a GitHub profil |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web tvori jedina osobni stranka nikoliv sada vice stranek |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy h1 az h3 logicky popisuji jednotlive sekce a projekty |
| 2.4.7 | Focus Visible | AA | Splněno | Pravidlo focus visible vykresluje zretelny obrys kolem aktivniho prvku |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stranka nema pevnou lepivou hlavicku takze zamereny prvek neni nikdy zakryty |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stranka nevyzaduje zadna slozita dotykova gesta |
| 2.5.2 | Pointer Cancellation | A | Splněno | Odkazy reaguji az po uvolneni tlacitka mysi |
| 2.5.3 | Label in Name | A | Splněno | Viditelny text vsech odkazu odpovida jejich pristupnemu nazvu |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Stranka nepouziva ovladani pohybem zarizeni |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Na strance neni zadna funkce vyzadujici pretahovani mysi |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Navigacni odkazy maji vysku 44px a kontaktni odkazy maji vysku 35px |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Na korenovem prvku html je nastaven atribut lang cs |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Text stranky je v cestine krome beznych technickych nazvu a jmen projektu |
| 3.2.1 | On Focus | A | Splněno | Pri zamereni prvku nedochazi k zadne neocekavane zmene stranky |
| 3.2.2 | On Input | A | Nevztahuje se | Na strance nejsou zadne formulare ani ovladaci prvky menici kontext |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Web ma jedinou stranku nikoliv vice stranek s opakovanou navigaci |
| 3.2.4 | Consistent Identification | AA | Nevztahuje se | Web ma jedinou stranku |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Web ma jedinou stranku bez opakovanych prvku napovedy |
| 3.3.1 | Error Identification | A | Nevztahuje se | Na strance neni zadny formular |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Na strance nejsou zadna vstupni pole |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Na strance neni zadny formular |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stranka nezpracovava pravni financni ani uzivatelska data |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Na strance neni zadny vickrokovy formular |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Na strance neni zadne prihlasovani |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Pouzity nativni HTML prvky a h1 h2 h3 nav a table s platnou validaci W3C |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Na strance se dynamicky nezobrazuji zadne stavove zpravy |
