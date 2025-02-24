Keep in consideration that the scenario described throughout this project was hypothetical for the sake of my capstone assignment and does not represent any real business. 

Project development followed the Cross-Industry Standard Process for Data Mining, or CRISP-DM methodology for its systematic, data-driven approach to business solutions. It was implemented as follows:

###  1.	Business understanding
Here, we are concerned with identifying the business problem, understanding the business objective, and creating a plan.
* Problem: Non-bestselling book sales have been stagnant based on discal data from previous years.
* Solution: Replace the current static recommendation system with a machine-learning recommendation system that dynamically generates a personalized recommendation list. A matrix factorization model utilizing an singular value decompression-based collaborative filtering approach was implemented for the recommendation system to accomplish this. 

### 2.	Data understanding 
This stage’s objective was to gather data, describe and explore it, identify the relevant data for this project, and identify any issues, such as missing or duplicate data. 
* Data was used from [www.kaggle.com](http://www.kaggle.com/). See the 'Data Summary' section for further details.
* Since this project used a collaborative filtering method, the dataset required unique user IDs, user ratings, and book titles. 

### 3.	Data preparation
Next, the dataset was prepared for modeling. This stage involved cleaning the data by handling missing data, normalizing and formatting it, and splitting it into training and testing sets.
### 4.	Modeling
The objective here was to implement and train the proposed model using the training dataset from the data preparation stage.

### 5.	Evaluation 
After the model was trained, it was assessed for performance to determine if business objectives were met. 
* Using the testing dataset from the data preparation stage, the model’s accuracy was determined with precision, recall, and F1-score metrics, while its error rate was calculated with root mean squared error (RMSE) and mean absolute error (MAE). 
* See the 'Model Evaluation' section for results.

### 6.	Deployment and improvement
If the model’s accuracy met its goal, it would move on to be prepared for deployment. If not, then the model would be revised and tuned. This process would be repeated until the goal was met.
* Performance goals included an F1 score at or above 0.70 accuracy and RMSE and MAE scores at or below 1.0. 
* Initially, the first iteration only reached an F1 score of ~0.56, although met its RMSE and MAE objectives below 1.0. After several iterations of changing different parameters, the model was improved to an F1 score of ~0.93 while maintaining its RMSE and MAE.