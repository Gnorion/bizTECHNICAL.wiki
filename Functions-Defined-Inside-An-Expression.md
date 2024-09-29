## The Model
![image](https://github.com/user-attachments/assets/d4b2177e-dbf1-4fe4-90d1-1119c14b3a61)

## The Expressions
![image](https://github.com/user-attachments/assets/9dfa2bb7-d43a-45e9-98c8-1888f8d9cc45)

## The Inputs
![image](https://github.com/user-attachments/assets/72512aff-bd10-4480-8619-d7870687e635)

## The Outputs
```
2024-09-29T18:32:27.536Z evaluating literal expression matrix functions
{ 
"M1"         : [ [ 1, 0, 0 ], [ 1, 1, 0 ], [ 0, 1, 0 ] ], 
"M2"         : [ [ 1, 1, 1 ], [ 3, 5, 7 ], [ 3, 6, 9 ] ], 
"result"     : { 
"tM1"        : [ [ 1, 1, 0 ], [ 0, 1, 1 ], [ 0, 0, 0 ] ], 
"tM2"        : [ [ 1, 3, 3 ], [ 1, 5, 6 ], [ 1, 7, 9 ] ], 
"M1andM2"    : [ [ 2, 1, 1 ], [ 4, 6, 7 ], [ 3, 7, 9 ] ], 
"tM1plusttM2": [ [ 2, 4, 3 ], [ 1, 6, 7 ], [ 1, 7, 9 ] ], 
"M1M2"       : [ [ 1, 1, 1 ], [ 4, 6, 8 ], [ 3, 5, 7 ] ], 
"M2M1"       : [ [ 2, 2, 0 ], [ 8, 12, 0 ], [ 9, 15, 0 ] ] 
               }
}
```
## The Code
```
{// DEFINE SOME FUNCTIONS
transpose  : function(X)   
  for row in 1..count(X)                    // for each row in X
      return for col in 1..count(X[1])      // for each column in X
             return  X[col][row],           // switch row and column

addMatrices: function(X,Y)                  // dimensions must be the same
  for row in 1..count(X)                    // for each row in X      
    return for col in 1..count(X[1])        // for each column in X
       return  X[row][col] + Y[row][col],   // add corresponding elements
  
multiplyMatrices: function (X,Y)            // size cols(X) = size rows(Y)
  for i in 1..count(X)                      // for each row in X
    return for j in 1..count(Y[1])          // for each column in Y
           return sum(for k in 1..count(Y)  // sum for each col in X, row in Y
              return  X[i][k]*Y[k][j]),     // product 
  
// INVOKE THE FUNCTIONS DEFINED ABOVE  
 M: {tM1:transpose(M1),
     tM2:transpose(M2),
     M1andM2: addMatrices(M1,M2),
     tM1plusttM2: addMatrices(transpose(M1),transpose(M2)),
     M1M2: multiplyMatrices(M1,M2),
     M2M1: multiplyMatrices(M2,M1)
    }
}.M  // return just the results (ignore all the extra stuff)
```
```
INPUT CONTEXT
{"M1":
[
  [ 1, 0, 0 ],
  [ 1, 1, 0 ],
  [ 0, 1, 0 ]
 ],
"M2":
[
  [ 1, 1, 1 ],
  [ 3, 5, 7 ],
  [ 3, 6, 9 ]
  ]
}
```