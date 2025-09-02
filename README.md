# Country Clustering for Aid Allocation

This project analyzes and clusters countries based on socio-economic indicators to help HELP International, a global humanitarian NGO, prioritize its $10 million aid allocation.

## Project Structure

- `Assignment1_appieddata_Xia.ipynb`: Main Jupyter notebook containing all code, analysis, and visualizations.
- `Country-data.csv`: Dataset with country-level indicators.
- `README.md`: Project documentation.

## Workflow

1. **Data Loading & Cleaning**
   - Loads country data from Excel/CSV.
   - Handles missing values and removes unnecessary columns.
   - Converts relevant columns to numeric types.

2. **Exploratory Data Analysis (EDA)**
   - Univariate and bivariate analysis of features.
   - Visualization of distributions, boxplots, and scatter plots.
   - Correlation heatmap.

3. **Feature Scaling**
   - Standardizes features for clustering.

4. **Clustering**
   - Uses KMeans clustering.
   - Determines optimal number of clusters using the Elbow method.
   - Evaluates clustering with silhouette, Davies-Bouldin, and Calinski-Harabasz scores.

5. **Cluster Profiling**
   - Profiles clusters based on GDP per capita, child mortality, life expectancy, etc.
   - Visualizes clusters and profiles.

6. **Business Recommendations**
   - Recommends aid allocation priorities based on cluster profiles.

## Key Columns in Dataset

- `country`: Country name
- `child_mort`: Child mortality rate (per 1000 live births)
- `exports`: Exports (% of GDP per capita)
- `health`: Health spending (% of GDP per capita)
- `imports`: Imports (% of GDP per capita)
- `income`: Net income per person
- `inflation`: Annual GDP growth rate
- `life_expec`: Life expectancy at birth
- `total_fer`: Total fertility rate
- `gdpp`: GDP per capita

## How to Run

1. Open `Assignment1_appieddata_Xia.ipynb` in Jupyter or Google Colab.
2. Upload the dataset if prompted.
3. Run all cells to reproduce the analysis and visualizations.

## Results

- Countries are grouped into clusters representing different levels of development and need.
- Recommendations are provided for prioritizing aid allocation, focusing on high-need countries.

## Requirements

- Python 3.x
- pandas, numpy, matplotlib, seaborn, scikit-learn

Install dependencies with:
```sh
pip install pandas numpy matplotlib seaborn scikit-learn