# To Do

- Organize all sketch code. I mean it is necessary to group chunks of code and give to this groups a name.
- Fit winner model with all data and then Plot the variables of the winner model and also the prediction.
  -  [x] Create plot with variables of the winner model [all data]
  -  [ ] Fit winner model with all data
  -  [ ] Do predictions
  -  [ ] Plot predictions
- Edit docstring of the function
- Apply Cross Validation

# Done

- Plot learning curves
  - [x] Melt df_summary
  - [x] Create new name variable into melted df
  - [x] Create plot
- Use function with all data
- Why when it is plotted priceLog10 vs demandLog10 [all data] and it is added prediction using its own arguments to do that I don't remember the function and its argument, the regression is fitted, but when I am gonna fit the model using sklearn Regression it is produced a error.
  - Plot X vs Y, X_train vs Y_train and X_test vs Y_test and compare them
  - Try np.polyfit() and sns.regplot() methods.
    - *The methods of plots remove negative values first after fit the model*
- Try models that capture no linearity relationship
- Incorporte into the function the possibility of modify fit_intercept argumento of the method linearRegression [LinearRegression(fit_intercept=False)]
- Incorporate into the function the possibility of fitting models with variable demand transformed by Log10
- Run function using only positive energy's price
- Analyse negatives prices
  - How many negatives prices there are?
    - **There are only three negatives prices, very few of them. So they will be deleted.**
- Test the possibility of modify fit_intercept argumento of the method linearRegression [LinearRegression(fit_intercept=False)] and Test the possibility of fitting models with variable demand transformed by Log10. *Models with priceLog10 were not fitted, raised erros*
- Use SSH protocol to securetly clone repositories. SSH is the Secure Shell Protocl which provides a secure channel over an unsecured network.
- Create Documentation of the last function.
- What is and how to detect overfitting? Overfitting is a possible cause of poor generalization performance of a predictive model [Model Performance on training data is significantly better than the performance on testing data ]. Overfitting can be analyzed for machine learning models by varying key model hyperparameters using learning curves [plot model behavior with train and test dataset]. Although overfitting is a useful tool for analysis, it must not be confused with model selection. Always select a model with best behavior in unseen data. [Good Blog: https://machinelearningmastery.com/overfitting-machine-learning-models/]. Possible solutions: reduce complexity of the model.
- What is and how to detect underfitting? Undefitting is when your model have bad performance in train and test datasets or its performance are worse in train dataset than test dataset. The way to detect it is ploting learning curves. [Good Blog: https://towardsdatascience.com/is-your-model-overfitting-or-maybe-underfitting-an-example-using-a-neural-network-in-python-4faf155398d2]. Possible solution: increase complexity of the model.
- Is better a low RMSE or a Hihg RMSE? The best model is which with lowest RMSE value.
- Create a function that allow create model standarizing variables and using different grades of demand variable [split data, preprocessing[standarize], fit model, get predictions, evaluate and store main information]
- Get all combination from two or more lists python
- Get predictions using model_train over X_test data and finally evaluate it.
- Evaluate the model. To do that it is necessary split data in train and test data.
- Create new variables: apply standardize technique over demand and price variable.
- Create scatterplot using demandStandardized and PriceStandardized.
- Fit polynomial Regression using demand and prices standardized. For do that it is neccessary create others variables that represent higher degrees of variable demand. 
- Plot predictions genereted by the model.