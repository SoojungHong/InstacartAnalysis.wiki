Welcome to the InstacartAnalysis wiki!

python tip
1. loc, iloc, ix 
loc works on labels in the index.
iloc works on the positions in the index (so it only takes integers).
ix usually tries to behave like loc but falls back to behaving like iloc if the label is not in the index.

2. Order DataFrame using one column
//order test data to check the 'order_id' is same as sample 
from pandas import DataFrame
print(type(orders_test_data))
df = DataFrame(orders_test_data)
ordered = df.sort_values(['order_id'], ascending=True)
print(ordered)

3. 
"""
raw_data = {
        'subject_id': ['1', '2', '3', '4', '5', '7', '8', '9', '10', '11'],
        'test_id': [51, 15, 15, 61, 16, 14, 15, 1, 61, 16]}
df_n = pd.DataFrame(raw_data, columns = ['subject_id','test_id'])
df_n
"""

4. there are two columns in dataframe called 'member_id' and 'val'. We want to make group using 'member_id' and the value of 'member_id' is list type and the elements in the list is all 'val'.
ordered_order_train_merged.groupby('order_id')['user_id'].agg({'list':(lambda x: list(x))})