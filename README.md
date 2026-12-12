# Indonesia Household Digital Utilization Gap (Susenas March 2024)

Exploratory Data Analysis (EDA) on household digital access and economic utilization across 38 provinces in Indonesia (**343,479 households**, representing **72.7 million weighted households** from BPS Susenas March 2024).

## Key Findings
* **Access vs. Economic Utilization:** 92.9% of households own a mobile phone and 89.8% access the internet, yet only 17.8% use e-commerce and 18.7% use fintech.
* **Adoption Bottleneck:** 50.4% of households (54.8% in rural areas) stop at *Internet + Social Media* without progressing to digital transactions.
* **Urban-Rural & Provincial Gap:** Urban e-commerce adoption (25.0%) is more than 3x rural adoption (7.4%); provincial e-commerce ranges from DKI Jakarta (46.5%) to Papua Pegunungan (0.2%).
* **Non-Linear Threshold:** Applying Tukey's Resistant Line and a `log(Y)` transformation (*Bulging Rule*) increases provincial linear fit from $R^2 = 24.2\%$ to $72.8\%$.

## Repository Structure
```text
├── data/
│   └── final/
│       └── data_dictionary.xlsx     # Variable documentation (CSV auto-downloads from Google Drive)
├── notebooks/
│   ├── 01_eda_python.ipynb          # Full Python EDA (choropleth map, 38-province dumbbell, Q1-Q10)
│   └── 01_eda_r.Rmd                 # Core R Markdown EDA (Q1-Q10)
├── reports/
│   ├── figures/                     # Exported static EDA charts (PNG)
│   ├── data_management/             # Quarto data preparation pipeline
│   └── panduan_data_dan_materi.html # Standalone HTML documentation
├── .gitignore
└── README.md
```

## How to Run
1. Open `notebooks/01_eda_python.ipynb` (Jupyter, VS Code, or Google Colab) or `notebooks/01_eda_r.Rmd` (RStudio).
2. Run all cells. Because `data_final.csv` (140 MB) exceeds GitHub's file size limit, both notebooks automatically download the dataset from Google Drive when not found locally in `data/final/`.
3. *(Optional for the 3-stage Indonesia map in Python)* Install `geopandas` (`pip install geopandas`); the 38-province GeoJSON downloads automatically from Google Drive.

## References
1. Chabsah, I. R., & Falianty, T. A. (2026). *Jurnal Dinamika Ekonomi Pembangunan*, 9(1), 73-90. https://doi.org/10.14710/jdep.9.1.73-90
2. Rajagukguk, W., Adolf, B. H., & Medyawanti, P. (2024). *Population and Economics*, 8(2), 82-96. https://doi.org/10.3897/popecon.8.e108914
3. Setyanti, A. M., Khoiruddin, M. A., & Finuliyah, F. (2025). *Neo Journal of Economy and Social Humanities (NEJESH)*, 4(2), 209-224. https://doi.org/10.56403/nejesh.v4i2.261
4. Wati, D. A. R., Čaplánová, A., & Darmo, Ľ. (2024). *Statistika: Statistics and Economy Journal*, 104(2), 185-202. https://doi.org/10.54694/stat.2024.3
