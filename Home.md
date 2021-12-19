

## <b> Final Project Report on Baseball Analysis <br>


<img src="https://user-images.githubusercontent.com/22233659/146491988-5c0ed4d4-0357-4ab4-8ffd-094773d5eaa4.jpg" width="1200" height="500">


---
### Introduction about Baseball game

Baseball is a game played between two teams of nine players each. The game is divided into nine innings, each divided into two halves. In the top half of the inning, the players of one team successively come to bat and attempt to score runs, while the other team plays in the field and attempts to stop the offensive team from scoring. In the bottom half, the teams swap places. The team with more runs at the end of nine innings is the winner of the game.
The game is played on a diamond-shaped playing field, the four corners of the diamond being formed by home plate, first base, second base and third base. In the middle of the infield is the pitcher's mound, where the pitcher stands to pitch the ball to the batter. The area beyond the infield, bordered by the first and third baselines, is called the outfield

During an inning, the pitcher of the defensive team throws the ball toward a member of the offensive team currently in batting position at home plate. The batter attempts to hit the ball with the bat to a location out of the reach of the defensive players in the field and run around the bases. If he is able to round the bases and return to home plate, he scores a run. But if the ball is caught, or can be thrown to first base before he arrives at the base, then the batter is out. A batter is also put out if he strikes out, or fails to hit the baseball three times after three good pitches. The offensive team's time at bat is over when it gets three outs.
[more](https://en.wikipedia.org/wiki/Baseball)

---

### About Data

Baseball database is used which was provided by Prof. Julien Pierret ([baseball.sql](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/10/1)).
For baseball Analysis, statistics plays an important role which makes comparisons between players on field performance easy, and these combined statistics can also evaluate each teams overall performance for a given day. I've used this database to derive meaningful insights into player and team performance. 
The database consists of around 30 tables which contains pitching, hitting and fielding statistics.

<b>Table used</b>: 

* team_pitching_counts, 

* pitcher_counts, 

* team_batting_counts, 

* team_results, 

* boxscore, 

* team, 

* game .

---

### Goal
Our goal is to make a prior forecast of win-loss results in games. Since we are only considerate in win-loss results, this becomes a binary classification.

---

### Data Preparation <br>
Above mentioned tables were used to compute baseball statistics to generate the final features table. For each statistics, I have computed the ratio, difference and percentage difference between features statistics for the home team and away team, with the home team as our baseline. 

Feature<sub>Ratio</sub> = Feature <sub> Home</sub> / Feature <sub>Away</sub>

Feature <sub>Difference</sub> = Feature <sub>Home</sub> - Feature <sub>Away</sub>

Feature <sub>% Diff </sub> = (Feature <sub>Difference</sub>/ Feature <sub>Home</sub>)*100

Raw differences for models require scaling, I have used percentage differences for scaling.

---

### [Feature Creation](https://en.wikipedia.org/wiki/Baseball_statistics)<br>

Several features were computed for regular game type and roll it for 100 days. I've tried for 100, 200 and 300 rolling days, but no such significant changes were found in result so proceeded with only 100 rolling days.  More than 40 statistical features were used to create below features: 

<table><tr><th> Batting statistics features</th><td> BA </td><td> A_HR </td><td> HBP </td><td> HRH </td><td> ISO </td><td> SLG </td><td> OBP</td><td> TB</td><td>XBH</td><td>TOB</td><td>OPS</td></tr>
	<tr><th>Pitching statistics features</th><td> IP</td><td> ERA</td><td> WHIP</td><td> FIP</td><td> BB9</td><td> K9</td><td> DICE</td><td> HR9</td><td> KBB</td><td>GBF</td></tr>
</table>

Where,

<table><tr><td>BA = Batting Average</td><td>A_HR = At bat per home run</td></tr>
<tr><td>HBP = Hit by Pitch</td><td>HRH = Home runs per Hits</td></tr>
<tr><td>ISO = Isolated power</td><td>TB = Total bases</td></tr>
<tr><td>OBP = On-base percentage</td><td>SLG = Slugging average</td></tr>
<tr><td>TOB = Times on bases</td><td>XBH = Extra base hits</td></tr>
<tr><td>OPS = on-base percentage plus slugging average </td><td> IP = Innings pitched</td></tr>
<tr><td>ERA = Earned run average</td><td>WHIP = Walks and hits per inning pitched</td></tr>
<tr><td>FIP = Fielding independent pitching</td><td>BB9 = Bases on balls per 9 innings pitched</td></tr>
<tr><td>K9 = Strikeouts per 9 innings pitched</td><td>DICE = Defense-independent Component ERA</td></tr>
<tr><td>HR9 = Home runs per nine innings</td><td>KBB = Strikeouts-to-walk ratio</td></tr>
<tr><td> GBF = Ground ball fly ball ratio</td></tr></table>


---

### Features Analysis<br>

As we have seen 21 statistical features were created to predict whether the home team wins or away team wins. Features were analyzed by various tools to check whether they are significant features for modeling or not. The following  tools are :

* <b>Exploratory Data Analysis </b>

Different kind of plots are created to understand of how the predictor interact with response variable and determine the relationship between two predictors.

Here, distribution were created which are good for statistical analysis. 
Determining the distribution of several features as % difference between home and away, we look for the features that most appear normally distributed.

<img src="https://user-images.githubusercontent.com/22233659/146666975-83390f68-189e-4c01-a062-c0ccf669f9b6.png" width="500" height="300">


<img src="https://user-images.githubusercontent.com/22233659/146666978-efdc6f9f-b617-41fd-9c35-5e0ee86af853.png" width="500" height="300">


<img src="https://user-images.githubusercontent.com/22233659/146666982-cac77ef1-a1a4-4e1d-ba53-8ba5c2cc9d23.png" width="500" height="300">


* <b>[p-values and t-scores](https://teaching.mrsharky.com/sdsu_fall_2020_lecture06.html#/5) </b>

p value and t score is calculated for each feature using statsmodels.logit. The graph below shows the absolute value of each feature’s t value and p-score sorted in ascending order. 
For significant feature, 

|t-value|>=1.96, p-score<=0.05

<img src="https://user-images.githubusercontent.com/22233659/146656158-fe0cbaca-87dd-4c36-8c28-4ae78b538f6e.png" width="800" height="250">

<img src="https://user-images.githubusercontent.com/22233659/146655933-c062f9ec-887f-4b08-8e06-d54c8eee2a7c.png" width="800" height="250">

Scatter plots were also created 

<img src="https://user-images.githubusercontent.com/22233659/146667292-5fc8aefb-ba3c-46d1-b2dc-d37cac97726c.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146667296-285c3951-a20d-4269-a42a-e62e5da4a2d2.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146667297-e097ab0a-edcf-4311-b729-94edcc730143.png" width="800" height="300">


* <b>[Difference with mean of response](https://teaching.mrsharky.com/sdsu_fall_2020_lecture06.html#/6)</b>

The weighted mean squared difference was computed for each feature using 15 bins.  Calculated the average value of response for the predictor in each bin and compared with the population average response.
                              
mean squared difference = 1/n* Σ (µ<sub>i</sub>-µ<sub>pop</sub>)**2,&nbsp;&nbsp;&nbsp;   where 1<=i<=n



weighted mean squared difference =  1/n* Σ w<sub>i</sub>(µ<sub>i</sub>-µ<sub>pop</sub>)**2,&nbsp;&nbsp;&nbsp;   where 1<=i<=n

Bigger the mean squared difference rank, better the predictor.

<img src="https://user-images.githubusercontent.com/22233659/146656063-786ec31d-288a-4e0b-ae7a-3cbc1382ae4f.png" width="800" height="300">

Difference with mean of response plots:

<img src="https://user-images.githubusercontent.com/22233659/146658052-8c44500a-5eee-444e-b006-04b30bb39eb0.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146658054-caec0745-0698-4cf1-81dd-bbc7bba7f494.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146658056-e0f53fe7-c066-4b30-a2dd-e0b942107e7d.png" width="800" height="300">


* <b>[Random Forest feature importance](https://scikit-learn.org/stable/auto_examples/ensemble/plot_forest_importances.html)</b>   

This compute the gini importance of each feature using random forest features_importance_. Feature which produced large values of this score are ranked as more important than feature which produce small values. Random forest feature importance only works for continuous features.

<img src="https://user-images.githubusercontent.com/22233659/146656419-9b720bb6-f622-47fe-b9c7-7fc7893dd4fc.png" width="800" height="250">


* <b>[Correlation Matrix](https://teaching.mrsharky.com/sdsu_fall_2020_lecture07.html#/4/0/10)</b>

Correlation coefficient were determine by pearson method. The features which are highly correlated, may cause problem in model building. It is good practice to discard the highly correlated features for better prediction.

 coefficient varies from -1 to 1 

<img src="https://user-images.githubusercontent.com/22233659/146660019-f058a911-db99-4434-98de-bc591667468a.png" width="800" height="300"> 


We can see, OPS_per, TB_per and BB9_per are highly correlated features, so we can remove these features from prediction.

* <b>[Brute force variable combinations](https://teaching.mrsharky.com/sdsu_fall_2020_lecture07.html#/13/2)</b>

This helps us to understand the relationship between two variables. We can create new features with these brute forced combination for better prediction of response variable. Unweighted and weighted difference mean of response were calculated for each combination. Plots are also create for in-depth analysis of the variable combination. Total 420 plots were created, which are sorted according to weighted values. Best three combination's 3-D plot are displayed below:


<img src="https://user-images.githubusercontent.com/22233659/146656795-3f6a9989-b2bd-449e-8ae2-690c7ca771d6.png" width="500" height="200"> 
<img src="https://user-images.githubusercontent.com/22233659/146656801-c93a6931-e724-4d54-b700-e2c2b3cb11af.png" width="500" height="200">
<img src="https://user-images.githubusercontent.com/22233659/146656802-3fd3b814-e311-479b-b8df-7a55675881c9.png" width="500" height="200">


---

### Machine Learning Modelling<br>

The next step is to build model. Before modelling, data was pre-processed by replacing NA's and removing non significant columns like game_id, away_team_id and home_team_id. The split was performed using the train-test-split method. The data was divided into 80% training and 20% testing.


The following classifier were used to train and test data:

* <b>[Random Forest classifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) </b>

The accuracy of random forest classifier was : 56.47%

<img src="https://user-images.githubusercontent.com/22233659/146656908-1e9afa4c-610e-481b-b442-12fb3068c5bd.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657172-d879c8c9-2308-4574-bf1b-2c1fc70c7af4.png" width="500" height="200">


* <b>[Decision Tree classifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html)</b>

The accuracy of decision tree classifier was : 55.18%

<img src="https://user-images.githubusercontent.com/22233659/146656901-d630b631-7ad1-4ea5-9d06-6097bbc2b692.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657146-abaed7df-1c21-4761-a5a4-0c517023deaa.png" width="500" height="200">


* <b>[XGBoost classifier](https://towardsdatascience.com/a-beginners-guide-to-xgboost-87f5d4c30ed7)</b>

The accuracy of XGBoost classifier was : 56.00%

<img src="https://user-images.githubusercontent.com/22233659/146656912-cdb42933-7ccd-420b-abe9-e513cd31aae3.png" width="500" height="200">
<img src="https://user-images.githubusercontent.com/22233659/146657175-c34f874a-9390-4df8-8e4a-89aa1ec71c87.png" width="500" height="200">




* <b>[Logistic Regression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)</b>

The accuracy of logistic regression classifier was : 55.91%

<img src="https://user-images.githubusercontent.com/22233659/146657009-fa459c15-3d79-4647-a04e-de10a0352eed.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657160-884b7f8d-1d69-4d84-87ae-688bcafd5894.png" width="500" height="200">


* <b>[LDA Calssifier](https://scikit-learn.org/stable/modules/lda_qda.html)</b>

The accuracy of LDA classifier was : 55.41%

<img src="https://user-images.githubusercontent.com/22233659/146656905-a637bd0a-c644-415f-9b4b-dbf0665584ae.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  

All the models performimg similar in terms of accuracy.


 <b>[Receiver Operating Characteristics Analysis](https://teaching.mrsharky.com/sdsu_fall_2020_lecture09.html#/7) </b>

Models performance are also evaluated by ROC curve.

<img src="https://user-images.githubusercontent.com/22233659/146656922-7080c93d-cf1f-48a3-aa2a-ee4efd85c7df.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146658412-58dbda85-d511-4107-975d-65d785a1bc3c.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146656924-dd43cd5b-0ddb-41f5-8938-587a53a14d8c.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146656921-dd8dfa97-96ad-4721-a07a-0d9634227ed3.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146658462-eb5c07f9-5d6c-4ddd-b8b7-5ed348642e0b.png" width="500" height="200">

 

<b>Removing non significant features and compare the model accuracy</b>

According to features analysis tools some features performed better than others. Its better to remove those features which are not significant for modelling.

models accuracy before removing  non significant features:

<img src="https://user-images.githubusercontent.com/22233659/146661155-4e8ea8be-b469-46f2-83f7-f81919fafedf.png" width="300" height="150"> 



Model Accuracy after removing non significant features:

<img src="https://user-images.githubusercontent.com/22233659/146661156-0bdaaa13-ceda-432d-99d7-ffee3d034197.png" width="300" height="150"> 

Slight change in accuracy has observed after removing some features.

---

### Model Deployment

Last phase of this project is to wrap the final assignment in a docker container. Two containers were created to run this project. Follow below steps to run:

* Install [Mariadb](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04) or [Mysql](https://dev.mysql.com/doc/mysql-installation-excerpt/5.7/en/) 
* Install Docker Engine and Docker Compose
* Download the database file from [here](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/10/1)
* Clone the github repository "git@github.com:nishusingh11/bda696.git".
* Go to the project directory and run the  [docker-compose up](https://docs.docker.com/engine/reference/commandline/cli/) command to build and run the docker.
* The results and generated plots are stored in plot directory .

---

### Conclusion

The objective was to use a baseball dataset and train machine learning  model to predict the home_team_wins variable. The accuracy were obtained by the classifiers was around 56%. Feature selection and feature analysis is very important in prediction. To improve the model accuracy, we could compute more meaningful features like time difference, weather, bullpen and to add more pitching statistical features.  We could also use the principal component analysis technique to select the relevant features.

---

### Reference Used

* https://teaching.mrsharky.com/

* https://en.wikipedia.org/wiki/Baseball

* https://fisher.wharton.upenn.edu/wp-content/uploads/2020/09/Thesis_Andrew-Cui.pdf

* https://machinelearningmastery.com/calculate-feature-importance-with-python/

* https://digitalcommons.calpoly.edu/cgi/viewcontent.cgi?article=1310&context=cpesp

---

### Libraries Used

* [numpy](https://numpy.org/)
* [pandas](https://pandas.pydata.org/)
* [sklearn](https://scikit-learn.org/stable/)
* [plotly](https://plotly.com/)
* [scipy](https://scipy.org/)
* [statsmodel.api](https://www.statsmodels.org/stable/index.html)


