# Project Overview

This project aims to develop and evaluate supervised machine learning classification algorithms to distinguish seven varieties of dry beans based on their morphological and geometric characteristics. The dataset, obtained from the UCI Machine Learning Repository, consists of images of dry bean grains captured using a high-resolution camera. A computer vision system was employed to process the images through segmentation and feature extraction, generating numerical measurements that describe the physical dimensions, shape, and structure of individual bean grains.

The dataset consists of 13,611 observations and 17 variables (16 predictor variables and 1 target variable). The predictor variables represent morphological and geometric characteristics of the bean grains, including Area, Perimeter, MajorAxisLength, MinorAxisLength, AspectRatio, Eccentricity, ConvexArea, EquivDiameter, Extent, Solidity, Roundness, Compactness, ShapeFactor1, ShapeFactor2, ShapeFactor3, and ShapeFactor4. The target variable, Class, categorizes the bean grains into seven varieties: Seker, Barbunya, Bombay, Cali, Dermosan, Horoz, and Sira.

The primary objective of this project is to compare the performance of different machine learning classification algorithms and identify the model that most accurately distinguishes among the seven dry bean varieties based on their morphological and geometric characteristics. Accurate classification of dry bean varieties can support automated seed identification, improve sorting efficiency, ensure product uniformity, and reduce reliance on manual inspection. This study also demonstrates the application of data analytics and machine learning techniques in agricultural classification, automated quality assessment, and precision agriculture.


## Project Goal
This project aims to use supervised machine learning (multiclass classification) to identify and predict the variety of dry bean grains among seven classes (Seker, Barbunya, Bombay, Cali, Dermosan, Horoz, and Sira) using 16 morphological and geometric features extracted from bean images.

## Variables  
Target(Output): Class  
Features(Input): Area (pixels), Perimeter, MajorAxisLength, MinorAxisLength, AspectRatio, Eccentricity, ConvexArea, EquivDiameter, Extent, Solidity, Roundness, Compactness, ShapeFactor1, ShapeFactor2, ShapeFactor3, ShapeFactor4.   

## Data Source  
Dataset Name:  Dry Bean Dataset   
Source: UCI Machine Learning Repository   
Authors: M. Koklu and I. A. Özkan   
Year: 2020   
Publication: Multiclass classification of dry beans using computer vision and machine learning techniques  
Journal: Computers and Electronics in Agriculture   
DOI / Reference: https://doi.org/10.1016/j.compag.2020.105507   

## Methodology
The project follows a structured machine learning workflow:  
- Data Overview/Collection  
- Data Preprocessing   
- Exploratory Data Analysis (EDA)    
- Feature Engineering    
- Feature Analysis and Selection   
- Model Selection   
- Hyperparameter Tuning   
- Model Evaluation

## Key Findings  
* Permutation feature importance analysis reveals substantial differences in the contributions of the 16 morphological and geometric features. Roundness emerged as the most influential feature, with a mean decrease in balanced accuracy of approximately 0.074, followed by ShapeFactor4 at 0.035. Perimeter, Solidity, Compactness, and ShapeFactor3 also showed positive contributions, although considerably smaller. In contrast, Area, ConvexArea, MinorAxisLength, ShapeFactor2, EquivDiameter, and AspectRatio exhibited importance values close to zero or slightly negative, indicating limited individual contributions to predictive performance. These findings suggest that the features contribute unequally to classification and provide a basis for further investigation through feature selection and dimensionality reduction. However, feature importance is model-dependent and does not necessarily imply that low-importance features are redundant.
  
* The PCA visualization demonstrates that the first two principal components explain 81.9% of the total variance in the dry bean morphological dataset, indicating that the data can be effectively represented in two dimensions with relatively little information loss. The BOMBAY class exhibits particularly strong separation from the other bean varieties, while SEKER also forms a relatively distinct cluster. However, considerable overlap is observed among BARBUNYA, CALI, SIRA, HOROZ, and DERMASON, suggesting similarities in their morphological characteristics. This observation can also be seen looking at the box plot of different classes across the various predictors.

* Correlation analysis reveals substantial relationships among the morphological features of the Dry Bean dataset. Strong positive correlations are observed between size-related features, particularly Area and ConvexArea (0.9999), while Compactness and ShapeFactor3 also exhibit an almost perfect positive correlation (0.9987). Additionally, AspectRatio and Eccentricity demonstrate a strong positive relationship (0.9242), indicating similarities in the geometric information they capture. These findings suggest the presence of multicollinearity and potential feature redundancy. Therefore, feature selection and dimensionality reduction techniques may be beneficial in reducing redundant information while retaining important characteristics for subsequent classification.
  Comparative evaluation across all machine learning models revealed that feature selection consistently yielded better predictive performance than PCA-based dimensionality reduction. This indicates that retaining the most informative original features was more beneficial than transforming them into principal components.

* As illustrated in the plots below, the performance evaluation of four machine learning algorithms across three experimental cases revealed variations in their classification capabilities. XGBoost and Neural Network demonstrated the strongest overall performance, with XGBoost achieving the highest accuracy (0.929) and macro-average F1-score (0.940) in CASE 3, while Neural Network achieved the highest scores in CASE 2 (accuracy: 0.930; macro F1-score: 0.939). SVC also demonstrated competitive performance, particularly in CASE 1, whereas Logistic Regression maintained relatively consistent but comparatively lower performance across all cases. These findings highlight the effectiveness of ensemble and neural network approaches for dry bean classification.



## Model Performance Comparison
### 1. Accuracy Comparison

![Accuracy Comparison](Files/accuracy_comparison.png)


### 2. Macro Average F1-score Comparison

![Macro F1-score Comparison](Files/macro_f1_comparison.png)


**NOTE: cases are defined based on features selected for the model building and evaluation. CHECK Bean Data in Files**


## Tech Stack   
Programming Language: Python   
Libraries: NumPy, Pandas, Matplotlib, Seaborn  
Machine Learning packages/tools: Scikit-Learn, PyTorch  
Model Used: Logistic Regression, Support Vector Classifier (SVC), XGBoost, Feedforward Neural Network (FNN)/ Multilayer Perceptrons (MLPs)  

