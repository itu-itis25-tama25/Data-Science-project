# The Price of Longevity
T3 · Income, health spending and life expectancy across countries · Fall 2026–27

Hussein Tama (150250902) and Valbona Grabovaj (150250931)

## 2. Research questions
1. How does GDP per capita (constant PPP international dollars) relate to life expectancy (years) in 2019, including across GDP quartiles?
2. Which has the strongest rank correlation with life expectancy in 2019: GDP per capita, health spending per capita (current PPP international dollars), or health spending as a percentage of GDP?
3. Which five economies have the highest and lowest life expectancy relative to a log-income fit in 2019?
4. How did average life expectancy change in 2020, 2021 and 2023 relative to 2019, and how many economies reached their baseline by 2023?

Q1–Q3 combine both sources.

## Data and attribution
The included files were retrieved from the [team repository](https://github.com/itu-itis25-tama25/Data-Science-project/tree/main/data/raw) on 30 December 2026. The project download history points to 25 December 2026 for the original source downloads. Use the bundled snapshots to replicate the results. Later releases may revise historical data.

World Bank, World Development Indicators, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The CSV exports include indicator definitions, source organizations and economy metadata. The two spending indicators draw on the WHO Global Health Expenditure Database.

- [NY.GDP.PCAP.PP.KD](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.KD) measures economic output per person at constant 2021 purchasing power. It serves as an income proxy.
- [SH.XPD.CHEX.PP.CD](https://data.worldbank.org/indicator/SH.XPD.CHEX.PP.CD) measures current health spending per person in current international dollars. Compare purchasing power within 2019.
- [SH.XPD.CHEX.GD.ZS](https://data.worldbank.org/indicator/SH.XPD.CHEX.GD.ZS) measures health spending relative to economic output, distinguishing resource share from absolute spending.
- [Life expectancy](https://ourworldindata.org/grapher/life-expectancy), Our World in Data, Dattani, Rodés-Guirao, Ritchie, Ortiz-Ospina and Roser. The annual outcome allows comparison across the pandemic period. The series incorporates UN World Population Prospects 2024 and historical sources. OWID material is [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with upstream terms applying to third-party data.

## Reproduce
Open project.html to read the executed notebook. To run the analysis in Codespaces, open the folder containing project.ipynb and data. Use Python 3.12 (tested) in a new environment.

    python3.12 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

In VS Code, install the Python and Jupyter extensions. Select the .venv kernel, restart it, run all cells and save. To refresh the HTML choose Export > HTML in the notebook menu. If prompted, install nbconvert with python -m pip install nbconvert.

The notebook uses the local files without network calls. Charts use Matplotlib. The life expectancy table defines the sample. World Bank metadata identifies 217 eligible economies, of which 216 match the life expectancy file. The Channel Islands code has no corresponding OWID observation. The output data/processed/country_year.csv has 5,184 distinct pairs across 2000–2023. Country names come from OWID. Missing financial values stay blank. The 2019 comparisons use 186 complete observations. The four-year comparison uses 216 economies.

## AI use
ChatGPT and Codex supported setup, code, analytical choices, interpretation and presentation. See AI_usage.md for corrections and verification. The supplied conversation exports are in conversations/Hussein.
