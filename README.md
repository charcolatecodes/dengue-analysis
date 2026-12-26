# Dengue, Climate and Schools in Singapore	

An interactive Tableau dashboard investigating how climate and dengue incidence relate, and how dengue cases are distributed across Singapore geographically and over the year for the past decade, with policy recommendations for student public health.

## Context

Developed with an ex-colleague in our own time, for the Singapore public service data visual analytics competition 2022, which assessed data storytelling and recommendations. This involved combining data from multiple international and Singapore-based sources, performing data preparation and analysis using Python, and developing an interactive Tableau dashboard to communicate the findings. The entry placed 3rd overall. 

## Key findings

- Global temperature and cumulative dengue cases move together over time, which does not by itself show causation.
- No similarly close relationship appears between temperature and dengue cases in Singapore. Other factors, such as urbanisation creating breeding grounds or COVID keeping more people at home, may play a part.
- Some schools are more exposed to dengue peaks, specific hotspots recur across Singapore, and cases peak between May and July.

## Recommendations

- A reactive approach: monitor identified hotspots closely and frequently
- A proactive approach: focus on areas rising in dengue case rank over the years
- Concentrate anti-dengue efforts on the peak months, May to July

## Dashboard preview

![Dashboard 1: global temperature and dengue cases](screenshots/db1.png)

*Global temperature and rainfall trends across the past century and more recent dengue trends across the world and Southeast Asia.*

![Dashboard 2: Singapore climate patterns](screenshots/db2.png)

*Temperature, rainfall and wind speed in Singapore.*

![Dashboard 3: dengue hotspots and schools](screenshots/db3.png)

*Geographic spread of dengue cases over the past decade, used to identify hotspots and schools more exposed to case peaks.*

![Dashboard 4: dengue by region and month](screenshots/db4.png)

*Dengue cases by region (North, South, East, West) and planning area, and by month across the decade. Highlights the main hotspots and the May-July peak and sets out policy recommendations.*

![Dashboard 5: recommendations and further research](screenshots/db5.png)

*Further recommendations, the link between climate change, and areas for further research.*

## Data sources

The analysis incorporated publicly available information from:
- [NASA: Global Temperature](https://science.nasa.gov/earth/explore/earth-indicators/global-temperature/)
- [Our World in Data: Global Precipitation Anomaly](https://ourworldindata.org/grapher/global-precipitation-anomaly)
- [WHO: Global Dengue Surveillance Dashboard](https://worldhealthorg.shinyapps.io/dengue_global/)
- [Singapore data.gov.sg – Weekly Infectious Disease Bulletin Cases](https://data.gov.sg/datasets/d_ca168b2cb763640d72c4600a68f9909e/view)
-	[Singapore data.gov.sg – Weekly Dengue and Dengue Haemorrhagic Fever Cases](https://data.gov.sg/datasets/d_ac1eecf0886ff0bceefbc51556247015/view)
-	[Singapore data.gov.sg – General information of schools](https://data.gov.sg/datasets/d_688b934f82c1059ed0a6993d2a829089/view)
-	[Singapore NEA – Historical Climate Data](https://data.gov.sg/datasets/d_03bb2eb67ad645d0188342fa74ad7066/view)
-	[Singapore NEA – Dengue Clusters](https://data.gov.sg/datasets?query=dengue&resultId=d_dbfabf16158d1b0e1c420627c0819168)

Data is from public sources, listed above and credited to their publishers. The Tableau workbook is not included in this repository because it embeds extracted data.

## Limitations

- Global temperature and cumulative dengue cases both rise over time, so their relationship shows that they move together, not that one causes the other.
- The explanations for Singapore's pattern (urbanisation, COVID-19) are hypotheses and were not tested in the analysis.
- The analysis uses public data available at the time of the competition (2022) and has not been updated since.
  
## Tools
- Python: data integration, preparation and processing
- Tableau: interactive data visualisation
- Excel/CSV: data sources and intermediate datasets

## Repository structure

```
├── README.md
└── screenshots/
```
