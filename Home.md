

## <b> Final Project Report on Baseball Analysis <br>

Sections:

[Intoduction](#IntroductionaboutBaseballgame)

[Goals ](#Goals)

[Data Preparation](#DataPreparation)

[Feature Creation](#FeatureCreation)

[Feature Engineering](#FeatureEngineering)

[Machine Learning Modelling](#MachineLearningModelling)

[Model Deployment](#ModelDeployment)

[Conclusion](#Conclusion)

[References Used](#ReferencesUsed)

[Libraries Used](#LibrariesUsed)



* ### Introduction about Baseball game

Baseball is a game played between two teams of nine players each. The game is divided into nine innings, each divided into two halves. In the top half of the inning, the players of one team successively come to bat and attempt to score runs, while the other team plays in the field and attempts to stop the offensive team from scoring. In the bottom half, the teams swap places. The team with more runs at the end of nine innings is the winner of the game.
The game is played on a diamond-shaped playing field, the four corners of the diamond being formed by home plate, first base, second base and third base. In the middle of the infield is the pitcher's mound, where the pitcher stands to pitch the ball to the batter. The area beyond the infield, bordered by the first and third baselines, is called the outfield

During an inning, the pitcher of the defensive team throws the ball toward a member of the offensive team currently in batting position at home plate. The batter attempts to hit the ball with the bat to a location out of the reach of the defensive players in the field and run around the bases. If he is able to round the bases and return to home plate, he scores a run. But if the ball is caught, or can be thrown to first base before he arrives at the base, then the batter is out. A batter is also put out if he strikes out, or fails to hit the baseball three times after three good pitches. The offensive team's time at bat is over when it gets three outs.

* ### About Data

I am using baseball database provide by Professor Juliean [baseball.sql](#https://teaching.mrsharky.com/sdsu_fall_2020_lecture03.html#/10/1)
For baseball Analysis, statistics plays an important role which makes comparisons between players on field performance easy, and these combined statistics can also evaluate each teams overall performance for a given day. I used this database to derive meaningful insights into player and team performance. 
The database consists of around 30 tables which contains pitching, hitting and fielding statistics.
Table used: I have used team_pitching_counts, pitcher_counts, team_batting_counts, team_results, boxscore, team, game tables.

* ### Goal
Our goal is to make a prior forecast of win-loss results in games. Since we are only considerate in win-loss results, this becomes a binary classification.
* ### Data Preparation <br>
Above tables were used to compute baseball statistics to generate the final features table. For each statistics, I have computed the ratio, difference and percentage difference between features statistics for the home team and away team, with the home team as our baseline. 

Feature<sub>Ratio</sub> = Feature <sub> Home</sub> / Feature <sub>Away</sub>

Feature <sub>Difference</sub> = Feature <sub>Home</sub> - Feature <sub>Away</sub>

Feature <sub>% Diff </sub> = (Feature <sub>Difference</sub>/ Feature <sub>Home</sub>)*100

Raw differences for models require scaling, I have used percentage differences for scaling.





* ### Feature Creation<br>

I’ve calculated the features only for regular game type for 100 days prior rolling average. Following are the features:

<table><tr><th> Batting statistics features</th><td> BA </td><td> A_HR </td><td> HBP </td><td> HRH </td><td> ISO </td><td> SLG </td><td> OBP</td><td> TB</td><td> XBH </td><td>TOB </td></tr>
	<tr><th>Pitching statistics features</th><td> IP</td><td> ERA</td><td> WHIP</td><td> FIP</td><td> BB9</td><td> K9</td><td> DICE</td><td> HR9</td><td> KBB</td></tr>
</table>

Where,

BA = Batting Average, A_HR = At bat per home run, AtBat/HR, HBP = Hit by Pitch

HRH = Home runs per Hits, ISO = Isolated power, TB = Total bases, 

OBP = On-base percentage,  SLG = Slugging average,

TOB = Times on bases, XBH = Extra base hits, 

IP = Innings pitched, ERA = Earned run average
WHIP = Walks and hits per inning pitched, FIP = Fielding independent pitching

BB9 = Bases on balls per 9 innings pitched, K9 = Strikeouts per 9 innings pitched

DICE = Defense-independent Component ERA, HR9 = Home runs per nine innings

KBB = Strikeouts-to-walk ratio.


* ### Features Engineering<br>
* ### Machine Learning Modelling<br>
* ### [Model Deployment](https://github.com/nishusingh11/bda696/blob/master/README.md)
* ### Conclusion
* ### Reference Used
* ### Libraries Used
