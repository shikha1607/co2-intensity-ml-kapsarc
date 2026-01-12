\# Predicting CO₂ Intensity of GDP Using Energy Supply and Economic Growth

\*A Machine Learning Approach using KAPSARC Data\*



\## 📌 Project Overview



This project explores the relationship between energy-system carbon intensity and economic carbon intensity using a beginner-friendly machine learning approach.



Using data from the KAPSARC dataset, the study investigates how \*\*Total Energy Supply (TES)\*\* and \*\*temporal trends\*\* influence \*\*CO₂ intensity of GDP\*\* across countries and years. Simple and interpretable regression models are employed to emphasize methodological clarity rather than predictive complexity.



\## 📊 Dataset Description



\*\*Data Source:\*\* KAPSARC (King Abdullah Petroleum Studies and Research Center)



The dataset contains country-level annual observations describing energy-system and economic carbon intensity indicators.



\### Variables Used



\- \*\*GDP/ Using Exchange rates\*\*  

&nbsp; - Description: CO₂ intensity of GDP  

&nbsp; - Unit: kg CO₂ per US dollar (2015 prices)  

&nbsp; - Role: Target variable  



\- \*\*TES\*\*  

&nbsp; - Description: Total Energy Supply–related carbon intensity  

&nbsp; - Unit: tonnes CO₂ per terajoule  

&nbsp; - Role: Primary explanatory feature  



\- \*\*Year\*\*  

&nbsp; - Description: Temporal variable capturing long-term technological, policy, and efficiency trends





\## ⚙️ Methodology



The analysis follows a structured and reproducible machine learning workflow:



1\. \*\*Data Cleaning and Reshaping\*\*

&nbsp;  - The dataset was converted from long to wide format to obtain one row per country–year.

&nbsp;  - Rows with missing target values were removed to ensure valid supervised learning.



2\. \*\*Exploratory Data Analysis (EDA)\*\*

&nbsp;  - Summary statistics were examined for all variables.

&nbsp;  - Scatter plots were used to explore the relationship between Total Energy Supply (TES) and CO₂ intensity of GDP.



3\. \*\*Feature Engineering\*\*

&nbsp;  - A logarithmic transformation of TES was introduced to address skewness and capture potential nonlinear effects.

&nbsp;  - The Year variable was retained to account for temporal trends.



4\. \*\*Model Development\*\*

&nbsp;  - Linear Regression was used as a baseline model.

&nbsp;  - Ridge and Lasso regression were applied to assess robustness and coefficient stability.



5\. \*\*Model Evaluation\*\*

&nbsp;  - Models were evaluated using R² and Root Mean Squared Error (RMSE).

&nbsp;  - Diagnostic plots (actual vs predicted values and residuals) were used to assess model behavior.



\## 📈 Results and Model Performance



Multiple regression models were evaluated to assess the relationship between energy-system carbon intensity and economic carbon intensity.



\### Model Performance Summary



\- The baseline linear regression model using \*\*TES\*\* achieved an R² of approximately \*\*0.12\*\*.

\- Incorporating \*\*temporal trends (Year)\*\* and a \*\*log-transformed TES\*\* resulted in a modest but consistent improvement, with R² values increasing to approximately \*\*0.13\*\*.

\- Root Mean Squared Error (RMSE) values ranged between \*\*0.82 and 0.83 kg CO₂ per US dollar\*\*, indicating similar predictive accuracy across models.



\### Coefficient Interpretation



\- The coefficient associated with \*\*TES\*\* is positive, indicating that higher energy-system carbon intensity is associated with higher CO₂ intensity of GDP.

\- The negative coefficient for \*\*Year\*\* suggests gradual decoupling over time, consistent with improvements in energy efficiency and technological change.

\- Models including \*\*log(TES)\*\* indicate a nonlinear relationship, with diminishing marginal effects at higher energy intensity levels.



Overall, regularized regression models (Ridge and Lasso) produced results nearly identical to ordinary least squares, confirming coefficient stability and limited overfitting.



\## 📊 Visualizations



Key visual outputs from the analysis are stored in the `plots/` directory:



\- \*\*TES\_vs\_CO2\_Intensity.png\*\*  

&nbsp; Scatter plot illustrating the relationship between Total Energy Supply (TES) and CO₂ intensity of GDP.



\- \*\*actual\_vs\_predicted.png\*\*  

&nbsp; Comparison of actual and predicted CO₂ intensity values for the final regression model.



\- \*\*residuals\_vs\_predicted.png\*\*  

&nbsp; Residual diagnostics plot used to assess model bias and variance patterns.



These visualizations support model interpretation and help assess the suitability of linear regression approaches for cross-country energy–economy data.



\## 🧠 Conclusions



This project demonstrates that even simple and interpretable machine learning models can provide meaningful insights into energy–economy relationships.



The analysis confirms a positive association between energy-system carbon intensity and economic carbon intensity, while temporal trends suggest gradual decoupling over time. Although model explanatory power is modest, the results are consistent with expectations for cross-country macro–energy data and highlight the complexity of factors influencing emissions intensity.



The study emphasizes methodological clarity, transparency, and reproducibility over predictive complexity, making it suitable as a beginner-friendly applied machine learning project.



\## 📎 Disclaimer



This project is intended for educational and exploratory purposes only. The results should not be interpreted as policy recommendations or definitive causal conclusions.



All data used in this project are publicly available from the KAPSARC dataset. No confidential, proprietary, or internal data from any organization, including the author’s employer, have been used.







