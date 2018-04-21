**problem definition **: 
- use transactional data to develop models that predict which products a user will buy again, try for the first time, or add to their cart next during a session.
- anonymized data on customer orders over time to predict which previously purchased products will be in a user’s next order

**Prediction **: 
For each order_id in the test set, you should predict a space-delimited list of product_ids for that order. If you wish to predict an empty order, you should submit an explicit 'None' value. You may combine 'None' with product_ids. 

**evaluation** : 
harmonic mean - F1 score 
2*((precision * recall)/(precision + recall))