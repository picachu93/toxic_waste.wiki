Welcome to the toxic_waste wiki!

#The problem

**Input :** an **NxN** array whose **A[i,j]** element represents the amount of energy released by the reaction of substance **i** with substance **j**.We have **K** flasks available.

**Output :** The minimum energy which can be released by packaging the substances in some optimal manner.

**Constraint :** We deliver substances to flasks in the original order.  

#Data

**Input Data :** From the first line of `stdin` we read **N** = #substances, K = #flasks.The next N - 1 rows contain N - i integers separated by space.  
#The Algorithm

It's an *optimisation problem* so we should first look for a good recurrence by inspecting the intrinsic properties of the problem.

##Find the optimal substructure