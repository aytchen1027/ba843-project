# Mapping Global Trade: How US Sourcing Shifted After the 2018–2019 Tariffs 

QST843 Big Data Analytics for Business, final project (Team 4).

## Overview

The 2018–2019 US–China tariff escalation barely moved world trade totals, but it changed where the US buys specific goods. This project uses PySpark on Google Cloud Dataproc to analyze **269.9 million product-level trade flows (1995–2024)**. It traces where US dependence on China was concentrated, which suppliers gained, and whether a pre-2018 screen of export mixes would have identified them.

## Key findings

- **Two product chapters drove the decline.** US imports from China fell USD 53.4 billion from 2017 to 2019. Machinery (HS 84) and electrical equipment (HS 85) were 50.4% of 2017 imports but 70.2% of the drop.
- **Dollars fell, kilograms did not.** In those chapters, value fell 14.7% while shipped weight rose 3.2%.
- **Mexico and Vietnam gained, and the gains lasted.** By 2024, Mexico supplied 15.48% of US goods imports, ahead of China at 14.14%. Vietnam's share more than doubled to 4.43%.
- **A pre-2018 export-mix screen would have flagged Vietnam (and South Korea) but missed Mexico.**
- **World totals hide the shift.** World trade dipped only 2.9% in 2019, far less than in 2009 or 2020.

## Data

[CEPII BACI](https://www.cepii.fr/CEPII/en/bdd_modele/bdd_modele_item.asp?id=37), HS92 nomenclature, version V202601. It has one CSV per year from 1995 to 2024, plus the BACI country and product code files. The data is published under the Etalab Open License 2.0 and is **not included in this repo** because of its size.

## Methods

- **Cleaning and storage:** PySpark reads the 30 yearly CSVs, runs validation checks, and writes Parquet partitioned by year.
- **Analysis:** Spark SQL and DataFrame aggregations produce the summary statistics, market shares (window sums), and value vs. weight comparisons.
- **Supplier screen:** k-means clustering and PCA (scikit-learn) on 2015–2017 export profiles by HS chapter.

## Repository contents

| File | Description |
|---|---|
| `QST4-Mapping-Global-Trade.ipynb` | Final notebook with outputs |
| `README.md` | This file |

## How to run

1. Download BACI HS92 V202601 from CEPII and upload the yearly CSVs and code files to a GCS bucket.
2. Set `BUCKET` in the first code cell to your bucket path.
3. Run the notebook top to bottom on a Dataproc cluster with a PySpark kernel. pandas, Matplotlib and scikit-learn are also required.

The first run writes the cleaned Parquet table. Later runs reuse it once the notebook verifies that all 30 years and the expected row count are present.

## Contributors

- Alex Chen
- Tzu-Jen Chen
- Pin-Chen Kuo
- Yawei Li
- Deep Patel

## Acknowledgments

CEPII for the BACI database. Tariff timeline context from Bown, C. P. (2021), *The US–China Trade War and Phase One Agreement*, PIIE Working Paper 21-2. Full references and the generative AI disclosure are at the end of the notebook.
