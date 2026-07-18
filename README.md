    

# Project Title 
Consumer Product Safety Project

## Overview
- Based on research conducted by the Consumer Safety Research Institute (CSRI), a nonprofit organization founded in 2012, this project focuses on analyzing product safety with the primary objective of developing highly predictive models to identify products associated with severe injuries leading to hospitalization. Additionally, it seeks to provide evidence on factors that contribute to these injuries. 
-The project is structured into three main phases:
    + Business and Data Understanding: Understanding and initial explore data
    + Data Preparation and Modeling: Preparation and cleaning the data, and building models.
    + Final Report: Evaluating, deployment the model.
- The final model (Random Forest Classifier) achieved an Overall accuracy of 0.77 and AUC of 0.8618, demonstrating strong predictive ability.
- The purpose is to offer clear and insightful discoveries and help the public better understand product safety 

## Repository Structure
Consumer Product Safety Project/           # project_name

    README.md                # Project overview and navigation guide
    requirements.txt         # Python packages

     data/
        raw/                 # Original data files (READ ONLY)
        processed/           # Cleaned datasets
        CONTEXT.md           # The CONTEXT information for the project

    notebooks/               
        01-Business and Data Understanding.ipynb     # Data Business and understanding
        02-Data Preparation and Modeling.ipynb       # Data preparation, initial modeling  
        03-Final Report.ipynb                        # Model building and evaluation

     results/
        figures/                                  # Charts and visualizations
        - Business and Data Understanding.html    # html files 
        - Data Preparation and Modeling.html      # html files
        - Final Report.html                       # html files
        - rf_model.pkl                            # Saved models
        - model_col.pkl                           # Saved model colloums
    

## Setup and Dependencies
The environment (reference requirements.txt).
pip install -r requirements.txt

## How to Run
1. Open Jupyter Notebook
2. Run notebooks:
    01-Business and Data Understanding.ipynb
    02-Data Preparation and Modeling.ipynb 
    03-Final Report.ipynb


## Final Results Summary
- The final model: Random Forest Classifier.
- Model Configuration:
    + RandomForestClassifier(class_weight='balanced', max_depth=20, n_estimators=200, 
        random_state=42)
    + Train/test split: 70/30
    + Saved model: rf_model.pkl

- Confusion matrix:
    [[187,834  59,541]
    [ 19,142  79,779]]
    + True Negatives(TN): 187,834
    + False Positives(FP): 59,541
    + False Negatives(FN): 19,142
    + True Positives(TP): 79,779

- AUC: 0.8618    (shows strong predictive ability)

- Classification Report:
    precision    recall  f1-score   support
    0       0.91      0.76      0.83    247375
    1       0.57      0.81      0.67     98921

    Overall accuracy = 0.77


## instructions for reproducing the entire analysis pipeline
1. Prepare environment: pip install -r requirements.txt
2. save data raw: Original data files (READ ONLY)
3. Run notebooks:
    -Business and Data Understanding.ipynb
    -Data Preparation and Modeling.ipynb 
    -Final Report.ipynb          
4. Save model, prediction:                 
- rf_model.pkl                  
5. Read final results summary.





