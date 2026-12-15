# Summary of Findings
From a visualization perspective, we can see that the majority of vehicles in the dataset are from the years 2010 to 2019, with a peak around 2015. 
The top manufacturers in the dataset include Ford, Chevrolet, Toyota, and Honda. 
In terms of odometer readings, most vehicles fall within the 0-100k range, indicating that many of these used cars have relatively low mileage. Less milage obviously being more attractive to buyers.
Pricing analysis shows that the average price of used cars in the dataset is around $19,766, with a wide range of prices from $500 to $500,000.
2021 saw the highest average price for used cars. 

In fact, the year of a vehicle is the most important feature in determining its price, as evidenced by the high correlation between year and price.
This could, however, be due to the fact that newer vehicles are generally more expensive than older ones, and that the dataset contains a large number of vehicles from recent years. Certain global factors around 2021 could also have played a role in the spike in average prices.

After a vehicle's year, the next most important features in determining price (in order) are model, odometer readings, and manufacturer. Suggesting that buyers are looking for specific models, lower mileage, and reputable manufacturers when purchasing a used car.

Recommendations for selecting used cars to sell:
- Prioritize newer vehicles (2015 and later) with lower odometer readings (less than 100k miles) from manufacturers such as Ford, Chevrolet, Toyota, and Honda.
- Analyze inventory by popular models and their average prices to identify potential high-demand vehicles.

# CRISP-DM Summary:
1. Business Understanding: The goal of this analysis is to gain insights into the used car market, identify trends among the columns, and build predictive models for pricing based on a vehicle's specifications.
2. Data Understanding: The dataset contains information about 400K sold used cars, including various vehicle features such as the region, year, manufacturer, model, condition, mileage, price, and other relevant details about each car. The data types of the columns were examined to understand the structure of the dataset.
3. Data Preparation: The dataset was cleaned and preprocessed by handling missing values, removing outliers, and encoding categorical variables.
