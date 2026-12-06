# Project Report: Predicting Yellow-Flag Counts With Random Forests

**Team:** Matthew Conger, Bekah Jensen 
**Route:** C: build a dataset 
**Repository:** [README](README.md)

## Why we chose this project

Our project attempts to predict yellow-flag counts assocaiated with Formula-1 event. We chose this project becuase we have a particular interest in Formula-1 racing, furthermore, we believe that being able to predict yellow-flag occurances for an event could help in better safty precautions. Yellow-flags in Formula-1 are warning flags, they caution drivers on the track to slow down, or watch out for certain issues that arise on the track. If we could predict the number of 'warning' even may have given its location, weather, track type, or length of track, teams could notify their teams to be better prepared. The real goal is to prevent incidences before they happen such that the drivers saftey is priority. While predicting yellow-flags could seem insignificant, knowing beforehand if teams should prepare for more incidences could make a difference in the end.

## What we planned and what we did

1. Obtain Data From Open F1

The first thing we did was get data from Open-F1 site. They collect data on races and allow users to pull data from the site using an API. The API is open to the public and requires no key. From the site we obtained session data which includes unique session ids and location information for each event, weather data for each event, and yellow-flag occurances. Track length and track type were scraped from an online source.

2. Clean and Combine Data

After all the data was pulled we summed all the yellow-flag data for each unique session id, calculated the average weather attributes for each unique session, and then combined all these into a singular dataset. Track type and track length were appended to the final set. 

The pipeline to recreate the data can be found in the following jupyter notebook, [Data Reproduction](Reproduce_data.ipynb). Run the notebook from top to bottom to recreate the data. 

The first five rows of the dataset are below (excluding redundant location data):

| Session Type | Session Name | Circuit | Year | Rainfall | Air Temp. | Humidity | Wind Speed | Pressure | Track Temp. | Wind Direction | Yellow Flags | Lap Length (km) | Laps | Total Track Length (km) | Track Type |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Practice | Day 1 | Sakhir | 2023 | 0.0 | 26.83 | 21.86 | 2.11 | 1009.66 | 35.97 | 205.50 | 9 | 5.412 | 57 | 308.484 | Race |
| Practice | Day 2 | Sakhir | 2023 | 0.0 | 26.84 | 26.08 | 2.09 | 1009.91 | 36.44 | 215.83 | 2 | 5.412 | 57 | 308.484 | Race |
| Practice | Day 3 | Sakhir | 2023 | 0.0 | 26.64 | 42.82 | 1.15 | 1013.12 | 36.38 | 242.64 | 0 | 5.412 | 57 | 308.484 | Race |
| Practice | Practice 1 | Sakhir | 2023 | 0.0 | 26.99 | 12.26 | 2.58 | 1017.31 | 40.48 | 300.10 | 2 | 5.412 | 57 | 308.484 | Race |

3. Exploratory Data Analysis

After gathering the data and cleaning, we did an exploratory data analysis to get an idea of what the data looks like.

A histogram of the yellow-flag data shows that many observations in the data have a yellow flag count of 0. 200 out of the 640 observations in the dataset have 0 yellow-flag ocurrances.

![Histogram](./Images/yellow_flag_histogram.png)

To ensure we had a balanced dataset we calculated value counts for the categorical variables for each circuit, and session type. There are more races than qualifiers and races, however the overall counts for each circuit is fairly balances. The tables that contain the categorical variable counts can be found here [Checkpoint 4: Evidence & Interpretation](README.md#checkpoint-4-evidence-and-interpretation).

To see if there was a linear relationship between numerical values we plotted scatterplots for rainfall, and lap length. We chose these numerical values specifically because we thought they would pose as important predictors in the model. 

![Rainfall](./Images/rainfall_plt.png)

![Lap Length](./Images/lap_len.png)

4. Initial Model Thoughts 

Since the data does not appear linear, and it is not normal linear regression is not an option. We decided to explore the idea of using a random forest regessor model. A random forest regressor is the best option for this dataset because they are known to have a lower chance of overfitting, and it can capture nonlinear relationships. We also can see from the EDA that there is a lot of noise and a few outliers, random forest regressors are resilient. Since our data set fits a lot of those assumptions we felt that using the advantage of many decision tree's predicitons and averaging their predictions would give the best results.

5. Inital Model Fit

Since we have a mix of numerical and categorical features we onehotencoded the categorical features using our preprocessing pipeline. No other preprocessing was done to the data besides onehotencoding. 

After preprocessing the data an inital baseline model was fit with no maximum tree depth and a max of 100 trees. The results of this inital fit showed significant signs of overfitting and poor explanation of data variation. The training $R^2$ was 0.896 and test $R^2$ was 0.332. Since the training $R^2$ was significantly higher than the test data $R^2$ this is clear evidence of overfitting. The RMSE was 5.315, meaning the model was of by about 5 flag counts for this model. 

Since this model performed so poorly we decided to use GridSearchCV to find the best hyperparmeters. We tested the following parameters:

Maximum Trees: 100, 150, 200, 300
Maximum Tree Depth: None, 10, 20, 30, 40
Minimum Sample Splits: 2, 5, 10
Mimimum leafs: 1, 2, 5

The GridSearchCV found that the best number of trees was 300, with a max depth of 20, minimum sample split of 1, and minimum number of leafs of 2. 

Using the best parameters we found we fit the model again and found the following results:

RMSE = 5.417<br>
MAE = 3.301<br>
Test $R^2$ = 0.378<br>
Train $R^2$ = 0.577

While the overall model overfitting issue improved the model still fails to explain the overall variance in the data and continues to have a high error rate. 

To make sure our results were not over optimistic we ran a cross validation fit using k-fold with a fold of 5. The results from the cross validation were below:

Average $R^2$: 0.056<br>
Average RMSE: 5.040<br>
Average MAE: 3.298<br>

The results show that the model performs very poorly across the splits of unseen data.

The plot below shows the predicted values versus true values for the model.

![Lap Length](./Images/initial_base_fit.png)

The code for the process is found in [Model Evaluation](model_evaluation.ipynb).


## Challenges and decisions along the way

[Describe the most important difficulties, surprises, or tradeoffs. What did you try in response? Did the question, scope, data, or method change? Explain why and what you learned from attempts that did not work.]

The most challenging part of this project was getting the model to capture the variance in the data. Ultimately the model was not able to capture that variance accurately. After we fit the model will all the data for session type (races, qualifiers, and practices) we decided to see how the model would perform when fit on just race data. The data shows evidence of class imbalance for this class, therefore, if we are able to fit a model that improves predictions on just races it could prove just as useful. 

Using the same pipeline we used to fit the inital baseline model we fit the model using only race session type observations. Using the same best parameters found by the GridSearchCV for the baseline fit the model gave the following validation metrics:

RMSE = 5.406<br>
MAE = 3.235<br>
Test $R^2$ = 0.381<br>
Train $R^2$ = 0.893

Again, we run into model overfitting. To find the best parameters we used the GridSearchCV process again to find the best hyperparameters. The best hyperparameters were a maximum of 200 trees, no maximum depth, minimum leaves of 5, and minimum splits of 2. After running a cross validation using the best hyperparameters we calculated the following metrics:

Average $R^2$: 0.09<br>
Average RMSE: 5.02<br>
Average MAE: 3.35

Again, from the cross validation we see that the model performs very poorly still with unseen data.

A singular fit of the data results in the following metrics:

RMSE = 5.417<br>
MAE = 3.301  <br>
Test $R^2$ = 0.378 <br>
Train $R^2$ = 0.577

So, while a singular fit of the data seems like an improvement compared to the model that included all of the session types, we still cannot confidently say that the model is explaining the majority of the variance in the data and predicting accurately. However, we decided this would be our final model since it shows evidence of small improvements. 

Another challenge that we ran across was a major outlier affecting the results of our data. When we initially fit the model it resulted in an $R^2$ of 0.09. After taking a second look at the data we found an observation that had a yellow-flag count of 82. Most of the observations have 30 or lower flag counts. We did some research into why this particular race had a high flag count and found that the event was experiencing significant technical difficulties that day. Because this observation was abnormal, we decided to exclude it from the dataset. The results mentioned above for the initial baseline fit show the fit after that observation was excluded. 

From this process we learned how difficult it is to fit a model to data like this. There are so many variables that affect the occurance of a yellow flag. 

The process for the procedures mentioned above are found in [Model Evaluation](model_evaluation.ipynb). 

## Final outcomes

As mentioned above the model we chose was Race only data with the parameters that GridSearchCV found. 

The predicted versus actual scatterplot is shown below:

![Fitted VS Actual](./Images/race_only_fit.png)

The most 10 most important features are shown in the bar chart below:

![Important Features](./Images/important_features.png)

From the important features figure we see that the most important feature is Baku circuit track indication, with rainfall, wind direction, and track temperature following. It is still uncertain whether the model is depending heavily on location. We expected rainfall and track temperature to have a higher influence. 

Since we fit several models and performed appropriate cross validation metrics and GridSearchCV methods, we do believe that additional data or a different data set could produce different results, however, we do not think that any of the models perform well at predicting yellow-flag counts based on the features in the data set. There are limitations to how accurately we can predict yellow-flag occurances, it depends on driver actions, car types, car incidences ect. We would have preferred to predict if a specific driver is more likely to receive a yellow flag over another driver, however, after pulling the data we found that while the API has a section for driver ID, all of the IDs for that flag were not recorded. Since we wanted to predict something with yellow-flag data we found creating the data set used in the model evaluations was the best route. 

While results were somewhat disappointing, we are satisfied that we were able to bring an $R^2$ of 0.09 from the very first inital fit up to 0.378.

## Note on Random Forest Regressor Limitations

While a random forest regressor was the best options for this data set, the model does have limitatoins. Since each tree makes predictions based on splits observed during the training, the predicted output is bound between the minimum and maximum value. (See [Random Forest Regression: A Complete Guide](https://www.datacamp.com/tutorial/random-forest-regression)) This means for our data set if a new observation has a higher yellow-flag count our model will likely perform poorly is that value has never been seen before by a tree. 

A random forest regressor is also more difficult to interpret. The model has a forest of trees, which combines 100+ trees decisions. Explaining why the model chose a specific output is difficult to follow with many trees. 

A random forest regressor also struggles with one-hot encoded categorical features. Since our data set contain many of these types of vectors, it could explain why the model struggled to expalin a majority of the variance in the data set.

## What we learned and would do next

From this project we learned the importance of model tuning, data cleaning, and overall workflow of implementing an machine learning model to a new dataset. Random forests are typically used as a classifer, since we had a continuous response we had to use a different method of predicting yellow-flag counts. Our data was not normal and could not be used in typical linear regression, with random forest regression we do not have to perform those linear regression assumptions on our data. Through many tree's predicitons we were able to get an average estimate from the 200+ trees chosen predictions. In cleaning and gathering the data we learned how to streamline a data collection workflow. We also learned how difficult it is to predict data that has a lot of variability. When a yellow-flag occurs so many factors are at play, the drivers, weather patterns, track difficulty, team decisions. It is hard to capture all of that variability. If we had more time, and the capability to do so, we would have liked to predict how likely a driver is to receive a yellow flag in a race, and predict the likelihood of other more serious flags occuring in a race. Other serious flags include double yellow, red, black-and-white, ect. We would also consider using different machine learning algorithms to compare them to random forest regression. 

## Reproduction, contributions, and sources

[Point readers to the repository README's setup and run instructions. Briefly describe each teammate's contributions. Credit datasets, code, papers, pretrained models, and material AI assistance that shaped the project.]

**Setup and run instructions:** [Checkpoint 5: Reproduction Draft](README.md#checkpoint-5-reproduction-draft)

**Team Contributions:**
- **Data Gathering:** Bekah & Matthew
- **Data Cleaning:** Bekah & Matthew
- **Data Reproduction Code:** Matthew
- **Exploratory Data Analysis:** Bekah
- **Initial Model Fit Code:** Matthew
- **Model Tuning/Final Fit Code:** Bekah (Matthew Reviewed)
- **Modeling Decisions:** Bekah & Matthew
- **Project Instructions/README File:** Matthew & Bekah
- **Final Project Report:** Bekah (Matthew Reviewed)
- **Presentation Slides:** Matthew (Bekah Reviewed)

**Data Sites**
[Open F1](https://openf1.org/)
[Wikipedia](https://en.wikipedia.org/wiki/List_of_Formula_One_circuits)

**Random Forest Regressor Library:**
[Scikit Learn](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html)

**Random Forest Regressor Information Guide:**
[Random Forest Regression: A Complete Guide](https://www.datacamp.com/tutorial/random-forest-regression)

[Random Forest Regression: A Complete Guide](https://www.datacamp.com/tutorial/random-forest-regression)



**Use of AI in Project:**
AI was used for code debugging, cleaning code pipelines, code organization, and information about random forest regression. AI was **not** used in modeling decisions, project selection, and project report. 



