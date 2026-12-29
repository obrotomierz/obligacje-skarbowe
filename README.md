# Wszystkie obligacje detaliczne Skarbu Państwa od 1999 roku: emisje, oprocentowanie i wyniki serii

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23208023.svg)](https://doi.org/10.5281/zenodo.23208023)

Wersja 2026-12-29 · licencja CC BY 4.0 (poza odczytami GUS w wskazniki-gus) · DOI wszystkich wersji [10.5281/zenodo.23208023](https://doi.org/10.5281/zenodo.23208023), tej wersji [10.5281/zenodo.25745338](https://doi.org/10.5281/zenodo.25745338) · [English documentation](README_en.md)

Zmiany w wersji 2026-12-29: komplet obligacji detalicznych od 1999 roku i nowa nazwa zbioru. Doszło 80 serii z sześciu rodzin: KOS (4), POS (3), TZ (53), SP (17), IR (1) i RS (2). W pliku oprocentowanie są stopy KOS, POS, SP, IR i RS oraz pierwszego okresu TZ0215. Plik emisje ma dziesięć nowych kolumn na końcu. Dotychczasowe serie i kolumny, wyniki serii i odczyty GUS bez zmian.
W wersji 2026-12-28: listy emisyjne na styczeń 2027 (nr 144-151/2026): osiem serii w sprzedaży od 1 stycznia 2027 (OTS0427, ROR0128, DOR0129, TOS0130, COI0131, EDO0137, ROS0133, ROD0139). Dane MF według stanu na 30 listopada 2026: sprzedaż ośmiu serii z listopada 2026 (razem 7,0 mld zł, w tym zamiana), ISIN i koniec sprzedaży serii z grudnia 2026, cena zamiany sześciu z nich (bez rodzinnych ROS i ROD) oraz 69 kolejnych okresów odsetkowych. Pliki wyniki-serii i wskazniki-gus mają tę samą treść co w wersji 2026-11-30.
W wersji 2026-12-14: tylko opis po angielsku w pliku README_en.md (pełne tłumaczenie słownika pól i metody). Cztery pliki CSV są te same co w wersji 2026-11-30 (te same nazwy i sumy MD5; data w nazwie pliku to data danych, nie wersji w Zenodo).
W wersji 2026-12-14 poprawione też dwa zdania tego opisu: okresy w oprocentowanie sięgają listopada 2026, a `jednostka_okresu` ma pięć wartości.
W wersji 2026-11-30: listy emisyjne na grudzień 2026 (nr 115-122/2026): osiem serii w sprzedaży od 1 grudnia 2026 (OTS0327, ROR1227, DOR1228, TOS1229, COI1230, EDO1236, ROS1232, ROD1238), z oprocentowaniem 1. okresu, marżą i opłatą za wcześniejszy wykup z listu. Dane MF według stanu na 31 października 2026; oprocentowanie, wyniki serii i odczyty GUS bez zmian.
W wersji 2026-11-22: dane MF według stanu na 31 października 2026 (sprzedaż ośmiu serii z października 2026, razem 8,2 mld zł, w tym zamiana; ISIN, koniec sprzedaży i cena zamiany serii z listopada 2026; 69 kolejnych okresów odsetkowych). Kolumny, wyniki serii i odczyty GUS bez zmian.
Strona zbioru: https://obrotomierz.pl/dane/obligacje/

Wszystkie serie obligacji detalicznych Skarbu Państwa, których sprzedaż zaczęła się w 1999 roku lub później (do 2027-01-01):
1 601 emisji z 16 rodzin, oprocentowanie w 7 502 okresach odsetkowych, marże, opłaty za wcześniejszy wykup,
sprzedaż i numery list emisyjnych. Od wersji 2026-11-07 także wyniki 1 054 wykupionych serii: kwota końcowa ze 100 zł nominału,
wynik roczny (IRR) i wynik ponad inflację GUS, bez podatku i po podatku. Od wersji 2026-11-21 także wynik na koncie IKE-Obligacje
w dwóch wariantach (pięć kolumn na końcu wyniki-serii).

## Pliki

- `emisje.csv`: jedna emisja w wierszu, 29 kolumn (słownik niżej).
- `oprocentowanie.csv`: oprocentowanie w okresach odsetkowych, które zaczęły się do końca grudnia 2026 (serie styczniowe jeszcze bez stóp). Stóp TZ nie ma w naszych źródłach, poza pierwszym okresem TZ0215.
  Kolumny: `seria`, `okres` (numer okresu), `jednostka_okresu` (miesiąc, rok, półrocze, cały okres (OTS, POS, IR, RS) albo cały okres (stała stopa) (DOS, TOS, SP)), `oprocentowanie_pct`.
- `wyniki-serii.csv`: wynik każdej serii z dziesięciu rodzin sprzedawanych co miesiąc (OTS, ROR, DOR, DOS, TOZ, TOS, COI, EDO, ROS, ROD), której wykup przypada najpóźniej we wrześniu 2026
  (miesiąc ostatniego odczytu GUS): 1 054 wiersze, 22 kolumny (słownik niżej; pięć ostatnich o IKE-Obligacje).
- `wskazniki-gus.csv`: odczyty wskaźników cen GUS użyte w wynikach, 333 wiersze, 6 kolumn, z adresem źródła
  i dniem pobrania w każdym wierszu. Te odczyty podlegają warunkom GUS, a nie licencji CC BY 4.0 (niżej).

Kodowanie UTF-8 ze znacznikiem BOM, przecinek jako separator kolumn, kropka w liczbach. W Excelu kolumnę
`lista_emisyjna` ustaw jako tekst (numer „5/2007” Excel zamienia w datę). W Pythonie: `encoding="utf-8-sig"`.

## Przykład w Pythonie

Sprzedaż w mln zł według roku i rodziny obligacji (pandas):

```python
import pandas as pd

url = "https://raw.githubusercontent.com/obrotomierz/obligacje-skarbowe/main/emisje.csv"
emisje = pd.read_csv(url, encoding="utf-8-sig", dtype={"lista_emisyjna": str})
emisje["rok"] = emisje["sprzedaz_od"].str[:4]

# sprzedaż w mln zł według roku i rodziny obligacji
sprzedaz = emisje.pivot_table(index="rok", columns="rodzina",
                              values="sprzedaz_mln_zl", aggfunc="sum")
print(sprzedaz[["COI", "EDO", "ROR", "TOS"]].tail().round())
```

## Słownik pól (emisje.csv)

| Kolumna | Znaczenie | Źródło |
|---|---|---|
| `seria` | nazwa skrócona emisji, np. EDO1036 (rodzina, miesiąc i rok wykupu) | MF i list |
| `rodzina` | OTS, ROR, DOR, TOS, COI, EDO, ROS i ROD z bieżącej oferty, wycofane DOS i TOZ oraz KOS, POS, TZ, SP, IR i RS | MF i list |
| `isin` | kod ISIN serii; pusty dla emisji z ostatniego miesiąca, której MF jeszcze nie opublikował; w pliku MF dwa numery powtarzają się: PL0000113890 (DOS0823 i TOS0825) i PL0000107280 (COI1116 i TOZ1115) | MF |
| `sprzedaz_od` | pierwszy dzień sprzedaży serii | MF i list |
| `sprzedaz_do` | ostatni dzień sprzedaży serii; w TZ z listu emisyjnego, a w TZ0202 i TZ0502 z rozporządzenia; pusty w IR, RS i 16 seriach TZ z lat 1999-2003, bo nie ma go w naszych źródłach | MF, list i Dz.U. |
| `miesiace_do_wykupu` | czas od zakupu do wykupu w miesiącach; w TZ, SP, IR i RS od początku sprzedaży do stałego dnia wykupu | wyliczone |
| `okres_odsetkowy` | miesięczny, kwartalny, półroczny, roczny albo jednorazowo przy wykupie | list, a dla TZ sprzed sierpnia 2003 aneks MF i Dz.U. |
| `podstawa_oprocentowania` | stałe, inflacja, stopa referencyjna NBP, WIBOR 6M albo rentowność bonów skarbowych 13-tygodniowych (TZ sprzedawane do lipca 2003 roku); pusta w IR0300, którego warunków nie mamy | list, a dla TZ sprzed sierpnia 2003 aneks MF i Dz.U. |
| `kapitalizacja` | czy odsetki dopisuje się do kapitału co roku, a w KOS co miesiąc (true), czy wypłaca (false); w seriach bez odczytanego listu rozstrzygają kwoty odsetek z pliku MF, a w TZ sprzed sierpnia 2003 roku aneks MF za 2005 rok | MF i list |
| `oprocentowanie_1_okres_pct` | stopa w pierwszym okresie odsetkowym, % w skali roku; w TZ tylko dla TZ0215, bo plik MF i listy nie podają stóp tej rodziny | MF i list |
| `marza_pct` | marża ponad inflację albo stopę NBP od drugiego okresu, % | MF i list |
| `marza_1_okres_pct` | marża pierwszego okresu w starszych emisjach, w których pierwszy rok też był indeksowany, % | list emisyjny |
| `oplata_wykup_zl` | opłata za wcześniejszy wykup jednej obligacji o nominale 100 zł, kwota z listu; pusta w KOS, TZ, SP, IR i RS, bo listy jej nie podają albo listu nie mamy, i w seriach bez odczytanego listu | list emisyjny |
| `oplata_wykup_rodzaj` | „kwota z listu” albo „bez odsetek” (OTS: przy wcześniejszym wykupie odsetki nie przysługują) | list emisyjny |
| `cena_zamiany_zl` | cena jednej obligacji przy zamianie (rolowaniu) starszej serii | MF |
| `sprzedaz_mln_zl` | sprzedaż łączna serii razem z zamianą, mln zł | MF |
| `w_tym_zamiana_mln_zl` | część sprzedaży kupiona w drodze zamiany, mln zł; w TZ0202 i TZ0502 zamianą była subskrypcja (patrz uwagi i sprzedaz_subskrypcja_mln_zl) | MF |
| `lista_emisyjna` | numer listu emisyjnego ministra, np. 99/2026 | list emisyjny |
| `zrodlo` | „MF + list”, „MF” (bez odczytu listu) albo „list” (emisja jeszcze bez danych MF) | wyliczone |
| `cena_emisyjna_min_zl` | najniższa cena emisyjna obligacji o nominale 100 zł w czasie sprzedaży serii; pusta dla emisji, której MF jeszcze nie opublikował | MF |
| `cena_emisyjna_max_zl` | najwyższa cena emisyjna w czasie sprzedaży serii; ceny w kolejnych częściach sprzedaży są w kolumnie uwagi | MF |
| `data_wykupu` | stały dzień wykupu całej serii (TZ, SP, IR, RS); w pozostałych rodzinach pusta, bo wykup zależy od dnia zakupu | MF |
| `subskrypcja_od` | pierwszy dzień zapisów przed sprzedażą w sieci: subskrypcji (IR, TZ do 2003 roku) albo zamiany starszej serii (TZ od sierpnia 2006 roku). Warunki subskrypcji znamy tylko dla TZ0202 i TZ0502: była dla właścicieli wcześniejszej serii TZ | MF i list |
| `subskrypcja_do` | ostatni dzień tych zapisów | MF i list |
| `cena_subskrypcji_zl` | cena jednej obligacji w subskrypcji (IR, TZ do 2003 roku) | MF |
| `sprzedaz_subskrypcja_mln_zl` | część sprzedaży kupiona w subskrypcji, mln zł; zawarta w sprzedaz_mln_zl | MF |
| `sprzedaz_przetargi_mln_zl` | sprzedaż tej samej serii na przetargach (cztery serie TZ z 1999 roku), mln zł; nie jest wliczona do sprzedaz_mln_zl | MF |
| `mnoznik_stawki_bazowej` | w TZ stopa okresu to podstawa oprocentowania razy ten mnożnik; pusty w 16 seriach sprzedawanych od sierpnia 1999 do lipca 2003 roku, których listów nie mamy | list i Dz.U. |
| `uwagi` | zmiany ceny w czasie sprzedaży, serie tylko do zamiany, daty przyjęte z listu zamiast pliku MF i inne zastrzeżenia | wyliczone |

## Słownik pól (wyniki-serii.csv)

| Kolumna | Znaczenie |
|---|---|
| `seria` | nazwa skrócona emisji, jak w emisje.csv |
| `rodzina` | rodzina obligacji, jak w emisje.csv |
| `sprzedaz_od` | pierwszy dzień sprzedaży serii |
| `wykup` | dzień wykupu obligacji kupionej pierwszego dnia sprzedaży; kupiona później wraca odpowiednio później, w tym samym miesiącu |
| `miesiace_do_wykupu` | czas trzymania w miesiącach |
| `kapitalizacja` | jak w emisje.csv. true: odsetki dopisywane do kapitału i wypłacane przy wykupie; false: kupony wypłacane w trakcie, a przy OTS jedna kwota odsetek przy wykupie |
| `wartosc_koncowa_brutto_zl` | gotówka otrzymana przed podatkiem: nominał 100 zł plus wszystkie odsetki, zł; kupony zsumowane bez reinwestycji |
| `wartosc_koncowa_po_podatku_zl` | to samo po podatku od odsetek obowiązującym przy każdej wypłacie, zł; puste, gdy podatek zależał od dnia zakupu |
| `rocznie_brutto_pct` | roczna stopa zwrotu (IRR) rzeczywistych przepływów: 100 zł na starcie i każda wypłata w jej miesiącu, w %; w rodzinach kapitalizujących to (wartość końcowa / 100) do potęgi (12 / miesiące), minus 1. Puste przy terminie krótszym niż rok |
| `rocznie_po_podatku_pct` | to samo po podatku; puste także, gdy podatek zależał od dnia zakupu |
| `inflacja_rocznie_pct` | inflacja_okres_pct w skali roku, w %; puste przy terminie krótszym niż rok |
| `realnie_bez_podatku_pct` | IRR przepływów w cenach z miesiąca sprzedaży, każda wypłata przeliczona cenami z miesiąca jej wypłaty, w %; puste przy terminie krótszym niż rok. Bez opłaty za konto i bez reinwestycji: to nie jest wynik posiadacza IKE |
| `realnie_po_podatku_pct` | to samo po podatku; puste także, gdy podatek zależał od dnia zakupu |
| `inflacja_okres_pct` | zmiana cen za cały czas trzymania: I(miesiąc wykupu) / I(miesiąc sprzedaży), minus 1, w %, ze wskaźników GUS „grudzień poprzedniego roku = 100” |
| `realnie_okres_bez_podatku_pct` | wynik realny za cały czas trzymania: suma wypłat w cenach z miesiąca sprzedaży, każda przeliczona cenami z miesiąca jej wypłaty, przez 100, minus 1, w % |
| `realnie_okres_po_podatku_pct` | to samo po podatku; puste, gdy podatek zależał od dnia zakupu |
| `uwaga` | co odróżnia wiersz: kupony bez reinwestycji, kupony bez oprocentowania na IKE, opłata za IKE zmieniająca znak, krótki termin OTS, odsetki kapitalizowane w starszych COI, zwolnienie z podatku, podatek zależny od dnia zakupu, kolumna, w której znak wyniku realnego zależy od sposobu liczenia inflacji |
| `ike_dopuszczona` | czy rodzina była na liście IKE-Obligacje w miesiącu sprzedaży serii: tak, nie albo niepewne (miesiąc między dwiema archiwalnymi kopiami strony MF, z których jedna ma rodzinę na liście, a druga nie) |
| `rocznie_ike_jedna_obligacja_pct` | wynik na IKE-Obligacje, wariant „jedna obligacja” (dolna granica), rocznie w %: wypłaty bez podatku (po spełnieniu warunków ustawy o IKE i IKZE), minus opłata za prowadzenie konta założonego w roku zakupu (pierwszy rok bez opłaty), pobierana 20 lutego; kupony (kilkuzłotowe odsetki wypłacane w trakcie) leżą na koncie bez oprocentowania do wykupu, bo nie wystarczają na kolejną obligację za 100 zł; puste, gdy ike_dopuszczona nie jest „tak” albo termin jest krótszy niż rok |
| `realnie_ike_jedna_obligacja_pct` | to samo ponad inflację (każda wypłata i opłata cenami z miesiąca, w którym ją zapłacono) |
| `rocznie_ike_konto_pct` | wynik na IKE-Obligacje, wariant „konto z oszczędnościami”, rocznie w %: wypłaty bez podatku, minus opłata 0,10% nominału rocznie (konto prowadzone od co najmniej 7 lat), pobierana 20 lutego; kupony reinwestowane w tempie serii (IRR wypłat), co przybliża dyspozycję DNOS, która za kupony kupuje kolejne obligacje (w praktyce nowe serie są oprocentowane inaczej); limit opłaty 200 zł rocznie (od 2015 r.) obniża ją dopiero przy ponad 200 000 zł nominału; puste jak wyżej |
| `realnie_ike_konto_pct` | to samo ponad inflację |

## Słownik pól (wskazniki-gus.csv)

| Kolumna | Znaczenie |
|---|---|
| `miesiac` | miesiąc odczytu, RRRR-MM |
| `grudzien_poprzedniego_roku_100` | wskaźnik cen, grudzień poprzedniego roku = 100; z tego szeregu liczymy inflację w wyniki-serii.csv |
| `poprzedni_miesiac_100` | wskaźnik cen, poprzedni miesiąc = 100; łańcuch kontrolny |
| `analogiczny_miesiac_100` | wskaźnik cen, analogiczny miesiąc poprzedniego roku = 100; łańcuch kontrolny |
| `zrodlo` | adres pliku GUS, z którego pochodzi wiersz |
| `pobrano` | dzień pobrania pliku GUS |

## Jak liczymy wyniki serii

Obligacja kupiona za 100 zł i trzymana do wykupu, bez wcześniejszego wykupu i bez opłat za konto. Odsetki ze stóp z pliku
oprocentowanie, każda wypłata zaokrąglona do grosza; dla 99 serii bez odczytanego listu (46 COI i 50 DOS sprzedanych przed sierpniem
2003 oraz COI1119, DOS1211, EDO1125) podstawą są stopy i kwoty odsetek MF. Każdą z 1 054 kwot przed podatkiem porównaliśmy z kolumną
„Odsetki (zł)” w pliku MF: wszystkie zgadzają się co do grosza (955 z nich policzyliśmy ze stóp wzorami z list emisyjnych; dla 99 serii bez listu to same kwoty MF). Kupony z serii wypłacających odsetki w trakcie sumujemy bez reinwestycji.
Wynik roczny to stopa zwrotu (IRR) rzeczywistych przepływów, z każdą wypłatą w jej miesiącu.

Podatek według dnia zakupu i dnia wypłaty: zakup przed 1 grudnia 2001 bez podatku (56 wierszy); zakup od 1 grudnia 2001 do 28 lutego 2002:
podatek proporcjonalny i zależny od dnia zakupu, kolumny po podatku puste (6 wierszy); zakup od 1 marca 2002: 19% (992 wiersze).
Podatek liczymy od każdej wypłaty, zaokrąglamy kwotę końcową. Akty prawne są wymienione na stronie zbioru.

Inflacja to I(miesiąc wykupu) / I(miesiąc sprzedaży) ze wskaźników GUS „grudzień poprzedniego roku = 100”; wynik realny przelicza
każdą wypłatę cenami z miesiąca jej wypłaty. To nie jest pomiar co do setnej: inne łańcuchy GUS i przesunięcie okna o pół miesiąca
zmieniają wynik, a w 75 wierszach także jego znak (kolumna `uwaga` wskazuje, w której kolumnie).

Kolumna `realnie_bez_podatku_pct` nie jest wynikiem posiadacza IKE. Ten wynik dają od wersji 2026-11-21 kolumny `*_ike_jedna_obligacja_pct` (dolna granica) i `*_ike_konto_pct` (konto prowadzone od lat, kupony reinwestowane),
tylko dla serii, które w miesiącu sprzedaży były na liście IKE-Obligacje. Listę w czasie odtworzyliśmy z archiwalnych kopii strony MF
(web.archive.org, 2006-2026): do stycznia 2013 tylko EDO, od 1 lutego 2013 DOS, TOZ, COI i EDO, od maja 2022 ROR i DOR zamiast DOS,
od przełomu 2022 i 2023 TOS zamiast TOZ; miesiące, których kopie nie rozstrzygają, mają `ike_dopuszczona` = niepewne i puste wyniki.
Procenty opłaty za konto są takie same we wszystkich kopiach (od 2015 z limitem 200 zł). Kolumny IKE przeliczyliśmy drugi raz osobnym, niezależnie napisanym programem. Zwolnienie z podatku wymaga spełnienia warunków ustawy o IKE i IKZE (art. 34).
Plik opisuje to, co już się wydarzyło:
nie porządkuje serii według wyniku i nie mówi, co kupić dziś.

Mediana wyniku realnego: serie EDO, które doszły do wykupu (144), 2,75% rocznie bez podatku i 1,98% po podatku; wszystkie wykupione
serie o terminie co najmniej roku 1,73% i 0,92%. Na IKE-Obligacje, po opłacie (mediany z pliku, „jedna obligacja” / „konto z oszczędnościami”): EDO 2,65% / 2,66%,
COI 0,05% / 0,31%, DOS -0,23% / -0,25%, TOZ -0,81% / -0,76%, ROR 1,46% / 1,49%, DOR 1,80% / 2,07%, TOS 3,18% / 3,18%.

## Wersje

Pliki w repozytorium to zawsze wersja najnowsza; każda wersja ma tag `vRRRR-MM-DD` i własny DOI w Zenodo.
Kopie z datą w nazwie leżą też na https://obrotomierz.pl/dane/obligacje/ i się nie zmieniają.

## Źródła i metoda

1. Ministerstwo Finansów, „Podstawowe informacje na temat obligacji detalicznych”, dane.gov.pl, zbiór 805
   (licencja CC BY 4.0), stan na 2026-11-30: serie, ISIN, daty, sprzedaż, oprocentowanie w okresach, marża.
2. Listy emisyjne ministra (dokumenty urzędowe ustalające warunki każdej emisji), odczytane przez nas: opłata za
   wcześniejszy wykup, podstawa oprocentowania, kapitalizacja, marża pierwszego okresu w starszych emisjach,
   numer listu, a w TZ także mnożnik i koniec sprzedaży. Emisje nowsze niż dane MF dopisane wprost z list.
3. GUS, „Miesięczne wskaźniki cen towarów i usług konsumpcyjnych od 1982 r.”, pobrane 6 listopada 2026
   (https://stat.gov.pl/obszary-tematyczne/ceny-handel/wskazniki-cen/wskazniki-cen-towarow-i-uslug-konsumpcyjnych-pot-inflacja-/miesieczne-wskazniki-cen-towarow-i-uslug-konsumpcyjnych-od-1982-roku/); SHA-256 pliku: ab5bc7d89d3cd53aa288a16d12da678368588a86d05d505de2449728a597dd04.
4. Dla 18 serii TZ sprzedawanych przed sierpniem 2003 roku, których listów nie mamy: Ministerstwo Finansów, „Aneks do raportu rocznego za rok 2005. Dług publiczny”, s. 13
   (https://www.gov.pl/attachment/02f71cb3-4a97-43a1-bd63-757a29a28c29), a dla TZ0202 i TZ0502 rozporządzenie Ministra Finansów z 28 kwietnia 1998 r. (Dz.U. nr 54, poz. 350).
5. Stopa pierwszego okresu TZ0215: tabela odsetkowa MF, kopia strony obligacjeskarbowe.pl z 16 listopada 2012 r. w Internet Archive.

Kontrola (dziesięć rodzin sprzedawanych co miesiąc): stopa pierwszego okresu porównana między źródłami w 1 386 emisjach, marża
w 902; rozbieżności: 0. Każda z 1 310 opłat
sprawdzona drugim, niezależnym odczytem tekstu listu (zgodnych: 1 310). Kod serii i numer
listu pochodzą z nagłówka listu. 80 serii dodanych w wersji 2026-12-29 sprawdziła osobna, niezależna recenzja: ok. 2 000 wartości
wobec pliku MF, list emisyjnych, rocznych aneksów MF o długu i rozporządzenia. Tam, gdzie daty zapisów w pliku MF i w liście są inne, podajemy list (kolumna `uwagi`).

Poza zbiorem: serie, których sprzedaż w sieci zaczęła się przed 1999 rokiem (55 w pliku MF), i obligacje hurtowe. Tylko dane MF, bez odczytu listu, ma 137 emisji:
99 z dziesięciu rodzin sprzedawanych co miesiąc oraz SP, IR, RS i 18 serii TZ.
Brak stawek przyszłych okresów (zależą od inflacji i stóp). Zbiór opisuje warunki emisji; nie jest poradą inwestycyjną.

## Licencja

CC BY 4.0, poza odczytami GUS w pliku wskazniki-gus: GUS pozwala kopiować swoje pliki, także do własnych opracowań,
pod warunkiem podania źródła (stat.gov.pl/copyright), i te odczyty podlegają warunkom GUS, a nie licencji CC BY 4.0.

## Jak cytować

Błażewski, R. (2026). Wszystkie obligacje detaliczne Skarbu Państwa od 1999 roku: emisje, oprocentowanie i wyniki serii (wersja 2026-12-29) [Zbiór danych]. https://obrotomierz.pl/dane/obligacje/. DOI: https://doi.org/10.5281/zenodo.25745338. Na podstawie danych Ministerstwa Finansów (dane.gov.pl, CC BY 4.0), list emisyjnych i wskaźników cen GUS.

## English summary

Dataset of all Polish retail treasury bonds (obligacje detaliczne Skarbu Państwa) whose sale started
in 1999 or later: 1 601 issues across 16 bond families, first-period rates and margins, interest rates
by interest period (7 502 rows; TZ bonds: base rate and multiplier only), early redemption fees read from the official issue letters (not
present in the Ministry of Finance data), sales and issue letter numbers. Built from the Ministry of Finance open data
(dane.gov.pl, CC BY 4.0) cross-checked against the issue letters (0 discrepancies). Updated monthly.
Since version 2026-11-07 the dataset also gives the outcome of 1 054 redeemed series (final amount per PLN 100 of nominal, IRR and
return above CPI from Statistics Poland, before and after tax under the rules in force at each payment), and the CPI readings used.
Since version 2026-11-21 it also gives the result on the IKE-Obligacje retirement account (no tax, after the account fee) in two variants
(a single bond with idle coupons; a long-held account with coupons reinvested), only for series
that were eligible for that account in their month of sale, reconstructed from archived Ministry of Finance pages.
Field names are in Polish; full English documentation (data dictionary and method) is in README_en.md since version 2026-12-14. License: CC BY 4.0, except the Statistics Poland CPI readings (stat.gov.pl/copyright).

Błędy w danych: https://obrotomierz.pl/kontakt/
