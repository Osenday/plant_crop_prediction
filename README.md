# Plant Crop Prediction

## Project Overview
This project focuses on using machine learning to help farmers select the best crops for their fields based on soil metrics. By analyzing essential soil properties such as nitrogen, phosphorous, potassium levels, and pH value, the project aims to predict the optimal crop for a given field. The dataset used for this project is `soil_measures.csv`.

## Dataset Description
The dataset contains the following features:
- **N**: Nitrogen content ratio in the soil
- **P**: Phosphorous content ratio in the soil
- **K**: Potassium content ratio in the soil
- **pH**: pH value of the soil
- **crop**: Target variable representing the optimal crop for the field

Each row in the dataset represents soil measurements for a specific field, with the `crop` column indicating the best crop for that field.

## Key Steps
1. **Exploratory Data Analysis (EDA):**
   - Analyzed the dataset for missing values, class balance, and feature distributions.
   - Visualized relationships between features and the target variable using histograms, boxplots, and pair plots.
   - Performed correlation analysis and ANOVA to identify significant features.

2. **Feature Importance:**
   - Used Random Forest and ANOVA to determine the importance of features. The potassium level (`K`) was identified as the most predictive feature.

3. **Dimensionality Reduction:**
   - Applied PCA to reduce the dataset to two components, explaining 70.9% of the variance.

4. **Model Evaluation:**
   - Evaluated the predictive performance of individual features using Logistic Regression.
   - The potassium level (`K`) produced the best F1 score.

## Results
- The feature `K` was identified as the most important predictor for crop selection.
- The project demonstrated the potential of machine learning in optimizing agricultural decisions.

## Future Work
- Experiment with non-linear models such as Random Forest, Gradient Boosting, or SVM with RBF kernel.
- Explore additional soil metrics to improve predictive performance.

## Repository Structure
- **data/**: Contains raw and processed datasets.
- **models/**: Stores trained models.
- **notebooks/**: Jupyter notebooks for data analysis and modeling.
- **src/**: Source code for data preprocessing and model training.
- **references/**: Additional resources and references.

## Requirements
To run the project, install the required dependencies listed in `requirements.txt` and activate the virtual environment:

```bash
# Activate virtual environment
source crop_venv/Scripts/activate

# Install dependencies
pip install -r requirements.txt
```

## Usage
1. Open the Jupyter notebook in the `notebooks/` directory.
2. Follow the steps in the notebook to reproduce the analysis and results.

---

This project highlights the application of machine learning in agriculture, providing insights into how soil metrics influence crop selection.