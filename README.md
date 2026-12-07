# US Utility Electricity Rates: Residential Price per kWh at the 40 Largest Utilities, Monthly since 1990

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24071582.svg)](https://doi.org/10.5281/zenodo.24071582)

What homes actually paid per kWh, all charges in, at the 40 biggest electric utilities in the United States, every month since January 1990, with the monthly bill, the kWh used, outages, rooftop solar, who supplies the homes and the counties served. Each utility comes with a link to its official tariff or rates page, and the 16 utilities in retail-choice states come with their default supply price (the "price to compare") and its history since 2017.

The prices are built from the returns each utility files with the US Energy Information Administration (EIA), merged across mergers and renamings so that each utility is one continuous series under today's name. EIA publishes the same numbers year by year, under whatever name a utility used at the time.

**Version 2026.12.07** · EIA data to September 2026 · Licence CC BY 4.0 · By [Jeremiah Say](https://orcid.org/0009-0009-2025-7691), GreenCalculus

## Where to get it

| Copy | Link | Use it for |
|---|---|---|
| Zenodo, always the latest version | <https://doi.org/10.5281/zenodo.24071582> | Citing the dataset |
| Zenodo, this version only | <https://doi.org/10.5281/zenodo.24914147> | Citing the exact files you used |
| GitHub | <https://github.com/greencalculus/us-utility-electricity-rates> | Code, issues, file history |
| Live pages, updated each month EIA publishes | <https://greencalculus.com/data/utility-rates/> | Charts, a bill check, county finder |
| Live CSV, latest 12 months for all 40 | <https://greencalculus.com/wp-content/uploads/gc-data/utility-rates/csv/utility-rates-latest.csv> | Always-current figures |
| Live CSV, one utility | `https://greencalculus.com/wp-content/uploads/gc-data/utility-rates/csv/utilities/<utility>.csv` (for example [peco.csv](https://greencalculus.com/wp-content/uploads/gc-data/utility-rates/csv/utilities/peco.csv)) | Every month for one utility |

The archive on Zenodo is frozen at each version. The live pages and live CSVs move on as EIA publishes each new month, so they can be ahead of the version you cite.

## New in version 2026.12.07

- **Official tariff link for all 40 utilities** (`utility-official-tariffs.csv`): the tariff, rate book or rates page each utility page cites, with the date we last read filed figures from it where we recorded one. The previous version had filed rates for 3 utilities.
- **Default supply prices in retail-choice states** (`price-to-compare-current.csv`, `price-to-compare-history.csv`): 20 default-service areas at 16 utilities in Pennsylvania, Illinois, Maryland, New Jersey, Ohio, Massachusetts, Connecticut and New York, with when each price holds, what it covers and the next known change. These are the figures behind [Compare electricity rates](https://greencalculus.com/data/compare-electricity-rates/).
- **What switchers paid, from state reports** (`supplier-switching-state-reports.csv`): the Illinois, Massachusetts and Connecticut counts of what homes on a competitive supplier paid above the default price.
- **EIA data to September 2026**, up from August 2026. September is preliminary.
- `source/tariffs-checked.json` now holds the tariff and plan figures behind all 39 utility pages that use them (Reliant has none: it is a Texas retail provider with no tariff).

## The 40 utilities

Each name links to its GreenCalculus page, with charts, the bill line by line and the rate history. The last column links to the utility's own official source.

<!-- pages -->
| Rank by homes | Utility page | States | Price per kWh, latest 12 months | Official tariff or rates page |
|---|---|---|---|---|
| 1 | [FPL (Florida Power & Light)](https://greencalculus.com/data/fpl-electricity-rates/) | FL | 14.7¢ | [FPL tariff, Section 8: rate schedules (PDF)](https://www.fpl.com/rates/pdf/electric-tariff-section8.pdf) |
| 2 | [PG&E (Pacific Gas and Electric)](https://greencalculus.com/data/pge-electricity-rates/) | CA | 33.8¢ | [PG&E electric rate schedules](https://www.pge.com/tariffs/en/rate-information/electric-rates.html) |
| 3 | [Southern California Edison (SCE)](https://greencalculus.com/data/sce-electricity-rates/) | CA | 31.7¢ | [SCE tariff books](https://www.sce.com/regulatory/tariff-books) |
| 4 | [ComEd (Commonwealth Edison)](https://greencalculus.com/data/comed-electricity-rates/) | IL | 19.4¢ | [ComEd current rates and tariffs](https://www.comed.com/current-rates-tariffs) |
| 5 | [Con Edison](https://greencalculus.com/data/con-edison-electricity-rates/) | NY | 38.5¢ | [Con Edison electric tariff, PSC No. 10](https://www.coned.com/-/media/files/coned/documents/rates/electric/psc-10/electric-tariff.pdf) |
| 6 | [Duke Energy Carolinas](https://greencalculus.com/data/duke-energy-carolinas-electricity-rates/) | NC, SC | 14.1¢ | [Duke Energy Carolinas North Carolina Schedule RS (PDF)](https://www.duke-energy.com/-/media/pdfs/for-your-home/rates/electric-nc/ncschedulers.pdf) |
| 7 | [Dominion Energy (Virginia and North Carolina)](https://greencalculus.com/data/dominion-energy-electricity-rates/) | VA, NC | 17.2¢ | [Dominion Energy Virginia residential rates and tariffs](https://www.dominionenergy.com/virginia/rates-and-tariffs/residential-rates) |
| 8 | [Georgia Power](https://greencalculus.com/data/georgia-power-electricity-rates/) | GA | 16.6¢ | [Georgia Power Rate R-31, residential service (PDF)](https://www.georgiapower.com/content/dam/georgia-power/pdfs/tariffs/r.pdf) |
| 9 | [DTE Energy (DTE Electric)](https://greencalculus.com/data/dte-energy-electricity-rates/) | MI | 22.1¢ | [DTE Electric rate book](https://www.dteenergy.com/content/dam/dteenergy/deg/website/common/service-and-price/rate-cards/DTEElectricRateBook.pdf) |
| 10 | [PSE&G (Public Service Electric and Gas)](https://greencalculus.com/data/pseg-electricity-rates/) | NJ | 26.1¢ | [PSE&G electric tariffs](https://nj.pseg.com/aboutpseg/regulatorypage/electrictariffs) |
| 11 | [PacifiCorp (Rocky Mountain Power and Pacific Power)](https://greencalculus.com/data/pacificorp-electricity-rates/) | UT, OR, WY, WA, ID, CA | 14.4¢ | [Rocky Mountain Power Utah rates and tariffs (PacifiCorp also serves OR, WY, WA, ID, CA)](https://www.rockymountainpower.net/about/rates-regulation/utah-rates-tariffs.html) |
| 12 | [Duke Energy Florida](https://greencalculus.com/data/duke-energy-florida-electricity-rates/) | FL | 16.8¢ | [Duke Energy Florida rates and tariffs (Rate RS-1)](https://www.duke-energy.com/home/billing/rates?jur=FL01) |
| 13 | [FirstEnergy Pennsylvania (Met-Ed, Penelec, Penn Power, West Penn Power)](https://greencalculus.com/data/firstenergy-pennsylvania-electricity-rates/) | PA, NY | 20.6¢ | [FirstEnergy Pennsylvania retail tariff (PDF)](https://www.firstenergycorp.com/content/dam/customer/Customer%20Choice/Files/PA/tariffs/fe-pa-retail-tariff.pdf) |
| 14 | [Consumers Energy](https://greencalculus.com/data/consumers-energy-electricity-rates/) | MI | 21.9¢ | [Consumers Energy electric rate book](https://www.consumersenergy.com/-/media/CE/Documents/rates/electric-rate-book.pdf) |
| 15 | [Reliant Energy](https://greencalculus.com/data/reliant-electricity-rates/) | TX | 18.4¢ | [Power to Choose (Public Utility Commission of Texas): Reliant is a retail provider, priced per plan](https://www.powertochoose.org/) |
| 16 | [PECO](https://greencalculus.com/data/peco-electricity-rates/) | PA | 19.6¢ | [PECO current electric rates and tariff](https://www.peco.com/my-account/my-dashboard/rates-tariffs/electric-service/current-electric) |
| 17 | [National Grid New York (Niagara Mohawk)](https://greencalculus.com/data/national-grid-new-york-electricity-rates/) | NY | 23.6¢ | [National Grid NY tariff, NY Department of Public Service electronic tariff system](https://ets.dps.ny.gov/ets_web/search/searchShortcutEffective.cfm?serviceType=ELECTRIC) |
| 18 | [Duke Energy Progress](https://greencalculus.com/data/duke-energy-progress-electricity-rates/) | NC, SC | 16.2¢ | [Duke Energy Progress rates](https://www.duke-energy.com/home/billing/de-progress-rates) |
| 19 | [TXU Energy](https://greencalculus.com/data/txu-energy-electricity-rates/) | TX | 19.4¢ | [Power to Choose (Public Utility Commission of Texas): TXU Energy is a retail provider, priced per plan](https://www.powertochoose.org/) |
| 20 | [Xcel Energy Minnesota (Northern States Power)](https://greencalculus.com/data/xcel-energy-minnesota-electricity-rates/) | MN, SD, ND | 16.8¢ | [Xcel Energy Minnesota electric rate book](https://www.xcelenergy.com/company/rates_and_regulations/rates/rate_books) |
| 21 | [LADWP (Los Angeles Department of Water and Power)](https://greencalculus.com/data/ladwp-electricity-rates/) | CA | 28.2¢ | [LADWP residential electric rates](https://www.ladwp.com/account/customer-service/electric-rates/residential-rates) |
| 22 | [Xcel Energy Colorado (Public Service Company of Colorado)](https://greencalculus.com/data/xcel-energy-colorado-electricity-rates/) | CO | 17.0¢ | [Xcel Energy Colorado electric rate book](https://www.xcelenergy.com/company/rates_and_regulations/rates/rate_books) |
| 23 | [SDG&E (San Diego Gas & Electric)](https://greencalculus.com/data/sdge-electricity-rates/) | CA | 48.6¢ | [SDG&E current and effective tariffs](https://www.sdge.com/rates-and-regulations/current-and-effective-tariffs) |
| 24 | [AEP Ohio (Ohio Power)](https://greencalculus.com/data/aep-ohio-electricity-rates/) | OH | 20.5¢ | [AEP Ohio tariff book (PDF)](https://www.aepohio.com/lib/docs/ratesandtariffs/Ohio/November_2026_Ohio_Power_Tariff_Book.pdf) |
| 25 | [Alabama Power](https://greencalculus.com/data/alabama-power-electricity-rates/) | AL | 18.1¢ | [Alabama Power Rate FD, family dwelling (PDF)](https://www.alabamapower.com/content/dam/alabama-power/pdfs-docs/Rates/fd.pdf) |
| 26 | [PPL Electric Utilities](https://greencalculus.com/data/ppl-electric-electricity-rates/) | PA | 20.1¢ | [PPL Electric tariff, Pa. P.U.C. No. 202 (PDF)](https://www.pplelectric.com/site/-/media/PPLElectric/At-Your-Service/Docs/Current-Electric-Tariff/2026/October/402master4_posted-10-2-26.pdf) |
| 27 | [APS (Arizona Public Service)](https://greencalculus.com/data/aps-electricity-rates/) | AZ | 17.1¢ | [APS rate schedules](https://www.aps.com/en/Utility/Regulatory-and-Legal/Rates-Schedules-and-Adjustors) |
| 28 | [Eversource Massachusetts (NSTAR Electric)](https://greencalculus.com/data/eversource-massachusetts-electricity-rates/) | MA | 19.8¢ | [Eversource Massachusetts delivery and supply rates](https://www.eversource.com/residential/account-billing/manage-bill/about-your-bill/rates-tariffs/electric-delivery-rates) |
| 29 | [National Grid Massachusetts (Massachusetts Electric)](https://greencalculus.com/data/national-grid-massachusetts-electricity-rates/) | MA | 34.2¢ | [National Grid Massachusetts Basic Service rates for residential customers, from 1 August 2026 (PDF)](https://www.nationalgridus.com/media/pdfs/billing-payments/electric-rates/ma/resitable.pdf) |
| 30 | [BGE (Baltimore Gas and Electric)](https://greencalculus.com/data/bge-electricity-rates/) | MD | 22.2¢ | [BGE electric rates and tariffs](https://www.bge.com/my-account/my-dashboard/rates-tariffs/electric-service-rates-tariffs) |
| 31 | [Eversource Connecticut (Connecticut Light & Power)](https://greencalculus.com/data/eversource-connecticut-electricity-rates/) | CT | 26.7¢ | [Eversource Connecticut Rate 1, residential (PDF)](https://www.eversource.com/docs/default-source/rates-tariffs/ct-electric/rate-1-ct.pdf) |
| 32 | [Puget Sound Energy](https://greencalculus.com/data/puget-sound-energy-electricity-rates/) | WA | 19.9¢ | [Puget Sound Energy electric tariffs and rules](https://www.pse.com/en/pages/rates/electric-tariffs-and-rules) |
| 33 | [Ameren Missouri (Union Electric)](https://greencalculus.com/data/ameren-missouri-electricity-rates/) | MO | 14.2¢ | [Ameren Missouri residential electric rates (tariff sheets)](https://www.ameren.com/missouri/residential/rates) |
| 34 | [SRP (Salt River Project)](https://greencalculus.com/data/srp-electricity-rates/) | AZ | 13.9¢ | [SRP Basic price plan (SRP is a public power district; its board sets prices)](https://www.srpnet.com/price-plans/residential-electric/basic) |
| 35 | [Ameren Illinois](https://greencalculus.com/data/ameren-illinois-electricity-rates/) | IL | 17.4¢ | [Ameren Illinois electric rates](https://www.ameren.com/illinois/residential/rates/electric-rates) |
| 36 | [We Energies (Wisconsin Electric Power)](https://greencalculus.com/data/we-energies-electricity-rates/) | WI | 21.3¢ | [We Energies Wisconsin electric rate book, Volume 19 (PDF)](https://www.we-energies.com/pdfs/etariffs/wisconsin/elecrateswi.pdf) |
| 37 | [JCP&L (Jersey Central Power & Light)](https://greencalculus.com/data/jcpl-electricity-rates/) | NJ | 19.4¢ | [JCP&L New Jersey tariffs (FirstEnergy)](https://www.firstenergycorp.com/customer_choice/new_jersey/new_jersey_tariffs.html) |
| 38 | [PSEG Long Island (Long Island Power Authority)](https://greencalculus.com/data/pseg-long-island-electricity-rates/) | NY | 27.8¢ | [LIPA Tariff for Electric Service, October 2026 edition (PDF)](https://www.lipower.org/wp-content/uploads/2026/10/LIPA-Tariff-October-2026-linked.pdf) |
| 39 | [Entergy Louisiana](https://greencalculus.com/data/entergy-louisiana-electricity-rates/) | LA | 12.5¢ | [Entergy Louisiana tariffs (Schedule RS and riders)](https://www.entergylouisiana.com/residential/ell-tariffs) |
| 40 | [Ohio Edison (FirstEnergy)](https://greencalculus.com/data/ohio-edison-electricity-rates/) | OH | 17.8¢ | [Ohio Edison tariff, P.U.C.O. No. 11 (PDF)](https://www.firstenergycorp.com/content/dam/customer/Customer%20Choice/Files/Ohio/tariffs/OE-2026-Electric-Service.pdf) |
<!-- /pages -->

Prices are EIA's revenue from homes divided by kWh sold to them over the latest 12 months. For Eversource Massachusetts, read the known data issue below first.

## Latest figures

<!-- figures -->
Data to **2026-09** (preliminary). Over the latest 12 months the 40 utilities ran from **12.5¢** per kWh (Entergy Louisiana) to **48.6¢** (SDG&E (San Diego Gas & Electric)); the US average was **18.1¢**.

| Rank by homes | Utility | Price per kWh | Bill a month | Homes served |
|---|---|---|---|---|
| 1 | FPL (Florida Power & Light) | 14.7¢ | $165 | 5,337,118 |
| 2 | PG&E (Pacific Gas and Electric) | 33.8¢ | $156 | 5,055,556 |
| 3 | Southern California Edison (SCE) | 31.7¢ | $177 | 4,627,247 |
| 4 | ComEd (Commonwealth Edison) | 19.4¢ | $116 | 3,753,924 |
| 5 | Con Edison | 38.5¢ | $151 | 3,088,999 |
| 6 | Duke Energy Carolinas | 14.1¢ | $145 | 2,543,170 |
| 7 | Dominion Energy (Virginia and North Carolina) | 17.2¢ | $183 | 2,517,958 |
| 8 | Georgia Power | 16.6¢ | $167 | 2,480,484 |
| 9 | DTE Energy (DTE Electric) | 22.1¢ | $139 | 2,078,328 |
| 10 | PSE&G (Public Service Electric and Gas) | 26.1¢ | $149 | 2,072,339 |
<!-- /figures -->

## Files

<!-- files -->
| File | Rows | What it holds |
|---|---|---|
| `utilities.csv` | 40 | The 40 utilities |
| `utility-electricity-prices-latest.csv` | 40 | Latest 12 months for each utility |
| `utility-electricity-prices-monthly.csv` | 16,634 | Every month since 1990 |
| `utility-electricity-prices-annual.csv` | 1,416 | Every year since 1990 |
| `utility-prices-by-state.csv` | 49 | Latest 12 months, by state served |
| `utility-outages.csv` | 491 | Outages since 2013 |
| `utility-rooftop-solar.csv` | 476 | Net-metered home solar since 2013 |
| `utility-supply-split.csv` | 998 | Who supplies the homes |
| `utility-service-counties.csv` | 1,502 | Counties served |
| `us-and-state-prices-annual.csv` | 1,872 | US and state yearly price |
| `utility-official-tariffs.csv` | 40 | Official tariff or rates page for each utility |
| `price-to-compare-current.csv` | 20 | Default supply price (price to compare) for 20 service areas at 16 utilities in 8 retail-choice states |
| `price-to-compare-history.csv` | 1,577 | Price to compare by month since 2017, one row for each month in the published record (a month the record skips has no row) |
| `supplier-switching-state-reports.csv` | 3 | What homes on a competitive supplier paid above the default price, from state reports |
<!-- /files -->

Also here: `source/utility-rates.json` (the EIA tables above, in one file), `source/tariffs-checked.json` (filed rates read from each utility's schedules, with the date checked), `source/official-tariffs.json` (the official links), `source/price-to-compare.json` (the default supply prices), `source/*.csv.gz` (the frozen EIA extracts), `scripts/` (the code that made them), `datapackage.json` (every field described, in Frictionless Data format).

## How to read the price

- **Price = revenue from homes ÷ kWh sold to them.** It includes energy, delivery, fixed charges, riders and credits. It is not any single rate on a tariff, and no household pays exactly this.
- **It covers only homes buying power from the utility itself.** In retail-choice states and community choice areas, other homes pay the utility for delivery only. `utility-supply-split.csv` shows how many, and the delivery-only price is in the latest table. Compare with care.
- **The price to compare is a different number.** It is only the supply part of the bill, the part a competitive supplier would replace. To judge a supplier offer, set it against the price to compare, not against the all-in price.
- **12-month figures sum revenue and kWh** over the months EIA has published, and `months_in_window` says how many that is.
- **Months of the newest year are EIA preliminary figures** and can be revised. We never edit a month EIA published.

## Method and limits

- Monthly series: Form EIA-826 and its successor EIA-861M, residential sector, by utility and state. Excludes EIA's adjustment rows, state totals and behind-the-meter rows.
- Merged companies: a month is the utility's own row plus its predecessors' rows, in the states it serves today. `utilities.csv` lists the EIA numbers used.
- Yearly survey (EIA-861) fills years a utility was missing from the monthly sample (`source = a` in the annual table). SDG&E is absent from the monthly sample for 1993 to 2000.
- Reliant and TXU Energy, Texas retail providers, appear only in the yearly data, from 2002. They have no monthly file.
- A one-month customer-count slip is blanked in the bill and kWh columns when it differs more than 40% from both neighbours, which agree with each other. Price is unaffected.
- Outages are as each utility reported them to EIA; utilities using other standards than IEEE 1366 are marked.
- County lists come from EIA-861 Service Territory. A listed county may be served only in part.
- Inflation adjustment: BLS CPI-U, all items, US city average.
- Official links are the source each live utility page cites as official, read from the published pages on 7 December 2026. Some utilities publish one tariff PDF; others publish a rates page that links many schedules, and the `kind` column says which. duke-energy.com refuses some visitors outside the US; the Internet Archive keeps copies, and one is linked for Duke Energy Florida.
- Default supply prices come from each utility's filings or rates page, or the state's official shopping site, and cover homes on standard residential service. In Pennsylvania, Illinois, Maryland and New Jersey the price includes transmission; in Ohio, Massachusetts and Connecticut it covers generation only; in New York it is the month's market supply charge and changes every month. The `covers` column says which. Tiers and summer prices are in the `note` column.
- The state switching counts are each state's own figures (the Citizens Utility Board's review of Illinois Commerce Commission data, the Massachusetts Attorney General, Connecticut's Office of Consumer Counsel). We copy them as published; they use different periods and methods, so do not add them up.

## How it is checked

- Every EIA month is kept exactly as EIA published it. Corrections to EIA's data are not made here; known problems are flagged in `data-quality-flags.csv`.
- Filed rates and default supply prices come from the utility's or regulator's own documents, or the state's official shopping site, never from a third-party price site. Figures are extracted from the filed PDFs where possible rather than typed, and each set carries the date it was read.
- The build of the default supply prices stops unless each current price equals the figure shown on the live utility page, so the dataset and the pages cannot disagree.
- `build.py` rebuilds every table from the files in `source/`, with the Python standard library only.

## Known data issue: Eversource Massachusetts (NSTAR Electric, EIA ID 54913)

From January 2025 the residential price EIA publishes for NSTAR Electric does not match the company's filed rates. Eversource's filed rates from 1 September 2026 are 17.323¢ supply plus 18.635¢ delivery in eastern Massachusetts, 35.958¢ before a $10 monthly charge, while EIA shows 19.8¢ for the 12 months to September 2026. In EIA-861 the gap between the Basic Service price and the delivery-only price fell from 13.6¢ in 2024 to 1.4¢ in 2025.

This archive keeps EIA's figures unedited. Do not use this utility's prices from 2025-01 onward as an all-in price. The affected range is listed in `data-quality-flags.csv`. Our reading is that reported Basic Service revenue stopped including supply; that is an inference and EIA has not confirmed it.

## Who made it

Compiled by Jeremiah Say ([ORCID 0009-0009-2025-7691](https://orcid.org/0009-0009-2025-7691)) for [GreenCalculus](https://greencalculus.com/about/), which publishes open energy and emissions data with the sources shown. We do not sell electricity plans, link to suppliers or take commission from switching sites.

Found an error? Open an issue on [GitHub](https://github.com/greencalculus/us-utility-electricity-rates/issues) or write through the [contact page](https://greencalculus.com/contact/). Corrections are made in a new version, listed below, and dated on the live page. How GreenCalculus checks and corrects its data: [governance](https://greencalculus.com/governance/) and [changelog](https://greencalculus.com/changelog/).

Related: [electricity rates by state](https://greencalculus.com/data/electricity-rates-by-state/) · [average electric bill by state](https://greencalculus.com/data/average-electric-bill-by-state/) ([dataset, DOI 10.5281/zenodo.24067456](https://doi.org/10.5281/zenodo.24067456)) · [compare electricity rates](https://greencalculus.com/data/compare-electricity-rates/)

## Rebuild

`python3 build.py` rebuilds every CSV, `datapackage.json` and the tables in this README from `source/`. `scripts/build-utility-rates-data.py` builds `source/utility-rates.json` from the frozen files plus EIA's current-year EIA-861M workbooks and BLS CPI; `scripts/freeze-history.py` and `scripts/freeze-annual.py` made the frozen files from EIA's published workbooks.

## Cite

> Say, J. (2026). *US Utility Electricity Rates: Residential Price per kWh at the 40 Largest Utilities, Monthly since 1990* (Version 2026.12.07) [Data set]. GreenCalculus. https://doi.org/10.5281/zenodo.24914147

To cite whichever version is newest, use `10.5281/zenodo.24071582`. See `CITATION.cff`.

## Version history

| Version | Date | DOI | What changed |
|---|---|---|---|
| 2026.12.07 | 7 Dec 2026 | [10.5281/zenodo.24914147](https://doi.org/10.5281/zenodo.24914147) | Official tariff links for all 40 utilities; default supply prices and their history in 8 retail-choice states; state switching counts; EIA data to September 2026 |
| 2026.11.09.2 | 9 Nov 2026 | [10.5281/zenodo.24072524](https://doi.org/10.5281/zenodo.24072524) | Flagged Eversource Massachusetts EIA figures from January 2025 (`data-quality-flags.csv`) |
| 2026.11.09.1 | 9 Nov 2026 | [10.5281/zenodo.24071608](https://doi.org/10.5281/zenodo.24071608) | README: removed two lines the data did not support |
| 2026.11.09 | 9 Nov 2026 | [10.5281/zenodo.24071583](https://doi.org/10.5281/zenodo.24071583) | First release: 40 utilities, monthly since 1990, EIA data to August 2026 |

## Licence

This compilation is licensed [CC BY 4.0](LICENSE): reuse it freely, with credit to GreenCalculus. The underlying EIA and BLS data are US government works in the public domain. Filed rates, official links and default supply prices are facts from public filings and official pages; check the utility's own schedule before relying on one, because utilities change them.
