# Used Car Price Prediction and Clustering

A Data Analysis course project at Université Antonine by **Ali Jabak and Ammar Khalil**. We analyzed 4,009 used-car listings to predict listed prices and group cars by age, mileage, and price.

## Open the analysis

[View the notebook](DataAnalyst_Project.ipynb). It includes data cleaning, exploratory charts, both models, and their saved outputs.

1. Download `used_cars.csv` from [Taeef Najib’s Used Car Price Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/taeefnajib/used-car-price-prediction-dataset).
2. Open `DataAnalyst_Project.ipynb` in Google Colab.
3. Run the first code cell and select the CSV when prompted. Run the remaining cells in order.

The notebook uses Python, pandas, Matplotlib, and scikit-learn.

## Exploratory analysis

The median asking price was **$31,000**. A handful of expensive listings stretched the price axis in the plots.

![Listed price distribution and mileage versus price](figures/price-distribution.png)

## Model results

| Method | Result |
| --- | --- |
| Decision Tree regression | On 802 held-out listings, MAE was **$23,865.38** and RMSE was **$137,845.44**. The large errors limit the model’s usefulness for pricing. |
| K-Means clustering | **Three clusters** gave the highest silhouette score (**0.468**) among the tested values of k from 2 to 6. Two large groups differed in age, mileage, and price. The third contained three unusually expensive cars. |

![K-Means clusters plotted by mileage and listed price](figures/kmeans-clusters.png)
