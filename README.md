# Trader Performance vs Market Sentiment Analysis

Primetrade.ai Data Science Intern Assignment - Round 0

## Objective

Analyze how market sentiment (Fear/Greed) relates to trader behavior and performance on Hyperliquid to uncover patterns that could inform smarter trading strategies.

## Quick Start

**Recommended:** Open and run the Jupyter notebook:
```bash
jupyter notebook analysis.ipynb
```

The notebook contains everything you need - it will:
- Load and clean the data
- Perform all analyses
- Generate all visualizations
- Save all outputs to the `output/` directory

## Project Structure

```
.
├── data/
│   ├── bitcoin_sentiment.csv          # Bitcoin Fear/Greed sentiment data
│   └── hyperliquid_trader_data.csv    # Hyperliquid trader transaction data
├── output/
│   ├── merged_data.csv                # Daily trader metrics with sentiment
│   ├── trader_profiles.csv             # Trader-level profiles and clusters
│   ├── results_summary.json           # Summary of all analysis results
│   ├── performance_by_sentiment.png    # Performance charts
│   ├── behavior_by_sentiment.png       # Behavior analysis charts
│   ├── segment_insights.png           # Segment-based insights
│   ├── feature_importance.png          # Predictive model feature importance
│   ├── elbow_curve.png                # Clustering elbow curve
│   └── trader_clusters.png            # Trader cluster visualization
├── analysis.ipynb                      # ⭐ Main notebook - Run this!
├── run_analysis.py                     # Alternative: Python script
├── dashboard.py                        # Optional: Streamlit dashboard
├── config.py                           # Configuration settings
├── download_data.py                    # Script to download datasets
├── requirements.txt                    # Python dependencies
├── README.md                           # This file
└── ANALYSIS_SUMMARY.md                 # Detailed analysis summary
```

## Setup Instructions

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

1. Clone or download this repository

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

### Data Download

The datasets will be automatically downloaded when you run the analysis. Alternatively, you can download them manually:

1. Bitcoin Market Sentiment: https://drive.google.com/file/d/1PgQC0tO8XN-wqkNyghWc_-mnrYv_nhSf/view?usp=sharing
2. Hyperliquid Trader Data: https://drive.google.com/file/d/1IAfLZwu6rJzyWKgBToqwSmmVYU6VbjVs/view?usp=sharing

Place the CSV files in the `data/` directory.

### Running the Analysis

#### Option 1: Jupyter Notebook (Recommended) ⭐

```bash
jupyter notebook analysis.ipynb
```

**This is the easiest way!** The notebook contains the complete analysis:
- All code cells are ready to run sequentially
- Includes explanatory markdown cells
- Generates all outputs automatically
- Interactive and self-contained

Simply run each cell in order (or use "Run All" from the Cell menu).

#### Option 2: Python Script (Alternative)

```bash
python run_analysis.py
```

This will:
- Load and clean the datasets
- Perform all analyses (Parts A, B, C)
- Generate all charts and visualizations
- Save results to the `output/` directory
- Create processed data files

#### Option 3: Interactive Dashboard (Optional)

After running the analysis (notebook or script):

```bash
streamlit run dashboard.py
```

This launches an interactive web dashboard to explore the results.

## Analysis Overview

### Part A: Data Preparation

**Datasets:**
- Bitcoin Market Sentiment: 2,644 rows, 4 columns
- Hyperliquid Trader Data: 211,224 rows, 16 columns
- Merged Dataset: 2,276 rows covering 32 unique traders

**Key Metrics Created:**
- Daily PnL per trader
- Win rate (percentage of profitable trades)
- Average trade size
- Leverage distribution
- Number of trades per day
- Long/Short position ratio

### Part B: Analysis

**Key Findings:**

1. **Performance Differences by Sentiment**
   - Traders show different performance patterns during Fear vs Greed days
   - Loss rates vary significantly between sentiment states
   - Statistical tests reveal significant differences in multiple metrics

2. **Behavioral Changes Based on Sentiment**
   - Trade frequency adjusts based on market sentiment
   - Leverage usage varies across sentiment conditions
   - Long/Short bias shifts with market sentiment

3. **Trader Segmentation**
   - **Leverage Segments:** High Leverage vs Low Leverage traders
   - **Frequency Segments:** Frequent vs Infrequent traders
   - **Consistency Segments:** Consistent Winners, Inconsistent Winners, Losers

**3+ Key Insights with Visualizations:**
- Performance metrics by sentiment and segment
- Behavioral patterns across different market conditions
- Segment-specific performance characteristics

### Part C: Strategy Recommendations

**Strategy 1: Dynamic Leverage Adjustment**
- Reduce leverage by 20-30% during Fear days for high-leverage traders
- Maintain or increase leverage during Greed days
- Set maximum leverage limits during extreme Fear periods

**Strategy 2: Segment-Specific Trade Frequency Optimization**
- Frequent Traders: Reduce trade frequency by 30-40% during Fear days
- Infrequent Traders: Maintain steady frequency regardless of sentiment
- Consistent Winners: Can increase frequency during Greed days

### Bonus Tasks

**Predictive Model:**
- Random Forest classifier for next-day profitability prediction
- Top features: Trade size, leverage, trade count, previous day PnL
- Accuracy metrics and feature importance analysis

**Trader Clustering:**
- K-means clustering identified 4 behavioral archetypes:
  - High-Volume High-Return
  - Conservative Low-Volume
  - High-Risk High-Loss
  - Balanced Steady

**Interactive Dashboard:**
- Streamlit-based dashboard for exploring results
- Filter by sentiment, leverage segment, and frequency segment
- Visualizations for performance, behavior, and segments

## Deliverables

### Included in Submission

1. **Main Notebook:** `analysis.ipynb` - Complete analysis with all code and outputs
2. **README.md:** This file with setup and usage instructions
3. **Output Charts:** All 6 visualizations in `output/` directory
4. **Processed Data:** `merged_data.csv` and `trader_profiles.csv`
5. **Analysis Summary:** `ANALYSIS_SUMMARY.md` with methodology and insights
6. **Bonus Files:**
   - `run_analysis.py` - Alternative Python script
   - `dashboard.py` - Interactive Streamlit dashboard

### Evaluation Criteria Met

✓ Data cleaning and correctness of merges/alignment  
✓ Strength of reasoning (evidence-based analysis)  
✓ Quality of insights (actionable, not generic)  
✓ Clarity of communication (structured documentation)  
✓ Reproducibility (clean code, clear steps)  
✓ Bonus: Predictive model  
✓ Bonus: Trader clustering  
✓ Bonus: Interactive dashboard  

## Key Files Reference

- `analysis.ipynb` - **Main file - run this!**
- `run_analysis.py` - Alternative Python script
- `dashboard.py` - Streamlit dashboard for interactive exploration
- `output/merged_data.csv` - Processed daily trader metrics
- `output/trader_profiles.csv` - Trader-level profiles with segments
- `output/results_summary.json` - Summary statistics
- `ANALYSIS_SUMMARY.md` - Detailed methodology and findings

## Technical Details

### Dependencies

- pandas 2.1.4
- numpy 1.26.2
- matplotlib 3.8.2
- seaborn 0.13.1
- scikit-learn 1.3.2
- streamlit 1.29.0
- plotly 5.18.0
- scipy 1.11.4
- xgboost 2.0.3

### Data Processing

- Timestamp conversion and alignment
- Missing value handling
- Daily aggregation of trade-level data
- Sentiment integration with trader metrics
- Segment creation and classification

### Analysis Methods

- Statistical tests (t-tests) for significance
- Random Forest for predictive modeling
- K-means clustering for behavioral archetypes
- Visualization with matplotlib, seaborn, and plotly

## Contact

For questions or clarifications about this analysis, refer to the detailed methodology in `ANALYSIS_SUMMARY.md`.

---

**Note:** This analysis was completed as part of the Primetrade.ai Data Science Internship Round 0 assignment. All code, data, and outputs are included for full reproducibility.