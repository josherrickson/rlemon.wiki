Welcome to the rlemon wiki!


To add functions from lemon to rlemon:

1. Add the corresponding functions to the corresponding header file under src
2. Run "Rcpp::compileAttributes()", and check that "RcppExports" got updated with the functions you want
3. Add the header file to "RInterfaces.cpp", if it does not already exist there.
4. Run "devtools::check()" to make sure that there are no compilation errors.


***
Common Errors: 

1. I got a "undefined symbol: Rcppajdsojdsaodj" error. 
   -> Look to see if that is defined in a .cc file in the lemon directory. If it is, move it to the src directory and rename it to have the suffix cpp. 
2. I'm getting results that seem off, and I don't know why.
   -> Please check that you're using 0-based indexing in rLemon, and not 1-based indexing. Due to how we are processing graphs, using 1-based indexing will cause problems.
