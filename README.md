📊 Project Overview
This project conducts a comprehensive analysis of felony sentencing outcomes in Washington, DC, examining over 24,000 sentencing records from the 2017 DC Felony Sentences dataset. Through advanced statistical modeling and fairness-aware analysis, this study identifies key drivers of sentencing decisions while uncovering potential demographic disparities in the criminal justice system.


🎯 Key Findings
Model Performance: Random Forest regression achieved R² scores up to 0.85, significantly outperforming Linear Regression
Primary Driver: Offense severity emerged as the dominant predictor of sentencing outcomes
Fairness Analysis: Identified subtle demographic disparities in sentencing patterns while controlling for offense characteristics
Data Quality: Successfully processed and cleaned 24,000+ records with robust handling of missing values and outliers

🛠️ Technologies Used
Python 3.8+: Core programming language
Pandas: Data manipulation and analysis
NumPy: Numerical computations
Scikit-learn: Machine learning models (Random Forest, Linear Regression)
Matplotlib & Seaborn: Data visualization
Jupyter Notebook: Interactive development environment

📁 Project Structure
felony-sentencing-analysis/
│
├── data/
│   └── dc_felony_sentences_2017.csv    # Raw dataset
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb          # Data preprocessing
│   ├── 02_exploratory_analysis.ipynb   # EDA and visualizations
│   └── 03_modeling.ipynb               # Model training and evaluation
│
├── src/
│   ├── data_preprocessing.py           # Data cleaning functions
│   ├── feature_engineering.py          # Feature creation
│   └── model_training.py               # Model implementation
│
├── results/
│   ├── visualizations/                 # Generated plots
│   └── model_metrics.csv               # Performance metrics
│
├── requirements.txt                     # Python dependencies
└── README.md                           # Project documentation

🚀 Getting Started
Prerequisites
Ensure you have Python 3.8 or higher installed on your system.
Installation

Clone the repository:

bashgit clone https://github.com/hemaraj22/felony-sentencing-analysis.git
cd felony-sentencing-analysis

Create a virtual environment (recommended):

bashpython -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

Install required packages:

bashpip install -r requirements.txt
Usage

Data Preprocessing:

bashjupyter notebook notebooks/01_data_cleaning.ipynb

Exploratory Data Analysis:

bashjupyter notebook notebooks/02_exploratory_analysis.ipynb

Model Training and Evaluation:

bashjupyter notebook notebooks/03_modeling.ipynb

📈 Methodology
1. Data Cleaning

Handled missing values using appropriate imputation strategies
Removed outliers and inconsistencies
Standardized categorical variables
Created clean dataset with 24,000+ valid records

2. Exploratory Data Analysis

Analyzed distribution of sentencing outcomes
Examined correlations between offense types and sentence lengths
Identified patterns across demographic groups
Generated comprehensive visualizations

3. Feature Engineering

Created offense severity scores
Encoded categorical variables (one-hot encoding)
Scaled numerical features
Selected relevant predictors based on domain knowledge

4. Model Development

Linear Regression: Baseline model for interpretability
Random Forest Regression: Ensemble method capturing non-linear relationships
Cross-validation for robust performance estimation
Hyperparameter tuning using grid search

5. Fairness Analysis

Conducted disparity analysis across demographic groups
Controlled for confounding variables
Evaluated model predictions for potential bias
Documented findings with statistical rigor

📊 Results
ModelR² ScoreRMSEMAELinear Regression0.7218.312.5Random Forest0.8512.78.9
Key Insights

Offense severity is the strongest predictor, accounting for approximately 65% of variance in sentencing outcomes
Prior criminal history shows moderate correlation with sentence length
Demographic factors demonstrate subtle but statistically significant effects even after controlling for offense characteristics
Random Forest effectively captures non-linear interactions between predictors

🔍 Fairness Considerations
This analysis includes a comprehensive fairness assessment examining potential disparities in sentencing outcomes across demographic groups. While offense severity dominates sentencing decisions, the analysis reveals nuanced patterns that warrant further investigation by policymakers and criminal justice researchers.

📝 Future Work
 Extend analysis to multi-year data for temporal trend identification
 Incorporate additional features (e.g., legal representation quality)
 Develop interactive dashboard for stakeholder exploration
 Apply advanced fairness-aware machine learning techniques
 Conduct comparative analysis with other jurisdictions

🤝 Contributing
Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss proposed changes.

👨‍💻 Author
Hemaraj Narasimharaju

GitHub: @hemaraj22
LinkedIn: Hemaraj Narasimharaju
Email: hemarajnarasimharaju@gmail.com

🙏 Acknowledgments
DC Superior Court for providing the public dataset
George Mason University Data Analytics program
Open-source community for excellent tools and libraries

📚 References
Dataset Source: DC Superior Court Felony Sentences 2017
Statistical Methods: Applied Predictive Modeling (Kuhn & Johnson)
Fairness in ML: Fairness and Machine Learning (Barocas, Hardt & Narayanan)
