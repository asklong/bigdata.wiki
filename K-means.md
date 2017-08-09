1. [Canopy and K-means] (https://www.codeboy.me/2014/11/02/datamine-canopy/)

1. process for k-means  
This suggests the following procedure for finding the k means:

    Make initial guesses for the means m1, m2, ..., mk
    Until there are no changes in any mean
        Use the estimated means to classify the samples into clusters
        For i from 1 to k
            Replace mi with the mean of all of the samples for cluster i
        end_for
    end_until

2. [Using the elbow method to determine the optimal number of clusters for k-means clustering](https://bl.ocks.org/rpgove/0060ff3b656618e9136b)  
So our goal is to choose a small value of k that still has a low SSE, and the elbow usually represents where we start to have diminishing returns by increasing k.  
However, the elbow method doesn't always work well; especially if the data is not very clustered. Notice how the elbow chart for Dataset B does not have a clear elbow.

