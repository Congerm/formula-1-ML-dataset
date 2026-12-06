# Project Report: [Project title]

**Team:** [Matthew Conger, Bekah Jensen]  
**Route:** [C: build a dataset]  
**Repository:** [README.md]

## Why we chose this project

Our project attempts to predict yellow-flag counts assocaiated with Formula-1 event. We chose this project becuase we have a particular interest in Formula-1 racing, furthermore, we believe that being able to predict yellow-flag occurances for an event could help in better safty precautions. Yellow-flags in Formula-1 are warning flags, they caution drivers on the track to slow down, or watch out for certain issues that arise on the track. If we could predict the number of 'warning' even may have given its location, weather, track type, or length of track, teams could notify their teams to be better prepared. The real goal is to prevent incidences before they happen such that the drivers saftey is priority. While predicting yellow-flags could seem insignificant, knowing beforehand if teams should prepare for more incidences could make a difference in the end.

## What we planned and what we did

[Describe the main steps of the project in an order a reader can follow. What data did you obtain or create? What ML method or pipeline did you build and try? Explain the important choices and link to the relevant code, dataset documentation, or figures. For route A, describe the team-designed component; for B, describe both pipelines, the design change and its reason, and which submission each produced; for C, describe the dataset construction and quality checks.]

1. Obtain Data From Open F1

The first thing we did was get data from Open-F1 site. They collect data on races and allow users to pull data from the site using an API. The API is open to the public and requires no key. From the site we obtained session data which includes unique session ids and location information for each event, weather data for each event, and yellow-flag occurances. Track length and track type were scraped from an online source.

2. Clean and Combine Data

After all the data was pulled we summed all the yellow-flag data for each unique session id, calculated the average weather attributes for each unique session, and then combined all these into a singular dataset. Track type and track length were appended to the final set. 

The pipeline to recreate the data can be found in the following jupyter notebook, [Reproduce_data.ipynb]. Run the notebook from top to bottom to recreate the data. 

3. Exploratory Data Analysis

After gathering the data and cleaning, we did an exploratory data analysis to get an idea of what the data looks like.

A histogram of the yellow-flag data shows that many observations in the data have a yellow flag count of 0. 200 out of the 640 observations in the dataset have 0 yellow-flag ocurrances.

![Histogram](./Images/yellow_flag_histogram.png)

To ensure we had a balanced dataset we calculated value counts for the categorical variables for each circuit, and session type. There are more races than qualifiers and races, however the overall counts for each circuit is fairly balances. The results are below:

| Session Type | Count   |
| ------------ | ------- |
| Practice     | 246     |
| Qualifying   | 117     |
| Race         | 116     |
| **Total**    | **479** |

| Circuit | Count |
|---|---:|
| Sakhir | 35 |
| Jeddah | 20 |
| Melbourne | 20 |
| Baku | 20 |
| Miami | 20 |
| Monte Carlo | 20 |
| Catalunya | 20 |
| Montreal | 20 |
| Spielberg | 20 |
| Silverstone | 20 |
| Hungaroring | 20 |
| Spa-Francorchamps | 20 |
| Zandvoort | 20 |
| Monza | 20 |
| Singapore | 20 |
| Suzuka | 20 |
| Austin | 20 |
| Mexico City | 20 |
| Interlagos | 20 |
| Imola | 15 |
| Lusail | 15 |
| Las Vegas | 15 |
| Yas Marina Circuit | 15 |
| Shanghai | 15 |
| Madring | 5 |
| Kuala Lumpur | 4 |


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

RMSE = 5.417  
MAE = 3.301  
Test $R^2$ = 0.378 
Train $R^2$ = 0.577

While the overall model overfitting issue improved the model still fails to explain the overall variance in the data and continues to have a high error rate. 

To make sure our results were not over optimistic we ran a cross validation fit using k-fold with a fold of 5. The results from the cross validation were below:

Average R2: 0.056
Average RMSE: 5.040
Average MAE: 3.298

The results show that the model performs very poorly across the splits of unseen data.

The plot below shows the predicted values versus true values for the model.

![Lap Length](./Images/initial_base_fit.png)


## Challenges and decisions along the way

[Describe the most important difficulties, surprises, or tradeoffs. What did you try in response? Did the question, scope, data, or method change? Explain why and what you learned from attempts that did not work.]

## Final outcomes

[What did you find or produce? Give the main results with links to supporting figures, tables, examples, or saved outputs. For route B, compare the local validation and Kaggle results for both submissions and discuss whether the design change improved or degraded performance. Explain what the evidence supports, what remains uncertain, and any important failures or limitations. A negative or mixed result is welcome when you explain it carefully.]

## What we learned and would do next

[What did this project teach your team about the topic, the data, or ML practice? If you had more time, what would you investigate or improve next?]

## Reproduction, contributions, and sources

[Point readers to the repository README's setup and run instructions. Briefly describe each teammate's contributions. Credit datasets, code, papers, pretrained models, and material AI assistance that shaped the project.]