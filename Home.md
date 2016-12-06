Welcome to the toxic_waste wiki!

#The problem

**Input :** an NxN array whose A[i,j] element represents the amount of energy released by the reaction of substance i with substance j.We have K flasks available.

**Output :** The minimum energy which can be released by packaging the substances in some optimal manner.

**Constraint :** We deliver substances to flasks in the original order.  

#The Data

## Description

**Input Data :** From the first line of `stdin` we read N = # substances, K = # flasks.The next N - 1 rows contain in the ith row  N - i integers separated by a space.In the jth column of ith row there is the element A[i,j + 1].Keep in mind that A[i,j] == A\[j,i\] (symmetric) and A[i,i] == 0 (zero diagonal).

**Output Data :** An integer representing the minimum packaging energy.

**Data Constraints :** 
* A[i,j] in (0,99)
* N in (1,500)
* K <= N <= 1500     

##Reads and Prints

We read the elements from input stream.We firtsly assign zeroes to diagonal elements and then we assign input elements to upper triangular part and symmetrics.

``` c

 for ( int i = 0; i < N; i++) {

    A[i][i] = 0;

  }

  int offset = 1;
  int j = offset;
  for ( int i = 0; i < N - 1; i++) {

    while (j < N) {

      scanf("%d", &A[i][j]);
      A[j][i] = A[i][j];
      j++;
    }

    offset++;
    j = offset;

  }

```

#The Algorithm

It's an *optimisation problem* so we should first look for a good recurrence by inspecting the intrinsic properties of the problem.

##Find the optimal substructure(1st hallmark of DP applicability)

In each case we should choose a substance index `k` up to which we suppose we have found a minimum-energy packaging using `j-1` flasks and the remainig `k+1 .. i` substances packaging into the jth flask.We don't know the `k` so we try every possible between `1 .. i`.

##Write down a recursive solution

The recurrence is :
                                         `E[i,j] = min_{1<= k <= i}{E[k,j - 1] + sum[k + 1,i]}`
The total solution is given by `E[N,K]`.We should *precompute* the energy released after packaging `x .. y` substances in the same flask for all pairs `(x,y)`.

``` c

int sum (int ii, int jj) {

  int t_sum = 0;
  for (int i = ii; i < jj; i++) {

    for ( int j = i + 1; j <= jj; j++) {

      t_sum = t_sum + A[i][j];

    }

  }

  return t_sum;

}


```
 
##Efficient implementation of recurrence