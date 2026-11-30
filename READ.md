# DSC2104 Big Data Analytics (R) & Technologies – Advent 2026

**Student:** Kamarunga | **Access number:** B32894
**Institution:** Uganda Christian University, BSc Data Science (Year 2)
**Dataset:** `medical_insurance_dataset.csv` (2,772 rows, 7 variables: age, gender, bmi, no_of_children, smoker, region, charges)

## Project summary

Predicting and segmenting medical insurance charges in R across five milestones:

| # | Milestone | Main methods | Saved file |
|---|-----------|--------------|------------|
| 1 | Data cleaning, validation and EDA | `?` to NA, median/mode imputation, duplicate removal, IQR outliers, correlation tests, heatmap | `Kamarunga_Data.rds` |
| 2 | Regression and classification | Linear models, scaling + degree-2 polynomial pipeline, Ridge (`glmnet`), decision tree (`rpart`) | `Kamarunga_RegressionModel.rds`, `Kamarunga_ClassificationModel.rds` |
| 3 | Clustering | K-means, elbow and silhouette (k = 2), cluster profiling | `Kamarunga_Data_Clustered.rds`, `Kamarunga_ClusteringModel.rds` |
| 4 | Text mining | Generated patient notes, cleaning, stopwords, stemming, word clouds, regex features | `Kamarunga_ Data_WithNotes.rds` |
| 5 | Ensemble learning | Bagging (`ipred`), AdaBoost (`adabag`), random forest (extra) | `Kamarunga_Data_Final.rds`, `Kamarunga_EnsembleModel.rds` |

## Files in the submission ZIP

ZIP name: **B32894 Big Data Analytics (R) & Technologies**

- `B32894_Project.Rmd` – the single R Markdown notebook with all code
- `B32894_Project.html` – the knitted output
- `B32894_Project_Report.docx` – the report (max 12 pages)
- All eight `.rds` files listed above

## How to run

1. Put `B32894_Project.Rmd` and `medical_insurance_dataset.csv` in the same folder.
2. In RStudio, set the working directory to that folder (Session > Set Working Directory > To Source File Location).
3. Install any missing packages once:
   ```r
   install.packages(c("rpart", "rpart.plot", "glmnet", "factoextra", "cluster",
                      "gridExtra", "corrplot", "stringr", "SnowballC", "wordcloud",
                      "stopwords", "ipred", "adabag", "randomForest",
                      "tidyr", "ggplot2", "dplyr"))
   ```
4. Click **Knit > Knit to HTML**. All `.rds` files are written to the same folder.

The notebook must be run from top to bottom: later milestones reload the `.rds` files saved earlier (for example, Milestone 5 reloads the Milestone 2 tree).

## Key results

- **Cleaning:** missing `?` values imputed (age: median 39; smoker: mode 0); 1,424 exact duplicates removed; 1,348 clean records.
- **Strongest driver of charges:** smoking (r = 0.786). Smokers pay about 3.8 times the non-smoker average.
- **Best regression:** Ridge degree 2 / pipeline model, test R² about 0.857, RMSE about 4,586.
- **Classification:** decision tree, accuracy 0.9222, F1 0.9220.
- **Clustering:** k = 2; Cluster 1 = 275 smokers with average charges of 32,015.37.
- **Text features:** almost no gain over structured columns (they restate the same information).
- **Ensembles:** bagging F1 about 0.9293, boosting 0.9257, tree 0.9220. Bagging is saved as the final ensemble. Re-knit to confirm these figures.

## Reproducibility notes

- `set.seed(42)` is used throughout, and every milestone uses the same 80/20 split (1,078 train, 270 test rows).
- Scaling is learned from the training set only and applied to the test set (no leakage).
- `ipred::bagging` is called with the package prefix because `adabag` has a function of the same name.
- Ridge uses `glmnet(alpha = 0, lambda = 0.1)`. glmnet's lambda is not numerically identical to scikit-learn's alpha.

## Assumptions and limitations

- Code meanings assumed: gender 1 = male, 2 = female; smoker 1 = smoker, 0 = non-smoker; regions 1 to 4 = NE, NW, SW, SE.
- The test set is small (270 rows), so differences of a few hundredths are uncertain.
- The patient notes are synthetic, generated from the structured columns.
- Results show association, not causation.
- Two records appear in both the train and test sets (identical values); this is a minor source of optimism.
