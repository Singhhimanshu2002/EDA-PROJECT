# Apple Products EDA Project

This project performs Exploratory Data Analysis (EDA) on Apple iPhone products data scraped from Flipkart.

## Dataset

The dataset `apple_products.csv` contains information about various Apple iPhone models including:
- Product Name
- Product URL
- Brand
- Sale Price
- MRP (Maximum Retail Price)
- Discount Percentage
- Number of Ratings
- Number of Reviews
- UPC (Universal Product Code)
- Star Rating
- RAM

## Project Structure

```
.
├── apple_products.csv    # Raw dataset
├── requirements.txt      # Python dependencies
├── EDA.ipynb            # Jupyter notebook with analysis
├── README.md            # Project documentation
└── TODO.md              # Task tracking
```

## Setup and Installation

1. Clone or download this repository
2. Install Python (if not already installed):
   - Download from https://www.python.org/downloads/
   - Or install from Microsoft Store: `python`
3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```

5. Open `EDA.ipynb` and run the cells to perform the analysis

## Analysis Overview

The EDA notebook includes:
- Data loading and initial exploration
- Data cleaning and preprocessing
- Summary statistics
- Visualizations including:
  - Price distributions
  - Rating analysis
  - Correlation analysis
  - Model-wise comparisons
- Key insights and findings

## Key Findings

- Analysis of price ranges across different iPhone models
- Rating distributions and popular products
- Discount patterns
- Correlations between various product attributes

## Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- jupyter

## Usage

Run the notebook cells sequentially to reproduce the analysis. The notebook is self-contained and includes all necessary code for data processing and visualization.
