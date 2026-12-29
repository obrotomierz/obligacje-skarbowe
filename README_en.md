# All Polish retail Treasury bonds since 1999: issues, coupon rates and series results

Version 2026-12-29 · licence CC BY 4.0 (except the Statistics Poland readings in wskazniki-gus) · DOI 10.5281/zenodo.25745338

English documentation of the dataset "Wszystkie obligacje detaliczne Skarbu Państwa od 1999 roku: emisje, oprocentowanie i wyniki serii".
The Polish README.md is the original; this file translates its data dictionary and method in full.

Changes in version 2026-12-29: the dataset now covers all retail bonds whose sale started in 1999 or later, and has a new name. Added: 80 series of six families,
KOS (4), POS (3), TZ (53), SP (17), IR (1) and RS (2). The rates file has the rates of KOS, POS, SP, IR and RS and of the first period of TZ0215. The issues file has ten new
columns at the end. Earlier series and columns, the series results and the price indices are unchanged.
Changes in version 2026-12-28: issue letters for January 2027 (nos. 144-151/2026), eight series on sale from 1 January 2027 (OTS0427, ROR0128,
DOR0129, TOS0130, COI0131, EDO0137, ROS0133, ROD0139). Ministry data as of 30 November 2026: sales of the eight November 2026 series (PLN 7.0 billion in
total, including exchanges), ISIN and end of sale of the December 2026 series, the exchange price of six of them (not the family bonds ROS and ROD), and 69 further interest periods.
The files wyniki-serii and wskazniki-gus have the same content as in version 2026-11-30.
Dataset page: https://obrotomierz.pl/dane/obligacje/
Earlier versions: 2026-12-14 added this English README (the CSV files were those of version 2026-11-30); 2026-11-30 added the issue letters for December 2026 (eight series on sale from 1 December 2026); 2026-11-22 updated the Ministry data to 31 October 2026; 2026-11-21 added the IKE-Obligacje columns; 2026-11-07 added the results of matured series and the price indices.

All series of Polish State Treasury retail bonds whose sale started in 1999 or later (to 2027-01-01):
1,601 issues of 16 families, the coupon rate of 7,502 interest periods, margins, early redemption fees, sales and issue letter numbers.
For the 1,054 series of the ten families sold every month that matured by September 2026: final amount per PLN 100 of nominal value, annual return (IRR) and
return above Statistics Poland consumer price inflation, before and after tax, and the result in an IKE-Obligacje
retirement account in two variants.

## Files

- `emisje.csv`: one issue per row, 29 columns (dictionary below).
- `oprocentowanie.csv`: the coupon rate in interest periods that started by the end of December 2026 (January 2027 issues have no rates yet). Rates of TZ bonds are not in our sources, except the first period of TZ0215.
  Columns: `seria` (series), `okres` (period number), `jednostka_okresu` (period unit: miesiąc = month, rok = year,
  półrocze = half-year, cały okres = whole term (OTS, POS, IR, RS), cały okres (stała stopa) = whole term at a fixed rate (DOS, TOS, SP)), `oprocentowanie_pct` (rate, % a year).
- `wyniki-serii.csv`: the result of every series of the ten families sold every month whose maturity falls no later than September 2026
  (the month of the last Statistics Poland reading): 1,054 rows, 22 columns (dictionary below; the last five concern IKE-Obligacje).
- `wskazniki-gus.csv`: the Statistics Poland price indices used in the results, 333 rows, 6 columns, with the
  source address and download date in each row. These readings follow the terms of Statistics Poland, not CC BY 4.0 (see Licence).

Encoding UTF-8 with a byte order mark, comma as column separator, dot as decimal mark. In Excel, import the column
`lista_emisyjna` as text (Excel turns a number such as "5/2007" into a date). In Python: `encoding="utf-8-sig"`.
Values in text columns are in Polish; the tables below translate them. `true`/`false` are booleans; `tak` = yes, `nie` = no,
`niepewne` = uncertain.

## Bond families

| Code | Term | Coupon |
|---|---|---|
| OTS | 3 months | fixed, paid at maturity |
| ROR | 1 year | NBP reference rate, paid monthly |
| DOR | 2 years | NBP reference rate plus margin, paid monthly |
| DOS | 2 years | fixed, capitalised (discontinued in 2022) |
| TOZ | 3 years | 6-month WIBOR, paid every six months (discontinued in 2022) |
| TOS | 3 years | fixed, capitalised |
| COI | 4 years | inflation plus margin, paid annually (capitalised in issues sold before August 2003) |
| EDO | 10 years | inflation plus margin, capitalised |
| ROS | 6 years | inflation plus margin, capitalised; family bonds for recipients of the child benefit (Rodzina 500+/800+) |
| ROD | 12 years | inflation plus margin, capitalised; family bonds as ROS |
| TZ | 3 years | 53 series, 1999-2012: 13-week T-bill yield paid quarterly in series sold before August 2003, then 6-month WIBOR times a multiplier, paid every six months |
| SP | 5 years | 17 series, 2001-2006: fixed, paid annually |
| KOS | 7 to 14 months | 4 series, 2013-2015: monthly capitalisation, rate rising in steps known at purchase |
| POS | 10 and 12 months | 3 series, 2018-2022: fixed, plus a draw for cash prizes |
| RS | 1 year | 2 series, 1999: fixed, sold only in exchange for an earlier series |
| IR | 1 year | 1 series, 1999: called indexed by the Ministry; we do not have the issue terms |

In the inflation-linked families the coupon of the first year is fixed at sale (in some older issues the first year was
also indexed, see `marza_1_okres_pct`); the coupon of each later year is the year-on-year consumer price inflation
published before that year starts, plus the margin; negative inflation counts as zero, so in deflation the coupon equals
the margin (336 periods in the data).

## Data dictionary: emisje.csv

| Column | Meaning | Source |
|---|---|---|
| `seria` | short name of the issue, e.g. EDO1036 (family, month and year of maturity) | MF and letter |
| `rodzina` | family: OTS, ROR, DOR, TOS, COI, EDO, ROS and ROD on sale now, the discontinued DOS and TOZ, and KOS, POS, TZ, SP, IR and RS | MF and letter |
| `isin` | ISIN of the series; empty for the issues of the latest month, not yet published by the Ministry; two numbers are repeated in the Ministry file: PL0000113890 (DOS0823 and TOS0825) and PL0000107280 (COI1116 and TOZ1115) | MF |
| `sprzedaz_od` | first day of sale | MF and letter |
| `sprzedaz_do` | last day of sale; for TZ from the issue letter, for TZ0202 and TZ0502 from the regulation; empty for IR, RS and 16 TZ series of 1999-2003 because it is not in our sources | MF, letter and Journal of Laws |
| `miesiace_do_wykupu` | time from purchase to maturity, months; for TZ, SP, IR and RS from the start of sale to the fixed maturity date | calculated |
| `okres_odsetkowy` | interest period: miesięczny (monthly), kwartalny (quarterly), półroczny (half-yearly), roczny (annual) or jednorazowo przy wykupie (once at maturity) | letter; for TZ sold before August 2003 the Ministry annex and Journal of Laws |
| `podstawa_oprocentowania` | basis of the coupon: stałe (fixed), inflacja (inflation), stopa referencyjna NBP (NBP reference rate), WIBOR 6M or rentowność bonów skarbowych 13-tygodniowych (yield of 13-week Treasury bills: TZ sold until July 2003); empty for IR0300, whose terms we do not have | letter; for TZ sold before August 2003 the Ministry annex and Journal of Laws |
| `kapitalizacja` | whether interest is added to principal each year, in KOS each month (true) or paid out (false); for 46 COI sold before August 2003 inferred from the Ministry's interest amounts (true since version 2026-11-07) | issue letter or MF |
| `oprocentowanie_1_okres_pct` | rate in the first interest period, % a year; for TZ only TZ0215 | MF and letter |
| `marza_pct` | margin over inflation or the NBP rate from the second period, % | MF and letter |
| `marza_1_okres_pct` | first-period margin in older issues whose first year was also indexed, % | issue letter |
| `oplata_wykup_zl` | early redemption fee for one bond of PLN 100 nominal, amount from the letter; empty for KOS, TZ, SP, IR and RS and for issues without a read letter | issue letter |
| `oplata_wykup_rodzaj` | type of fee: "kwota z listu" (amount from the letter) or "bez odsetek" (no interest: OTS redeemed early earns none); empty where the fee is empty | issue letter |
| `cena_zamiany_zl` | price of one bond when bought by exchanging (rolling over) an older series, PLN | MF |
| `sprzedaz_mln_zl` | total sales of the series including exchanges, PLN million | MF |
| `w_tym_zamiana_mln_zl` | part of sales bought by exchange, PLN million (reported from different months by family, e.g. from August 2007 for COI and June 2012 for EDO; always empty for ROS and ROD); in TZ0202 and TZ0502 the subscription was an exchange, see `uwagi` | MF |
| `lista_emisyjna` | number of the Minister's issue letter, e.g. 99/2026 | issue letter |
| `zrodlo` | source of the row: "MF + list" (Ministry data and letter), "MF" (Ministry data only, letter not read) or "list" (letter only, issue not yet in the Ministry data) | calculated |
| `cena_emisyjna_min_zl` | lowest issue price of a bond of PLN 100 nominal during the sale of the series; empty for issues not yet published by the Ministry | MF |
| `cena_emisyjna_max_zl` | highest issue price during the sale of the series; prices in successive parts of the sale are in `uwagi` | MF |
| `data_wykupu` | fixed maturity date of the whole series (TZ, SP, IR, RS); empty in the other families, where maturity depends on the day of purchase | MF |
| `subskrypcja_od` | first day of orders taken before the network sale: subscription (IR, TZ until 2003) or exchange of an older series (TZ from August 2006). We know the subscription terms only for TZ0202 and TZ0502: it was open to holders of an earlier TZ series | MF and letter |
| `subskrypcja_do` | last day of those orders | MF and letter |
| `cena_subskrypcji_zl` | price of one bond in the subscription (IR, TZ until 2003) | MF |
| `sprzedaz_subskrypcja_mln_zl` | part of sales bought in the subscription, PLN million; included in `sprzedaz_mln_zl` | MF |
| `sprzedaz_przetargi_mln_zl` | sales of the same series at auctions (four TZ series of 1999), PLN million; not included in `sprzedaz_mln_zl` | MF |
| `mnoznik_stawki_bazowej` | TZ: the rate of a period is the base rate times this multiplier; empty in the 16 series sold from August 1999 to July 2003 whose letters we do not have | letter and Journal of Laws |
| `uwagi` | notes in Polish: price changes during the sale, series sold only by exchange, dates taken from the letter instead of the Ministry file, other caveats | calculated |

MF = Ministry of Finance open data (dane.gov.pl, dataset 805). Letter = the Minister's issue letter (list emisyjny), the
official document that sets the terms of each issue.

## Data dictionary: wyniki-serii.csv

| Column | Meaning |
|---|---|
| `seria` | short name of the issue, as in emisje |
| `rodzina` | family, as in emisje |
| `sprzedaz_od` | first day of sale |
| `wykup` | maturity date of a bond bought on the first day of sale; a bond bought later matures correspondingly later, in the same month |
| `miesiace_do_wykupu` | holding period, months |
| `kapitalizacja` | as in emisje. true: interest added to principal and paid at maturity; false: coupons paid during the term, and for OTS one interest payment at maturity |
| `wartosc_koncowa_brutto_zl` | cash received before tax: PLN 100 nominal plus all interest, PLN; coupons summed without reinvestment |
| `wartosc_koncowa_po_podatku_zl` | the same after the tax on interest in force at each payment, PLN; empty where the tax depended on the day of purchase |
| `rocznie_brutto_pct` | annual return (IRR) of the actual cash flows: PLN 100 at the start and each payment in its month, %; for capitalising families (final value / 100) to the power (12 / months), minus 1. Empty for terms shorter than one year |
| `rocznie_po_podatku_pct` | the same after tax; also empty where the tax depended on the day of purchase |
| `inflacja_rocznie_pct` | inflacja_okres_pct expressed per year, %; empty for terms shorter than one year |
| `realnie_bez_podatku_pct` | IRR of the cash flows in prices of the month of sale, each payment deflated with prices of the month in which it was paid, %; empty for terms shorter than one year. No account fee and no reinvestment: this is not the result of an IKE holder |
| `realnie_po_podatku_pct` | the same after tax; also empty where the tax depended on the day of purchase |
| `inflacja_okres_pct` | price change over the whole holding period: I(month of maturity) / I(month of sale), minus 1, %, from the Statistics Poland index with December of the previous year = 100 |
| `realnie_okres_bez_podatku_pct` | real result over the whole holding period: sum of payments in prices of the month of sale, each deflated with prices of the month in which it was paid, divided by 100, minus 1, % |
| `realnie_okres_po_podatku_pct` | the same after tax; empty where the tax depended on the day of purchase |
| `uwaga` | note on what distinguishes the row (in Polish): coupons not reinvested, idle coupons in IKE, account fee changing the sign, short OTS term, capitalised interest in older COI, tax exemption, tax depending on the day of purchase, the column in which the sign of the real result depends on how inflation is measured |
| `ike_dopuszczona` | whether the family was on the IKE-Obligacje list in the month of sale: tak (yes), nie (no) or niepewne (uncertain: a month between two archived copies of the Ministry page, one listing the family and one not) |
| `rocznie_ike_jedna_obligacja_pct` | result in IKE-Obligacje, variant "one bond" (lower bound), % a year: payments without tax (if the conditions of the IKE and IKZE Act are met), minus the fee of an account opened in the year of purchase (no fee in the first year), charged on 20 February; coupons (interest of a few zloty paid during the term) stay in the account without interest until maturity, because they do not buy another PLN 100 bond; empty when ike_dopuszczona is not "tak" or the term is shorter than one year |
| `realnie_ike_jedna_obligacja_pct` | the same above inflation (each payment and fee in prices of the month in which it was paid) |
| `rocznie_ike_konto_pct` | result in IKE-Obligacje, variant "account with savings", % a year: payments without tax, minus a fee of 0.10% of nominal a year (account held for at least 7 years), charged on 20 February; coupons reinvested at the rate of the series (IRR of payments), which approximates the DNOS instruction that buys new bonds with coupons (new series in practice pay different rates); the fee cap of PLN 200 a year (since 2015) only lowers the fee above PLN 200,000 of nominal; empty as above |
| `realnie_ike_konto_pct` | the same above inflation |

## Data dictionary: wskazniki-gus.csv

| Column | Meaning |
|---|---|
| `miesiac` | month of the reading, YYYY-MM |
| `grudzien_poprzedniego_roku_100` | price index, December of the previous year = 100; inflation in wyniki-serii is computed from this series |
| `poprzedni_miesiac_100` | price index, previous month = 100; control chain |
| `analogiczny_miesiac_100` | price index, same month of the previous year = 100; control chain |
| `zrodlo` | address of the Statistics Poland file the row comes from |
| `pobrano` | download date of that file |

## How the series results are computed

One bond bought for PLN 100 and held to maturity, without early redemption and without account fees. Interest is
computed from the rates in oprocentowanie, each payment rounded to the grosz (PLN 0.01). For 99 series without a read
issue letter (46 COI and 50 DOS sold before August 2003, and COI1119, DOS1211, EDO1125) the Ministry's rates and
interest amounts are used. Each of the 1,054 pre-tax amounts was compared with the column "Odsetki (zł)" in the
Ministry file: all agree to the grosz (for 955 of them the amount was computed from the rates with the formulas of the issue letters). Coupons of series that pay
interest during the term are summed without reinvestment. The annual result is the IRR of the actual cash flows, with
each payment in its month.

Tax by date of purchase and date of payment: bought before 1 December 2001, no tax (56 rows); bought from 1 December 2001
to 28 February 2002, tax proportional to the period after 28 February 2002 and dependent on the day of purchase, so the
after-tax columns are empty (6 rows); bought from 1 March 2002, 19% (992 rows; none of these series made a payment in
2002-2003, when the rate was 20%). Tax is computed on each payment and the final amount is rounded. The legal acts are
listed on the dataset page.

Inflation is I(month of maturity) / I(month of sale) from the Statistics Poland index with December of the previous
year = 100; the real result deflates each payment with prices of the month in which it was paid. This is not a
measurement to the hundredth: other Statistics Poland chains and a half-month shift of the window change the result,
in 75 rows also its sign (the column `uwaga` says in which column).

The column `realnie_bez_podatku_pct` is not the result of an IKE holder. That result is given since version 2026-11-21
by the columns `*_ike_jedna_obligacja_pct` (lower bound) and `*_ike_konto_pct` (account held for years, coupons
reinvested), only for series that were on the IKE-Obligacje list in their month of sale. The list over time was
reconstructed from archived copies of the Ministry page (web.archive.org, 2006-2026): until January 2013 only EDO; from
1 February 2013 DOS, TOZ, COI and EDO; from May 2022 ROR and DOR instead of DOS; from the turn of 2022 and 2023 TOS
instead of TOZ. Months the copies do not settle have `ike_dopuszczona` = niepewne and empty results. The account fee
percentages are the same in all copies (with a PLN 200 cap since 2015). The IKE columns were computed a second time by a
separate, independently written program. The tax exemption requires meeting the conditions of the IKE and IKZE Act (art. 34).
The file describes what has already happened: it does not rank series by result and does not say what to buy today.

Median real result: the 144 matured EDO series, 2.75% a year before tax and 1.98% after tax; all matured series with a
term of at least one year, 1.73% and 0.92%. In IKE-Obligacje, after the fee (medians from the file, "one bond" /
"account with savings"): EDO 2.65% / 2.66%, COI 0.05% / 0.31%, DOS -0.23% / -0.25%, TOZ -0.81% / -0.76%,
ROR 1.46% / 1.49%, DOR 1.80% / 2.07%, TOS 3.18% / 3.18%.

## Sources and method

1. Ministry of Finance, "Podstawowe informacje na temat obligacji detalicznych" (Basic information on retail bonds),
   dane.gov.pl, dataset 805 (licence CC BY 4.0), as of 2026-11-30: series, ISIN, dates, sales, rates by period, margin.
2. The Minister's issue letters (official documents setting the terms of each issue), read by us: early redemption fee,
   basis of the coupon, capitalisation, first-period margin in older issues, letter number, and for TZ the multiplier and the end of sale. Issues newer than the
   Ministry data were added directly from the letters.
3. Statistics Poland, "Miesięczne wskaźniki cen towarów i usług konsumpcyjnych od 1982 r." (Monthly consumer price
   indices since 1982), downloaded 6 November 2026
   (https://stat.gov.pl/obszary-tematyczne/ceny-handel/wskazniki-cen/wskazniki-cen-towarow-i-uslug-konsumpcyjnych-pot-inflacja-/miesieczne-wskazniki-cen-towarow-i-uslug-konsumpcyjnych-od-1982-roku/);
   SHA-256 of the file: ab5bc7d89d3cd53aa288a16d12da678368588a86d05d505de2449728a597dd04.
4. For the 18 TZ series sold before August 2003, whose letters we do not have: Ministry of Finance, annex to the annual report on public debt for 2005, p. 13
   (https://www.gov.pl/attachment/02f71cb3-4a97-43a1-bd63-757a29a28c29), and for TZ0202 and TZ0502 the regulation of 28 April 1998 (Journal of Laws no. 54, item 350).
5. First-period rate of TZ0215: the Ministry interest table, copy of obligacjeskarbowe.pl of 16 November 2012 in the Internet Archive.

Checks (the ten families sold every month): the first-period rate was compared between sources in 1,386 issues and the margin in 902; discrepancies: 0.
Each of the 1,310 fees was checked by a second, independent reading of the letter text (agreeing: 1,310). The series
code and letter number come from the letter heading. The 80 series added in version 2026-12-29 went through a separate, independent review:
about 2,000 values against the Ministry file, the issue letters, the annual debt annexes and the regulation. Where the order dates in the Ministry file and the letter differ, the letter is used (see `uwagi`).

Not included: series whose network sale started before 1999 (55 in the Ministry file) and wholesale bonds. 137 issues have Ministry data only,
without a read letter: 99 of the ten families sold every month, and SP, IR, RS and 18 TZ series. Rates of future periods are not given (they depend on
inflation and interest rates). The dataset describes issue terms; it is not investment advice.

## Licence

CC BY 4.0, except the Statistics Poland readings in wskazniki-gus: Statistics Poland allows copying its files, also
into one's own work, provided the source is given (stat.gov.pl/copyright), and these readings follow its terms, not CC BY 4.0.

## How to cite

Błażewski, R. (2026). Wszystkie obligacje detaliczne Skarbu Państwa od 1999 roku: emisje, oprocentowanie i wyniki serii [All Polish retail
Treasury bonds since 1999: issues, coupon rates and series results] (Version 2026-12-29) [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25745338. Dataset page: https://obrotomierz.pl/dane/obligacje/. Based on Ministry of Finance data (dane.gov.pl, CC BY 4.0), issue letters and Statistics Poland price indices.

Errors in the data: https://obrotomierz.pl/kontakt/
