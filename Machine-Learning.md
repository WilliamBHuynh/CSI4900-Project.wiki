Motivation and research
Since the NBA is a hugely popular league, going into this project we assumed that there might already be some research done into using machine learning to predict the outcomes of a game, we wanted to see if we could use existing research and ML models, and make improvements on them to be more accurate. We primarily looked at the most popular NBA predictions site which is called FiveThirtyEight (https://projects.fivethirtyeight.com/2022-nba-predictions/), we also looked at some research done by Josh Weiner (https://towardsdatascience.com/predicting-the-outcome-of-nba-games-with-machine-learning-a810bb768f20), where he was able to create a model with a 70% accuracy.

Choosing features
From our research we noticed that there was a common feature in most prediction models, that feature was called ELO rating. FiveThirtyEight has a very good series of graphs showing the complete history of all NBA teams through their ELO rating (https://projects.fivethirtyeight.com/complete-history-of-the-nba/), it shows that a teams strength over the years correlates very closely to their ELO rating, and you can track the rise and fall of teams by looking at just their ELO ratings. So one thing was for sure, we wanted to use ELO as a feature as it would provide really good insights about the strength of a team. 
Since our goal was to use features not seen in other research we wanted to use some more important stats alongside ELO that may help our accuracy. We noticed that the models did not focus too much on the defensive end of an NBA game, so that was a good place to start. After some research we found that defensive rating was the best indicator of a teams strength. From a calculation found on the site SportsRec(https://www.sportsrec.com/calculate-teams-offensive-defensive-efficiencies-7775395.html) we know we needed field goals attempted, offensive rebounds ,turnovers ,free throws attempted and points allowed to get the defensive rating of a team. 
We did initially use additional common game stats as other features, such as points scored, personal fouls, steals and fields goals but after our model training we found that these features were not very useful. 

Dataset retrieval


Selecting a model 

Model insights

Integration with front end