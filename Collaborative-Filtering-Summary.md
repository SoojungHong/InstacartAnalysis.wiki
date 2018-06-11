**Collaborative Filtering in summary** 
Reference from : https://towardsdatascience.com/various-implementations-of-collaborative-filtering-100385c6dfe0

![](https://cdn-images-1.medium.com/max/800/1*7uW5hLXztSu_FOmZOWpB6g.png)

Memory-Based Collaborative Filtering approaches can be divided into two main sections: user-item filtering and item-item filtering. A user-item filtering takes a particular user, find users that are similar to that user based on similarity of ratings, and recommend items that those similar users liked. In contrast, item-item filtering will take an item, find users who liked that item, and find other items that those users or similar users also liked. It takes items and outputs other items as recommendations.

* Item-Item Collaborative Filtering: “Users who liked this item also liked …”
* User-Item Collaborative Filtering: “Users who are similar to you also liked …”



**Cosine Similarity**

Cosine Similarity can be used to measure the similarity of two users. 
![](https://cdn-images-1.medium.com/max/800/1*73viZlaDodVK3_zBpvjy_g.png)
r of u and i is user u's rating on i-item. 

**Model based approach**
![](https://cdn-images-1.medium.com/max/800/1*0vyDJr3urOA6uy-39cr91g.png)

Matrix Factorization (MF): The idea behind such models is that attitudes or preferences of a user can be determined by a small number of hidden factors. We can call these factors as Embeddings. Matrix decomposition can be reformulated as an optimization problem with loss functions and constraints. Now the constraints are chosen based on property of our model. For e.g. for Non negative matrix decomposition, we want non negative elements in resultant matrices.
![](https://cdn-images-1.medium.com/max/800/1*2i-GJO7JX0Yz6498jUvhEg.png)

For example, Embeddings:
Intuitively, we can understand embeddings as low dimensional hidden factors for items and users. For e.g. say we have 5 dimensional (i.e. D or n_factors = 5 in above figure) embeddings for both items and users (# 5 chosen randomly). Then for user-X & movie-A, we can say the those 5 numbers might represent 5 different characteristics about the movie, like (i) how much movie-A is sci-fi intense (ii) how recent is the movie (iii) how much special effects are in movie A (iv) how dialogue driven is the movie (v) how CGI driven is the movie. Likewise, 5 numbers in user embedding matrix might represent, (i) how much does user-X like sci-fi movie (ii) how much does user-X like recent movies …and so on. In above figure, a higher number from dot product of user-X and movie-A matrix means that movie-A is a good recommendation for user-X.