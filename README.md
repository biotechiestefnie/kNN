# Working with the kNN Algorithm to Predict Fertilizer Type for a Crop Based on Various Features
#### Author: Stefanie Moreno
#### Practicum I for DA5030 at Northeastern University
#### July 2, 2025


## Introduction

This report is a culmination of approaches for data wrangling to produce a 
meaningful training dataset for a kNN model. k-Nearest Neighbors is a simple, 
lazy supervised machine learning model that predicts the identity or 
characteristics of new and unknown individual data points based on how close 
they are located to already present, labeled data points. Essentially, proximity 
is a measure of similarity. The quantity of labeled datapoints to be used for each 
prediction is represented by "k": a critical hyperparameter that balances the model's 
local sensitivity versus the ability to distinguish patterns in the data. 

A very small k value results in noisy decision boundaries and hjigh sensitivity 
to outliers in the training data, as well as overfitting and large variance. 
The model will be highly flexible, but small changes in the training data could 
lead to large changes in the decision boundary, and the model will fail to 
recognize underlying patterns. 

A very large k value will make the model more rigid and more influenced by 
the distribution of data. Decision boundaries will be oversimplified, 
failing to capture important local patterns. The model will be too simple to 
represent the complexity of the data, leading to predictions with high bias. 
Additionally, the algorithm will become more computational expensive because 
it must calculate distances to many more neighbors for each prediction made. 
In the extreme case where k equals the number of total data points, the model 
will always predict the majority class of the entire dataset, completely ignoring 
the proximity of points. 

An optimal k value is typically found by cross-validation to assess model performance 
across different values for k, choosing the one that provides the greatest balance 
between bias and variance. An important tip for choosing k is to use an odd number 
to prevent a scenario where there is a tie amongst neighboring groups. 

The other critical hyperparameter in the kNN algorithm is the choice of distance 
metric for measuring distances between datapoints. There are many different distance
metrics that can be applied, with the most common and stable being Euclidean Distance.
Euclidean Distance is primarily used for quantitative data and is a measure of the
true straight line distance between two points in Euclidean space. For a single group 
of data, all vectors are summed, the average is taken and baseline vector calculated, 
then the Euclidean distance is calculated by taking the difference between the two 
vectors, then take the square root of the sum of the differences. Other potential 
distance metrics include the Cosine, Manhattan, Minkowski, and Hamming Distances, 
as well as the Jaccard index for when data is binary.

The kNN algorithm is a simple, intuitive, non-parametric tool for classification or 
regression, and is an excellent choice for handling complex data. The algorithm can
be adapted for real-time machine learning, and is highly effective for applications
such as content recommendation and image classification. Despite its simplicity, kNN
performance can be as good a choice as some of the most complex classifiers available.

The limitation to kNN is that the algorithm only works best with a low number of features 
due to the "curse of dimensionality". As the number of features grows, kNN requires 
exponentially more data, which can lead to overfitting. This happens because it becomes 
difficult for the model to distinguish between relevance and noise, as datapoints become
sparse in a high-dimensional space. The algorithm weighs all features equally in distance
calculations, which can lead to irrelevant features skewing results. Furthermore, the
distances become less meaningful and kNN struggles with differing scales. 

The premise of this project is to use the kNN model to predict the best fertilizer for a
crop given data collected over nine quantitative features: soil pH, moisture percentage
rainfall, temperature, and nitrogen, carbon, phosphorous, and potassium soil contents, 
and two qualitative features: crop and soil types. The training dataset holds over 2,000 
samples, while the validation dataset consists of 200 samples. Considering the limitation 
of the algorithm, this is a large amount of data and too many features, so consideration
will be given to combining similar features or eliminating unvaluable features.

The following criteria are essential in preparing the data for the kNN model:
- Numeric variables: the algorithm strictly accepts only quantitative data
- Addressing missing data: if data is missing the distance between samples cannot
                           be calculated
- Rescaling/standardizing data: Variables on a large scale will dominate the
                                distance metric
- Reducing dimensionality: Feature selection reduces the dimensionality of the input
                           space

  kNN is an easy to implement algorithm that requires no training before making predictions.
  It is a very powerful model that is used widely for cluster-based classification or
  identification. This project will walk through the steps of kNN implementation, with great
  emphasis on feature engineering to optimize prediction accuracy for fertilizer type given a
  crop species and a specified set of conditions.


  ## Steps in the Practicum

  The following steps were applied in constructing this report, which has been rendered in
  markdown format and committed to the following GitHub repository:
          https://github.com/biotechiestefnie/knn
  The report was written in an introduction-procedure (in R programming language)-analysis,
  where the analyses are indicated as "Journal Entries" and include in-line code to accommodate
  different datasets as long as they are labeled identically.

  1. Exploratory Data Analysis
  2. 

  
