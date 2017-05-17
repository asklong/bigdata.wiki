1 what's the algorithm.  
CF.  
we get the item and the users who bought the item.  
(item, (use1,user2,user3...))  
we computer the item similarity from item1 and item2, by the users of item1 and item2.

for item1, we could recommend item2, item3 by the high possibility of the items.

we have only about 300 items. so we could cluster the users by the items they bought.
to make the user less. so the item will have fewer users in the same cluster.
to get the similarity by the users in the same cluster.

data from intime. item and it's user cell phone number.  
data from Ali  
we get the high possibility items from intime.    
we get the high possibility items from Ali.  

items from intime, we get the same item user data from Ali.
both by the cf.  
then do the recommendation.  
when a user buys an item, we get the other items from the calculation.  
remove the items the already bought by the user.
CN201410736666.3
