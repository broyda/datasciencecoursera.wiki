# [Draft only]
## Multiple regression
1. Feature scaling is required only for 1 variable linear regression. Not required for multiple variable regression.  
2. Dummy variable trap - The python class will automatically take care of eliminating 1 dummy variable. No programming needed.  
3. Model selection (backward, forward) - taken care by the python class
4. Same Python class used for simple and multiple regression  
5. Visualization not possible for multiple regression. Say, for 4 variables and 1 dependent variable, we need 5-D.
6. The higher the R-squared value, better the model. R-squared = 1 - (SSres/SSavg). Lower the SSres, the closer is R-squared to 1 and therefore, the better the model.