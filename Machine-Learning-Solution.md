## Rationale 
The book recommendation system is a collaborative filtering model that utilize machine learning to provide personalized, dynamic book recommendations. Collaborative filtering uses data from a similar user to generate a recommendation for the user of interest. For example, if user A enjoyed the Harry Potter series and The Lord of the Rings trilogy, then if person B also enjoyed the Harry Potter series, they will likely enjoy The Lord of the Rings. 

The recommendation system employed an unsupervised machine learning model called matrix factorization using the singular value decompression (SVD) technique to implement this filtering method. This technique decomposes or reduces the dimensionality of a matrix, capturing the essential features that reveal patterns in user-book interactions. 

Matrix factorization using SVD was chosen due to its demonstrated effectiveness in generating recommendations. Anwar, Siddiqui, and Sohail (2019) have described collaborative filtering methods as the most preferred technique for recommendation systems. The competing filtering technique, content-based filtering, suffers from limited content analysis and overspecialization, thus giving the preference to collaborative filtering methods. 

One significant advantage of the SVD technique is its high predictive accuracy, as demonstrated by Ahmed and Letta’s (2023) findings, with an accuracy of 85%. However, compared to hybrid methods, collaborative filtering methods such as matrix factorization have a more significant disadvantage in handling the cold start problem, which occurs when dealing with a new user with little to no data (Liu et al., 2001). Matrix factorization also has more difficulty working with sparse datasets, such as users with missing ratings.

While these are valid limitations, these concerns are abated by the adequately large dataset used for this project. Furthermore, matrix factorization is less computationally intensive compared to hybrid methods. These considerations made this model the most appropriate algorithm for its balance of high predictive accuracy, moderate computational complexity, and tempered limitations based on the given dataset.  

## Libraries

Python’s Surprise library was used to develop this model’s SVD implementation. Additional libraries included Pandas for data processing, Scikit-learn for evaluating model performance, and Seaborn and Maplotlib for data visualizations. 

## Implementation

The implementation of the SVD-based model followed these steps:

### 1. Data preparation
* After loading the dataset, the data was cleaned by dropping null values, duplicate values, and user ratings equivalent to zero. Since the rating values were text descriptions, null rating values were not captured as they were bypassed by the description “This user does not have any rating.” Thus, these values had to be manually dropped. 

![image](https://github.com/user-attachments/assets/7dce661c-2d86-49d4-80ba-dba4979bbd4e)

* Next, the user ratings were converted from text descriptions to integer values to be prepared for use by the model. 

![image](https://github.com/user-attachments/assets/ecf65ad0-a7b2-4858-8c4c-3ea86b2dc330)

* The final step for data preparation was to define the rating scale for the model to be consistent with the user rating scale (1 to 5) and then create a new data frame that only captured users with at least five ratings. This was to remove weak data.

![image](https://github.com/user-attachments/assets/c42db7ce-2f5a-4142-9518-7f9897fd73f9)


### 2. Model training
* The dataset was split into training and testing sets.
* The SVD model was initialized using Surprise’s SVD function.
* Then, the SVD model was trained using the training set.
* Lastly, a prediction set was generated using the testing set. 

![image](https://github.com/user-attachments/assets/a59c2f4f-4793-4cc7-a323-d9c6ee67b353)

### 3. Evaluation
* The model’s performance was first measured using Root Mean Square Error (RMSE) and Mean Absolute Error (MAE) to evaluate the error.
* Then precision, recall, and F1-score were measured to evaluate accuracy. The dataset was split into binary classifications of “like” and “dislike” to prepare the model for these metrics. To do this, a threshold user rating of at least three was determined to represent “like,” while ratings below it were labeled “dislike.” 
* Using this threshold, precision, recall, and F1-score were evaluated. 

![image](https://github.com/user-attachments/assets/9e83629d-4ad3-4a38-a57b-f7f27119b5f6)

### 4. Improvement
* Initially, a binary classification threshold of 4 was used. This led to an F1-score of ~0.56. While RMSE and MAE scores hovered around 0.70 to 0.88, this low F1 score indicated that the model was too conservative, only recommending books that yielded high confidence.
* The threshold was reduced to 3 to improve the model, which yielded its current performance. Further iterations attempted thresholds set to 2 and 1. Each decrease in threshold improved the accuracy until it was 1.00. However, upon consideration, this was a fallacious evaluation as the model deemed every rating to be a “like,” and thus, nothing could be wrong or inaccurate. Therefore, a threshold of 3 was determined to strike the best balance.


