**Collaborative Filtering in summary**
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