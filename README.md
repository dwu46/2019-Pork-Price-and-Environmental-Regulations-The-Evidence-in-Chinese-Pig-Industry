# 2019-Pork-Price-and-Environmental-Regulations-The-Evidence-in-Chinese-Pig-Industry
To preserve the research outcome which indicates how China environmental policies associate with pork price, that matters for price index.

The study is completed by Darren Tsung-jen Wu, Joan Mok and Kaycee Chen in 2019

Here is an English summary of the report ***Pork Price and Environmental Regulations: The Evidence in Chinese Pig Industry***, which investigates how environmental policies and macroeconomic factors affected Chinese pork prices from 2007 to 2017:

  * **Research Background & Motivation**:
    
      * Pork accounted for 77.3% of China's total meat consumption in 2018, but prices experienced severe fluctuations after 2007.
      * Environmental pollution from pig farming led to stricter regulations (e.g., restricted breeding areas and higher compliance costs).
      * The study conducts an empirical analysis based on panel data across 30 Chinese provinces/regions (excluding Tibet) from 2007 to 2017 to analyze this relationship.

  * **Data & Methodology**:
    
      * **Variables**: Dependent variable is annual pork price (`pork_price`). Key independent variables include environmental regulation intensity (`envir`), chicken price (`Chick_price`), corn price (`Corn_price`), per capita disposable income (`DI`), $\\text{SO}\_2$ emissions (`$\text{SO}_2$`), and time control (`year`).
      * **Data Transformations**: Logarithmic and square root transformations were applied to skewed variables.
      * **Multicollinearity & Selection**: Wasted water discharge (`ww`) was dropped due to high VIF values, and pollution treatment expenditure (`exp`) was excluded via backward regression to optimize model fit.

  * **Key Empirical Findings**:
    
      * **Negative Impact of Environmental Regulations**: Environmental regulation intensity (`Lnenvir`) is negatively correlated with pork prices (coefficient of -0.0533), suggesting that stronger regulations lead to lower pork prices over the studied period.
      * **Complementary Meat Consumption**: Chicken price (`Chick_price`) shows a significant positive relationship with pork price, indicating that chicken functions more as a complementary good rather than a substitute in this model context.
      * **Feed Costs & Trends**: The time trend (`year`) is positive and significant. Corn price (`Corn_price`) is negatively related to pork price, while $\\text{SO}\_2$ emissions (`SqrSO2`) have no statistically significant impact.

  * **Validation & Robustness Checks**:
    
      * **Residual Analysis**: Standardized residuals in the Q-Q plot follow an approximately normal distribution, confirming model fit reliability.
      * **Regional Scalability**: When split by region, the negative impact of environmental regulation remains statistically significant in Eastern China (at the 10% level) but is statistically insignificant in the Mid-West region.
      * **Time-Lagged Model**: Introducing a 2-year lag for environmental regulations (`Lnenvir (t-2)`) results in a more substantial negative coefficient (-0.643), demonstrating that environmental policy implementations require time to take full effect.

Would you like any further details on specific regression models, regional differences, or variable definitions?

