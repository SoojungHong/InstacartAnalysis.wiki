Welcome to the InstacartAnalysis wiki!

python tip
1. loc, iloc, ix 
loc works on labels in the index.
iloc works on the positions in the index (so it only takes integers).
ix usually tries to behave like loc but falls back to behaving like iloc if the label is not in the index.

2. Order DataFrame using one column
#---------------------------------------------------------
# order test data to check the 'order_id' is same as sample 
from pandas import DataFrame
print(type(orders_test_data))
df = DataFrame(orders_test_data)
ordered = df.sort_values(['order_id'], ascending=True)

print(ordered)