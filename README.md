<p align="center">
  <img src="assets/cover.png" alt="Cover: a relief map of Italy with coloured regions" width="100%" />
</p>

# COVID-19 in Italy: Phase 2 Dataset

Data on the COVID-19 epidemic in the Italian regions from November 2020 to May 2021, collected in one place and described in English.

The repository helps to answer two questions: how well did the different restrictions slow down the epidemic, and how good were the indicators used to decide them? It is meant especially for people who do not speak Italian, because many of the original sources are only in Italian.

## Datasets

| Folder | Content | Source | Description |
| --- | --- | --- | --- |
| [`daily_region_data`](daily_region_data) | Daily cases, deaths, hospitalizations and more, by region | Civil Protection | [DAILY_DATA.md](daily_region_data/DAILY_DATA.md) |
| [`region_colors`](region_colors) | Restrictions in force in each region, by day | Official Gazette | [REGIONS_RESTRICTIONS.md](region_colors/REGIONS_RESTRICTIONS.md) |
| [`reports_ISS`](reports_ISS) | Risk indicators from the weekly reports | ISS | [INDICATORS.md](reports_ISS/INDICATORS.md) |
| [`mortality`](mortality) | Deaths by province and month | ISTAT | [Below](#4-deaths) |
| [`population_stats`](population_stats) | Population of provinces and regions | | [Below](#5-population) |

We used these data for a first analysis. You can read the results in [RESULTS.md](results/RESULTS.md).

ISS is the Italian National Institute of Health, and ISTAT is the Italian National Institute of Statistics.

### 1. Daily data by region

Daily values such as new cases, deaths and hospitalizations. You can use them to study how the epidemic changed over time.

### 2. Restrictions

Two datasets with the restrictions in each region, from 6 November 2020 to 16 May 2021.

From November 2020, each region was assigned a colour, or "zone". The choice depended on the number of new cases, the pressure on hospitals and many other indicators, listed in [INDICATORS.md](reports_ISS/INDICATORS.md). The strategy was prepared in October 2020 by the Ministry of Health and the ISS, and it is described in [this document](COVID%2019_%20strategy_ISS_MoH.pdf).

From the lightest to the strictest, the zones are white, yellow, orange and red.

<p align="center">
  <img src="results/images/zones_restrictions.png" alt="Main restrictions in the white, yellow, orange and red zones" />
</p>

<details>
<summary>Restrictions in each zone, in detail</summary>

The rules changed over time. This table refers to the period covered by the datasets.

| | White | Yellow | Orange | Red |
| --- | --- | --- | --- | --- |
| **Curfew** | 11:30 pm to 5 am | 11 pm to 5 am | 11 pm to 5 am | 10 pm to 5 am |
| **Travel** | Free, also to nearby white regions | Within the region. Travel between yellow regions was allowed until mid-December 2020, and again from 26 April 2021 | Within the municipality. From towns with fewer than 5,000 inhabitants, up to 30 km away | Only for work, study or health, even within the municipality |
| **Schools** | Open when possible | Elementary and middle schools open, high schools at 50% | Same as yellow | Open up to the first year of middle school. High schools and universities at home |
| **Public transport** | Half capacity | Half capacity | Half capacity | |
| **Restaurants** | Open until 11 pm, bars until 9 pm | Open until 6 pm, with up to four people per table unless they live together. Takeaway and delivery until 11 pm | Only takeaway and delivery, until 11 pm | Closed. Takeaway until 10 pm, delivery always allowed |
| **Shops** | Open | Shopping malls closed on weekends | Same as yellow | Closed, except for essential goods such as food, medicines and newspapers |
| **Culture and sport** | Museums open on weekends | Theatres and cinemas closed | Same as yellow | Outdoor exercise only alone and close to home |

In the white and yellow zones, gyms, theatres, cinemas and cultural centres were allowed to reopen gradually, but this did not happen in the period of the datasets.

Current information is on the [website of the Ministry of Health](http://www.salute.gov.it/portale/nuovocoronavirus/dettaglioFaqNuovoCoronavirus.jsp?lingua=english&id=230#11).

</details>

### 3. Risk indicators

Every week the ISS publishes a report with the indicators used to choose the restrictions in each region. They include the reproduction number Rt, the hospitalizations and the ability to trace contacts. Together they describe how the epidemic is evolving, how far it has spread and how well the health system can respond.

The [original reports](https://www.iss.it/monitoraggio-settimanale) are PDF files in Italian. Here you find one CSV file per report, from number 27 (15 November 2020) to number 53 (16 May 2021).

### 4. Deaths

[`deaths_S2.csv`](mortality/deaths_S2.csv) compares the deaths in 2020 with the average of 2015-2019, by province and month. It contains:

- the ISTAT code and the name of the province;
- the average deaths in each month of 2015-2019;
- the deaths in each month of 2020;
- the deaths identified as COVID-19 cases, for the second half of 2020.

### 5. Population

- [`provinces_population.csv`](population_stats/provinces_population.csv): code, name and population of each province, and its share of the Italian population.
- [`regions_population.csv`](population_stats/regions_population.csv): population, area, density, and number of towns and provinces of each region.

You can also use these files to match provinces with their regions. The two autonomous provinces of Trento and Bolzano together form the region Trentino-Alto Adige, and `regions_population.csv` reports the whole region.

## Sources

- [Official Gazette of the Italian Republic](https://www.gazzettaufficiale.it/home)
- [ISS](https://www.iss.it/web/iss-en)
- [ISTAT](https://www.istat.it/en/archivio/240106)
- [Civil Protection Department](https://github.com/pcm-dpc)

## Authors

- Marco Cosentino Lagomarsino\* (University of Milan and IFOM Foundation, Milan)
- Matteo Citterio (University of Milan)
- Marco Gherardi (University of Milan)
- Dave Parmegiani (University of Milan)
- Nicole Zattarin\*\* (University of Milan)

\* marco.cosentino-lagomarsino@ifom.eu

\*\* nicole.zattarin@gmail.com

The repository is the outcome of the Computational Physics Laboratory course, held from March to May 2021 at the Physics Department of the University of Milan. The teachers were Marco Cosentino Lagomarsino and Marco Gherardi. The supervisors of the data challenge were Federico Bassetti, Fabrizio Capuani, Pietro Cicuta and Jacopo Grilli. [This preprint](https://arxiv.org/abs/2104.09394) describes the 2020 edition of the course.

## License

Released under the [Apache License 2.0](LICENSE).
