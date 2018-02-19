# Project Cluster  

## 2018.02.19  
* I think I got the covariance and therefore the inverse. Next step to get the partial correlation.  
* What troubled me is that calculating the inverse of such matrix gave me very different results with numpy, Matlab, and R.  
* The multiprocessing script was edited to save the calculations into a file straight away.  

### 2018.02.18  
* Enabled multiprocessing so processing the normalised matrix should be faster.  
* Partial correlation matrix, from Euclidean DM or from 19600 genes x 37 tissues?  

### 2018.02.16
* Script for matrix normalisation created, but perhaps needs optimisation
especially the way the nested list, which may be greedy with memory.  
* Script that converts a normalised matrix into a format accepted by MCL has
also been created.  
* Still looking into partial correlation matrix.  
* Time aim still remains.  

### 2018.02.14  
Create scripts that:  
* Normalises matrix,
* Create partial correlation matrix via inverse covariance matrix?,  
* Convert matrix to MCL input format,  
Time aim: mid v8.
