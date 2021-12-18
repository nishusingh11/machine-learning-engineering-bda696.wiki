

## <b> Final Project Report on Baseball Analysis <br>


<img src="https://user-images.githubusercontent.com/22233659/146491988-5c0ed4d4-0357-4ab4-8ffd-094773d5eaa4.jpg" width="1200" height="500">



### Introduction about Baseball game

Baseball is a game played between two teams of nine players each. The game is divided into nine innings, each divided into two halves. In the top half of the inning, the players of one team successively come to bat and attempt to score runs, while the other team plays in the field and attempts to stop the offensive team from scoring. In the bottom half, the teams swap places. The team with more runs at the end of nine innings is the winner of the game.
The game is played on a diamond-shaped playing field, the four corners of the diamond being formed by home plate, first base, second base and third base. In the middle of the infield is the pitcher's mound, where the pitcher stands to pitch the ball to the batter. The area beyond the infield, bordered by the first and third baselines, is called the outfield

During an inning, the pitcher of the defensive team throws the ball toward a member of the offensive team currently in batting position at home plate. The batter attempts to hit the ball with the bat to a location out of the reach of the defensive players in the field and run around the bases. If he is able to round the bases and return to home plate, he scores a run. But if the ball is caught, or can be thrown to first base before he arrives at the base, then the batter is out. A batter is also put out if he strikes out, or fails to hit the baseball three times after three good pitches. The offensive team's time at bat is over when it gets three outs.

### About Data

I am using baseball database provide by Professor Juliean [baseball.sql](https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/10/1)
For baseball Analysis, statistics plays an important role which makes comparisons between players on field performance easy, and these combined statistics can also evaluate each teams overall performance for a given day. I used this database to derive meaningful insights into player and team performance. 
The database consists of around 30 tables which contains pitching, hitting and fielding statistics.
Table used: I have used team_pitching_counts, pitcher_counts, team_batting_counts, team_results, boxscore, team, game tables.

### Goal
Our goal is to make a prior forecast of win-loss results in games. Since we are only considerate in win-loss results, this becomes a binary classification.
### Data Preparation <br>
Above tables were used to compute baseball statistics to generate the final features table. For each statistics, I have computed the ratio, difference and percentage difference between features statistics for the home team and away team, with the home team as our baseline. 

Feature<sub>Ratio</sub> = Feature <sub> Home</sub> / Feature <sub>Away</sub>

Feature <sub>Difference</sub> = Feature <sub>Home</sub> - Feature <sub>Away</sub>

Feature <sub>% Diff </sub> = (Feature <sub>Difference</sub>/ Feature <sub>Home</sub>)*100

Raw differences for models require scaling, I have used percentage differences for scaling.





### Feature Creation<br>

I’ve calculated the features only for regular game type for 100 days prior rolling average. Following are the features:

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


### Features Analysis<br>

As we have seen 20 statistical features are created to predict whether the home team wins or away team wins. Features were analyzed by various tools to check whether they are significant features for modeling or not. The following  tools are :

* <b>p-values and t-scores </b>

p value and t score is calculated for each feature using statsmodels.logit. The graph below shows the absolute value of each feature’s t value and p-score sorted in ascending order. 
For significant feature, 

|t-value|>=1.96, p-score<=0.05

<img src="https://user-images.githubusercontent.com/22233659/146656158-fe0cbaca-87dd-4c36-8c28-4ae78b538f6e.png" width="800" height="250">

<img src="https://user-images.githubusercontent.com/22233659/146655933-c062f9ec-887f-4b08-8e06-d54c8eee2a7c.png" width="800" height="250">


* <b>Difference with mean of response</b>

The weighted mean squared difference was computed for each feature using 15 bins.  Calculated the average value of response for the predictor in each bin and compared with the population average response.
                              
mean squared difference = 1/n* Σ (µ<sub>i</sub>-µ<sub>pop</sub>)**2,&nbsp;&nbsp;&nbsp;   where 1<=i<=n



weighted mean squared difference =  1/n* Σ w<sub>i</sub>(µ<sub>i</sub>-µ<sub>pop</sub>)**2,&nbsp;&nbsp;&nbsp;   where 1<=i<=n

Bigger the mean squared difference rank, better the predictor.

<img src="https://user-images.githubusercontent.com/22233659/146656063-786ec31d-288a-4e0b-ae7a-3cbc1382ae4f.png" width="800" height="300">

Difference with mean of response plots:

<img src="https://user-images.githubusercontent.com/22233659/146658052-8c44500a-5eee-444e-b006-04b30bb39eb0.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146658054-caec0745-0698-4cf1-81dd-bbc7bba7f494.png" width="800" height="300">

<img src="https://user-images.githubusercontent.com/22233659/146658056-e0f53fe7-c066-4b30-a2dd-e0b942107e7d.png" width="800" height="300">


* <b>Random Forest feature importance</b>   

This compute the gini importance of each feature using random forest features_importance_. Feature which produced large values of this score are ranked as more important than feature which produce small values. Random forest feature importance only works for continuous features.

<img src="https://user-images.githubusercontent.com/22233659/146656419-9b720bb6-f622-47fe-b9c7-7fc7893dd4fc.png" width="800" height="250">


* <b>Correlation Matrix</b>

Correlation coefficient were determine by pearson method. The features which are highly correlated, may cause problem in model building. It is good practice to discard the highly correlated features for better prediction.

 coefficient varies from -1 to 1 


* <b>Brute force variable combinations</b>

This helps us to understand the relationship between two variables. We can create new features with these brute forced combination for better prediction of response variable. Unweighted and weighted difference mean of response were calculated for each combination. Plots are also create for in-depth analysis of the variable combination.

3-D plots:

<img src="https://user-images.githubusercontent.com/22233659/146656795-3f6a9989-b2bd-449e-8ae2-690c7ca771d6.png" width="500" height="200"> 
<img src="https://user-images.githubusercontent.com/22233659/146656801-c93a6931-e724-4d54-b700-e2c2b3cb11af.png" width="500" height="200">
<img src="https://user-images.githubusercontent.com/22233659/146656802-3fd3b814-e311-479b-b8df-7a55675881c9.png" width="500" height="200">




### Machine Learning Modelling<br>

The next step is to build model. Before modelling, data was pre-processed by replacing NA's and removing non significant columns like game_id, away_team_id and home_team_id. The split was performed using the train-test-split method. The data was divided into 80% training and 20% testing.


The following classifier were used to train and test data:

* <b>Random Forest classifier </b>

The accuracy of random forest classifier was : 56.47%

<img src="https://user-images.githubusercontent.com/22233659/146656908-1e9afa4c-610e-481b-b442-12fb3068c5bd.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657172-d879c8c9-2308-4574-bf1b-2c1fc70c7af4.png" width="500" height="200">


* <b>Decision Tree classifier</b>

The accuracy of decision tree classifier was : 55.18%

<img src="https://user-images.githubusercontent.com/22233659/146656901-d630b631-7ad1-4ea5-9d06-6097bbc2b692.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657146-abaed7df-1c21-4761-a5a4-0c517023deaa.png" width="500" height="200">


* XGBoost classifier

The accuracy of XGBoost classifier was : 56.00%

<img src="https://user-images.githubusercontent.com/22233659/146656912-cdb42933-7ccd-420b-abe9-e513cd31aae3.png" width="500" height="200">
<img src="https://user-images.githubusercontent.com/22233659/146657175-c34f874a-9390-4df8-8e4a-89aa1ec71c87.png" width="500" height="200">




* <b>Logistic Regression</b>

The accuracy of logistic regression classifier was : 55.91%

<img src="https://user-images.githubusercontent.com/22233659/146657009-fa459c15-3d79-4647-a04e-de10a0352eed.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657160-884b7f8d-1d69-4d84-87ae-688bcafd5894.png" width="500" height="200">


* <b>LDA Calssifier</b>

The accuracy of LDA classifier was : 55.41%

<img src="https://user-images.githubusercontent.com/22233659/146656905-a637bd0a-c644-415f-9b4b-dbf0665584ae.png" width="500" height="200">

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  



 <b>Receiver Operating Characteristics Analysis </b>

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  

<img src="https://user-images.githubusercontent.com/22233659/146657158-6960ec46-a408-4e9b-b354-63456f410e44.png" width="500" height="200">  

### [Model Deployment](https://github.com/nishusingh11/bda696/blob/master/README.md)
### Conclusion
### Reference Used

* https://teaching.mrsharky.com/

* https://en.wikipedia.org/wiki/Baseball

* https://fisher.wharton.upenn.edu/wp-content/uploads/2020/09/Thesis_Andrew-Cui.pdf

* https://machinelearningmastery.com/calculate-feature-importance-with-python/

### Libraries Used

* [numpy](https://numpy.org/)
* [pandas](https://pandas.pydata.org/)
* [sklearn](https://scikit-learn.org/stable/)
* [plotly](https://plotly.com/)
* [scipy](https://scipy.org/)
* [statsmodel.api](https://www.statsmodels.org/stable/index.html)
