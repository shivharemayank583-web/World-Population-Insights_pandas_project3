# World Population Dataset (1960–2023)

Historical population data for every country and region in the world, from 1960 to 2023, with region and income-group classifications. The data comes from the World Bank.

## Overview

This dataset gives a long-run view of population trends worldwide. Each row is a country or aggregate, with its total population for every year from 1960 through 2023, plus metadata to group and compare countries by region and income level.

It is useful for demographic analysis, trend visualization, regional comparisons and economic-development studies.

## Data

- **Source:** World Bank
- **Coverage:** 1960–2023, annual
- **Size:** 266 rows, 68 columns

### Tables

**`data_population_world`**: population by year

| Column | Description |
|---|---|
| `country_code` | Unique country identifier |
| `country_name` | Official country name |
| `region` | World Bank region (e.g. Sub-Saharan Africa, East Asia and Pacific, Europe and Central Asia) |
| `income_group` | Low income, Lower middle income, Upper middle income, or High income |
| `n_1960` … `n_2023` | Total population for each year |

**`metadata_countries`**: country-level metadata with region and income-group classifications (266 rows).

> Some rows may be regional or income-group aggregates rather than individual countries. Filter them out before ranking or summing countries.

## Usage

Load the data with pandas:

```python
import pandas as pd

df = pd.read_csv("data_population_world.csv")

# Population of one country over time
india = df[df["country_name"] == "India"].filter(regex="^n_").T
india.columns = ["population"]
india.index = india.index.str.replace("n_", "").astype(int)
print(india.tail())

# Total population by region in 2023
print(df.groupby("region")["n_2023"].sum().sort_values(ascending=False))
```

## Example Questions

- Which regions have grown fastest since 1960?
- How does population growth differ across income groups?
- Which countries have shrinking populations in recent years?

## Also Available On

- Kaggle and Baselight: *World Population From 1960 To 2023*

## Contributing

Issues and pull requests are welcome. Please open an issue first to discuss any major change.

## License

The underlying data is published by the World Bank under its terms of use. Check the World Bank's data licensing before redistributing.

## Credits

- Data: World Bank
- Maintainer: [fredericksalazar](https://github.com/fredericksalazar)
