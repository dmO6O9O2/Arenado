
- Title: Nolan Arenado Predictions 2021-2024
- Date: 5-3-25
- Overview: The goal of this project is to try and predict Nolan Arenado’s 2024 MLB statline based on his batted ball events. The way this is accomplished is we take the exit velocities,
  launch angles, distance, direction, pitch type, and results of all of his plate appearances from the 2021-2023 seasons. This data, taken from baseball savant, was used to train multiple
  different model types. The model was used to predict his 2024 results using his batted ball data and the trained model.
- Introduction: Predictive models are used all the time in baseball. They are used for fan use, fantasy sports, gambling reasons, or by teams themselves to help evaluate players. Those
  models tend to use more complex data than this model, but the end goal is the same. There are reasons to use this type of model with this data. Those reasons are to help calculate
  expected stats. The end goal of this project is to create a model that can take batted ball data and accurately predict the outcome.
 - Data: The data was gathered from Baseball Savant. Savant is MLB’s official website where they track and publish all the stats and data that they gather during every game. The data is
   gathered and tracked during every game and published to baseball savant in real time. My original train data set, which is Arenado’s 2021-2023 seasons, has 1,894 rows and 9 columns. The
   columns were all used in training the model. These columns are year, pitcher, exit velocity, launch angle, distance, direction, pitch speed, and pitch type. The result column was the
   target variable. Later on in the project, I included data from some of Arenado’s teammates in an attempt to give the model more training data in hopes for better results. That train set
   had 7,919 rows and the same 9 columns.
- Methodology: The data preprocessing that I did wasn’t a whole lot. I started by dropping a few columns that weren’t useful for the models. Those columns were home team; road team; row ID,
  which were out of order because I copied data from multiple different tables; and a link to a video of each outcome, which didn’t copy properly. I also combined some of the results that
  were more specific into more broad categories. The models that I used were a logistic regression model, and a random forest model. The reason that I chose these models is that they were
  some of the simpler models to use.
 - Results: I ended up running 5 different combinations of models and training data. The combo that produced the highest accuracy was a random forest model with just Arenado’s train data,
   which produced an accuracy of 75%. I also wrote and ran a function that took all the results and calculated Arenado’s triple slash line. The model that produced the best predicted
   slashline was the random forest model with the training set of Arenado’s data and his teammates’. The predicted slashline was .214/.313/.295 for and OPS of 0.609. Arenado’s actual
   statline for 2024 was .272/.325/.394 for an OPS of .719.
- Discussion: The only change to the data I wish that I had was the handedness of the opposing pitchers. That’s data that’s easy to have, but since it wasn’t in the original data table, I
  would’ve had to input each row manually.The only real challenge that I ran into was how inaccurate the models were. The main way that I combatted that issue was by using more complex
  models, and also, I increased the size of my training data set with more data that I gathered from Baseball Savant. The model had no data based on the stadiums. This would only affect
  balls that were hit close to the wall, so not much. There would be no other privacy or bias concerns.
- Recommendations: One thing that I think could be improved on this project would be to use some more complex models. The reason that I think this could work is because when I changed from
  the logistic regression model to the random forest model, there was an improvement in my results.
- Conclusion: This project wasn't nearly as successful as I had initially thought. I'm not entirely sure what went wrong. Maybe it was lack of data on where fielders were playing, no
  ballpark data, broad data when it came to hit direction, or something else entirely. I'm sure there are tons of ways to make a project like this work, and I think that the simplest way
  to improve the results would be to use more complex models.
- Sources: https://baseballsavant.mlb.com/savant-player/nolan-arenado-571448?stats=gamelogs-r-hittin g-statcast&season=2024
