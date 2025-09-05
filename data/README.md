# Data Information

## Dataset Source
This analysis uses the "Credit Card Fraud Detection" dataset from Kaggle.

**Original Dataset:** https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

## Dataset Description
- **Size:** 284,807 transactions
- **Features:** 31 columns (Time, V1-V28, Amount, Class)
- **Target Variable:** Class (0 = Legitimate, 1 = Fraudulent)
- **File Format:** CSV
- **File Size:** ~150MB

## Privacy & Security
- All features V1-V28 are transformed using PCA for privacy protection
- No sensitive customer information is exposed
- Dataset is publicly available for research purposes

## Setup Instructions
1. Download the dataset from Kaggle (requires free account)
2. Place `creditcard.csv` in this `data/` folder
3. Run the analysis notebook

**Note:** The actual dataset file is not included in this repository due to size constraints. Download instructions above.
