## Motivation and research 
Since the NBA is a hugely popular league, going into this project we assumed that there might already be some research done into using machine learning to predict the outcomes of a game, we wanted to see if we could use existing research and ML models, and make improvements on them to be more accurate. We primarily looked at the most popular NBA predictions site which is called FiveThirtyEight (https://projects.fivethirtyeight.com/2022-nba-predictions/), we also looked at some research done by Josh Weiner (https://towardsdatascience.com/predicting-the-outcome-of-nba-games-with-machine-learning-a810bb768f20), where he was able to create a model with a 70% accuracy.

## Choosing features
From our research we noticed that there was a common feature in most prediction models, that feature was called ELO rating. FiveThirtyEight has a very good series of graphs showing the complete history of all NBA teams through their ELO rating (https://projects.fivethirtyeight.com/complete-history-of-the-nba/), it shows that a teams strength over the years correlates very closely to their ELO rating, and you can track the rise and fall of teams by looking at just their ELO ratings. So one thing was for sure, we wanted to use ELO as a feature as it would provide really good insights about the strength of a team. 
Since our goal was to use features not seen in other research we wanted to use some more important stats alongside ELO that may help our accuracy. We noticed that the models did not focus too much on the defensive end of an NBA game, so that was a good place to start. After some research we found that defensive rating was the best indicator of a teams strength. From a calculation found on the site SportsRec(https://www.sportsrec.com/calculate-teams-offensive-defensive-efficiencies-7775395.html) we know we needed field goals attempted, offensive rebounds ,turnovers ,free throws attempted and points allowed to get the defensive rating of a team. 
We did initially use additional common game stats as other features, such as points scored, personal fouls, steals and fields goals but after our model training we found that these features were not very useful. 

## Dataset retrieval
Our dataset was retrieved using a mix of API calls and web scraping using Python. We decided to retrieve data from the past 6 NBA seasons to get a good amount of test data for our model. 
The majority of our features were retrieved via API calls, using a python package called nba-api (https://pypi.org/project/nba-api/). To build our dataset we iterated through each day since the 2015-16 and got each game and the needed stats for it. The list of compiled games and stats was placed in a .csv file.
The data that we got via Python web scraping was the ELO rating Getting the ELO rating via web scraping was a bit time consuming, it was taken from FiveThirtyEight (https://projects.fivethirtyeight.com/complete-history-of-the-nba), here we had to go through the past 6 NBA seasons and get the ELO rating after every game for all 30 NBA teams. We matched the ELO rating to our other stats via date and team name and combined everything in a .csv file to be used for model training. 

## Selecting a model 

## Model insights

## Integration with front end