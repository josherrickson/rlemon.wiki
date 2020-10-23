Welcome to the rlemon wiki!

To add functions from lemon to rlemon:

1. Add the corresponding functions to the corresponding header file under src
2. Run "Rcpp::compileAttributes()", and check that "RcppExports" got updated with the functions you want
3. Add the header file to "RInterfaces.cpp", if it does not already exist there.
4. Run "devtools::check()" to make sure that there are no compilation errors.