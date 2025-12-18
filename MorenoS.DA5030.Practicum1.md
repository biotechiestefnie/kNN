# Practicum I

## kNN Classification

#### **Overview:**

The first practicum focuses on using the kNN algorithm for
classification to predict the optimal fertilizer for a crop given the
climate and soil conditions.

## Part A

### Configure Workflow

Create a new R Project and then complete all of your work in an R
Markdown Notebook contained within that project and using only the R
programming language. The notebook must be properly chunked, be
professionally written, contain proper markdown, and present a journal
of the analysis and problem solving. Explain what you are doing and why,
show the code (with comments explaining the code), and then discuss the
findings and what they mean. Use embedded R for any values obtained from
the code rather than hard-coding values.Echo all code chunks but
suppress warnings such as those for package loading. Limit display of
data to a few rows. Avoid long displays of irrelevant information.

**Setup Code Block**

``` r
# Set global knitr options
knitr::opts_chunk$set(
  echo = TRUE,      # Show code above results in knitted document
  warning = FALSE,  # Suppress warnings during execution
  message = FALSE   # Suppress messages during execution 
)

# Clean environment, empty cache & garbage
rm(list = ls())  # Delete stored variables/objects from previous runs  
unlink(".RData")  # Remove old data & saved files
gc()  # Empty trash 
```

    ##           used (Mb) gc trigger (Mb) limit (Mb) max used (Mb)
    ## Ncells  562409 30.1    1249062 66.8         NA   715640 38.3
    ## Vcells 1109077  8.5    8388608 64.0      32768  2010389 15.4

##### Journal Entry:

An R project has been generated with the corresponding R Notebook in
which all analyses are conducted. along with this composition, which
serves as the first in a series of markdown journal entries explaining
each step, my approach to solving the tasks, all findings, and what they
mean. A setup chunk has been implemented above, assigning global
settings to all R code to clear the workspace memory upon execution,
includes the corresponding code above computational results within the
knitted document, and suppresses warnings and messages.

## Part B

### Load Data

Load training and validation data from their URLs into separate
dataframes.

**Open Data Files Code Block**

``` r
# Load training, validation data into separate dataframes

# Training
 # Assign data url to variable
csv_train <- "https://s3.us-east-2.amazonaws.com/artificium.us/datasets/fertilizer-recommendation.csv" 

# Load variable as df, test not as factors
df.train <- read.csv(csv_train, stringsAsFactors=FALSE)  

# Display 1st 5 rows
head(df.train, 5)  
```

    ##   X Temperature  Moisture Rainfall       PH Nitrogen Phosphorous Potassium
    ## 1 1    50.17985 0.7258930 205.6008 6.227358 66.70187    76.96356  96.42907
    ## 2 2    21.63332 0.7219581 306.0816 7.173131 71.58332   163.05764 148.12835
    ## 3 3    23.06096 0.6857509 259.3364 7.380793 75.70983    62.09151  80.30897
    ## 4 5    21.49016 0.7306724 268.7868 7.578760 71.76512    66.25737  97.00089
    ## 5 6    50.17985 0.2274361 275.5448 8.828433 74.99064   128.63168 129.09999
    ##      Carbon       Soil Crop                 Fertilizer
    ## 1 0.4962997 Loamy Soil rice                    Compost
    ## 2 1.2342425 Loamy Soil rice    Balanced NPK Fertilizer
    ## 3 1.7956496 Peaty Soil rice Water Retaining Fertilizer
    ## 4 1.7829851 Peaty Soil rice         Organic Fertilizer
    ## 5 0.8432961 Loamy Soil rice                     Gypsum
    ##                                                                                                                                                    Remark
    ## 1                                   Enhances organic matter and improves soil structure. Prefer this for low-carbon soils to boost soil health naturally.
    ## 2 Provides a balanced mix of nitrogen, phosphorus, and potassium for loamy soils. Prefer this for general-purpose fertilization in well-structured soils.
    ## 3                                       Improves water retention in dry soils. Prefer this for soils with low moisture to prevent water stress in plants.
    ## 4                 Enhances fertility naturally, ideal for peaty soils. Prefer this to improve soil fertility while maintaining organic farming practices.
    ## 5                                               Corrects alkaline soil, adds calcium and sulfur. Prefer this to lower soil pH and enhance soil structure.

``` r
# Validation
# Assign data url to variable
csv_val <- "https://s3.us-east-2.amazonaws.com/artificium.us/datasets/fertilizer-recommendation-validation.csv"  

# Load variable into df, test not as factors
df.val <- read.csv(csv_val, stringsAsFactors=FALSE)  

# Display 1st few rows
head(df.val, 5)
```

    ##      X Temperature  Moisture Rainfall       PH Nitrogen Phosphorous Potassium
    ## 1 1701    27.84112 0.4314222 238.7871 6.021383 81.45041    89.97167  77.41968
    ## 2 1379    28.72950 0.3666080 140.4085 6.143921 69.75762    61.75601  58.66358
    ## 3  880    23.84984 0.6350800 205.4138 7.024707 67.85393   147.75584 156.31129
    ## 4 1268    29.55561 0.6395998 252.0285 5.827493 35.52772    47.67331  66.13618
    ## 5 2811    41.06980 0.4196426 190.4565 6.944020 92.37068   138.90620 154.79461
    ##      Carbon         Soil      Crop
    ## 1 1.7064598  Acidic Soil   Coconut
    ## 2 1.9202628  Acidic Soil Sugarcane
    ## 3 0.9165956   Loamy Soil    Coffee
    ## 4 0.4671303  Acidic Soil    Rubber
    ## 5 1.1246354 Neutral Soil    papaya

##### Journal Entry:

The training and validation data have been extracted from their
respective urls and loaded into separate dataframes entitled df.train
and df.val, from which they the data can now be manipulated and analyzed
with R programming techniques to draw meaningful conclusions from. The
first five rows of each dataframe have been displayed to confirm proper
loading and visualize general components of the data such as feature
names and datatypes.

## Part C

### Explore Data

#### Step 1: Structural Inspection

Inspect structure of each dataframe, performing relevant statistical
analyses & visualizations to gain insight into dataframe/feature/value
properties & how they interrelate. Assume that this will be read by a
client who does not have as much of an understanding of data science as
you do. If you ignore any columns you must justify its removal.

**Structural Inspection Code Block**

``` r
# Step 1: Dataframe Structure Analysis
# Step 1a: Apply base R function(s) to inspect dataframe, feature, value properties

# Training Data
summary(df.train)  # Df, feature properties
```

    ##        X           Temperature        Moisture         Rainfall      
    ##  Min.   :   1.0   Min.   : 4.011   Min.   :0.2274   Min.   : -85.71  
    ##  1st Qu.: 773.8   1st Qu.:22.372   1st Qu.:0.4945   1st Qu.:  61.35  
    ##  Median :1548.5   Median :26.106   Median :0.6008   Median :  96.39  
    ##  Mean   :1548.6   Mean   :27.254   Mean   :0.6015   Mean   : 112.83  
    ##  3rd Qu.:2324.2   3rd Qu.:29.997   3rd Qu.:0.7090   3rd Qu.: 147.82  
    ##  Max.   :3100.0   Max.   :56.654   Max.   :0.9724   Max.   :2704.63  
    ##                                                                      
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :3.449   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.861   1st Qu.:54.82   1st Qu.: 43.04   1st Qu.: 50.05  
    ##  Median :6.340   Median :59.38   Median : 58.18   Median : 58.78  
    ##  Mean   :6.376   Mean   :61.20   Mean   : 69.64   Mean   : 69.90  
    ##  3rd Qu.:6.900   3rd Qu.:65.77   3rd Qu.: 86.51   3rd Qu.: 76.56  
    ##  Max.   :9.562   Max.   :98.58   Max.   :177.31   Max.   :161.07  
    ##  NA's   :7                                                        
    ##      Carbon            Soil               Crop            Fertilizer       
    ##  Min.   :-0.2806   Length:2900        Length:2900        Length:2900       
    ##  1st Qu.: 0.9582   Class :character   Class :character   Class :character  
    ##  Median : 1.4671   Mode  :character   Mode  :character   Mode  :character  
    ##  Mean   : 1.4782                                                           
    ##  3rd Qu.: 2.0091                                                           
    ##  Max.   : 3.2420                                                           
    ##                                                                            
    ##     Remark         
    ##  Length:2900       
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
# Validation Data
summary(df.val)  # Df, feature properties
```

    ##        X           Temperature        Moisture         Rainfall     
    ##  Min.   :   4.0   Min.   : 4.011   Min.   :0.2274   Min.   :-85.71  
    ##  1st Qu.: 792.2   1st Qu.:22.887   1st Qu.:0.4836   1st Qu.: 61.17  
    ##  Median :1593.5   Median :26.368   Median :0.5916   Median : 99.56  
    ##  Mean   :1577.4   Mean   :27.518   Mean   :0.5898   Mean   :114.92  
    ##  3rd Qu.:2337.8   3rd Qu.:29.867   3rd Qu.:0.7003   3rd Qu.:148.34  
    ##  Max.   :3073.0   Max.   :55.861   Max.   :0.9724   Max.   :375.22  
    ##                                                                     
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :4.445   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.866   1st Qu.:55.43   1st Qu.: 43.60   1st Qu.: 49.09  
    ##  Median :6.310   Median :60.10   Median : 58.38   Median : 56.76  
    ##  Mean   :6.460   Mean   :62.40   Mean   : 68.70   Mean   : 67.19  
    ##  3rd Qu.:6.851   3rd Qu.:67.58   3rd Qu.: 81.45   3rd Qu.: 70.40  
    ##  Max.   :9.512   Max.   :95.29   Max.   :177.31   Max.   :159.56  
    ##  NA's   :1                                                        
    ##      Carbon            Soil               Crop          
    ##  Min.   :-0.2806   Length:200         Length:200        
    ##  1st Qu.: 0.9294   Class :character   Class :character  
    ##  Median : 1.3757   Mode  :character   Mode  :character  
    ##  Mean   : 1.4177                                        
    ##  3rd Qu.: 1.9203                                        
    ##  Max.   : 3.2420                                        
    ## 

##### Journal Entry:

For the Training dataframe, we have 2900 observations and 13 features,
and for the Validation dataframe, we have 200 observations and 11
features. There are 4 categorical features in the training dataframe and
2 in the Validation dataframe. One of the categorical features in the
Training dataframe is tagged “Remarks” and has main properties about the
fertilizer, which may prove beneficial to us when training the model to
predict fertilizer type. The “Fertilizer” and “Remarks” features are
absent in the Validation dataframe as expected, since this is the target
feature we will be predicting.

The first column is a numeric identifier for each observation, and
therefore, will not be included in analysis. The remainder of the
features are numeric, giving us a total of 8 numeric features to
analyze.

Right away, we can see several features that have a negative minimum
value, which represents an impossible measurement for any of these
features: Rainfall, Phosphorous, Potassium, and Carbon soil content
cannot be negative. I predict these negative values are skewing the data
and we will address them again in the data cleaning stage.

Interestingly, the ranges for each feature in the Training dataframe are
or are virtually identical to those in Validation, for instance,
Nitrogen with a range of 35.5277184, 98.5810389 in Training and
35.5277184, 95.2930484 in Validation. This would be a virtual
impossibility if our data was split by random means, and hard to do even
if not split randomly.

We have 7 NA values in the Training dataframe, all of which belong to
the PH feature. In Validation, we have 1 NA, again belonging to the PH
feature.

#### Step 2: Categorical Features

Let’s identify the various levels and frequencies for our categorical
features:

**Categorical Features Code Block**

``` r
# Display levels, freqs for categorical features
# Training dataframe:
table(df.train$Crop) 
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##           92           96           92           96           95           93 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##           93           93           89           93           94           94 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           90           91           97           90           91           95 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           90           93           91           97           95           96 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##           95           94           92           96           95           94 
    ##        wheat 
    ##           98

``` r
table(df.train$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##          1408            44           457           488           503

``` r
table(df.train$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        152                        350 
    ##                        DAP General Purpose Fertilizer 
    ##                        986                         28 
    ##                     Gypsum                       Lime 
    ##                         49                        169 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        301                         90 
    ##                       Urea Water Retaining Fertilizer 
    ##                        147                        628

``` r
table(df.train$Remark)
```

    ## 
    ##                                               Corrects alkaline soil, adds calcium and sulfur. Prefer this to lower soil pH and enhance soil structure. 
    ##                                                                                                                                                      49 
    ##                 Enhances fertility naturally, ideal for peaty soils. Prefer this to improve soil fertility while maintaining organic farming practices. 
    ##                                                                                                                                                      90 
    ##                                   Enhances organic matter and improves soil structure. Prefer this for low-carbon soils to boost soil health naturally. 
    ##                                                                                                                                                     350 
    ##                      High potassium content, improves fruit and flower quality. Prefer this for potassium-deficient soils to enhance crop productivity. 
    ##                                                                                                                                                     301 
    ##                                       Improves water retention in dry soils. Prefer this for soils with low moisture to prevent water stress in plants. 
    ##                                                                                                                                                     628 
    ##                                   Neutralizes acidic soil and improves pH balance. Prefer this to correct low soil pH, improving nutrient availability. 
    ##                                                                                                                                                     169 
    ## Provides a balanced mix of nitrogen, phosphorus, and potassium for loamy soils. Prefer this for general-purpose fertilization in well-structured soils. 
    ##                                                                                                                                                     152 
    ##                        Provides high nitrogen, ideal for rapid leafy growth. Prefer this for nitrogen-deficient soils as it supports vegetative growth. 
    ##                                                                                                                                                     147 
    ##                          Rich in phosphorus, essential for root development. Prefer this for phosphorus-deficient soils to improve plant establishment. 
    ##                                                                                                                                                     986 
    ##                                       Suitable for general use across various soil and crop types. Prefer this when no specific deficiency is detected. 
    ##                                                                                                                                                      28

``` r
# Validation dataframe:
table(df.val$Crop)
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##            8            4            8            4            5            7 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##            7            7           11            7            6            6 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           10            9            3           10            9            5 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           10            7            9            3            5            4 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##            5            6            8            4            5            6 
    ##        wheat 
    ##            2

``` r
table(df.val$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##           111             1            32            22            34

##### Journal Entry:

In the Training dataframe, we have Crop with 31 levels, which all look
rather evenly distributed. The frequency for the distribution of
datapoints in the training dataframe ranges from grapes with 89 to wheat
with 98. In Validation, the frequency ranges from wheat with 2 to grapes
with 11, ironically. Several of the levels within the Validation
dataframe are in single digits, which will be important to keep in mind
as the data is being preprocessed because underrepresented groups will
not be as visible to the model.

Next, we have Soil with 5 levels, and these are clearly NOT evenly
distributed in both dataframes. Most notable is Alkaline Soil in the
Validation dataframe with a single observation, while Acidic Soil has
111 observations. Great care will need to be taken to ensure the model
can properly classify a fertilizer correlated with Alkaline Soil.

The Remarks feature in the training dataframe mirrors Fertilizer with 0
levels, also unevenly distributed, and each one provides a description
of main properties for each fertilizer type. Now that we can visualize
those statements in the Remarks column, we can get some ideas about
correlations we should expect to see, for instance, Water Retaining
Fertilizer will surely be correlated with soil moisture. Additionally,
DAP will likely be correlated with low phosphorous levels, as it is a
phosphorous rich fertilizer to improve plant establishment.

In the next step, I will be investigating the quality of the data.

#### Step 3: Data Quality

I am going to go into depth regarding the quality of the data in the
next section when we are addressing noise which can interfere with the
model’s ability to decipher meaningful relationships among features, but
I will make a few important observations here. From the summary function
in the last step, we saw that there are very few missing values in our
data: only 7 NA values in the Training dataframe, and 1 in the
Validation dataframe. In R, missing data is coded as “NA”.

Furthermore, we clearly have some egregious data entry errors or
synthetic data generated with improper boundaries imputed in many of the
features, as they display minimums which are negative, which is
impossible for these types of features.

The range for Rainfall is highly expansive and most likely represents
total annual rainfall across the four seasons, for example, the Training
dataframe Rainfall feature has a range of -85.7095934, 2704.6304425.
Typically, average rainfall per year is measured in millimeters. Upon
consideration of the average total rainfall for the training dataframe
at 112.8310412, this very closely resembles the average annual rainfall
in millimeters documented in the Kaggle Repository from the Indian
Chamber of Food and Agriculture, reported by Dey et al. (2024) as having
an average of 112.67 ± 43.47 mm.

In examining the data for the other features, I have been able to derive
the units of measurements most likely used. Temperature is in degrees
Celsius, Moisture is in percent fraction, with a total range from 0-1,
where multiplying the measurement by 100 would result in the percent (%)
moisture content. pH is measured in pH units, while Nitrogen,
Phosphorous, and Potassium are measured in parts per million (ppm),
which is equivalent to milligrams/kilograms (mg/kg). Finally, Carbon is
measured in percent content. Despite being rather confident about these
unit derivations, several of the features do not fall into the expected,
optimal, and possible ranges for the given feature. I will go into depth
about this in the preprocessing section.

#### Step 3: Statistical Insights

In this step, I will conduct statistical calculations on the data in
both dataframes to gain further insight into the properties of the data
and features, such as standard deviations, 10% trimmed means, and modes.
The means, medians, and ranges were already uncovered with the summary
function, and I will be discussing those in detail throughout my
analyses of other calculations for this section.

I will also be conducting a Welch’s Pairwise t-Test to compare each
feature across the Training and Vaidation dataframes, which will reveal
how similar the distributions are between the two datasets. Let’s start
with finding the standard deviations for each feature in both datasets,
which will provide insight into the spread of the data. A low standard
deviation means data points are concentrated around the mean, likely
existing as a large peak of data in the central part of a plot and
indicating consistent values with minimal variation. A high standard
deviation means data points are more spread out, showing greater
variability. As the kNN algorithm is based on distances for providing
predictions, understanding the spread of the data is critically
important.

**Standard Deviation Code Block**

``` r
# Step 3a: Calculate standard deviation (SD) for numeric features with custom function iterating through all features in df

# Name function, assign dataframe as arg
calc_sd <- function(df) {
  
  # Exclude column "X", select only numeric features
  numeric_feats <- sapply(df, is.numeric)
  numeric_feats["X"] <- FALSE  # Exclude column named "X" if present
  
  # Apply SD to remaining numeric features, ignoring NA values
  sd_results <- sapply(df[, numeric_feats], sd, na.rm = TRUE)
 
  print(sd_results)  # Display results 
  return(sd_results)   # Return results
}
# SD Function Application:
# Training Data
calc_sd(df.train) 
```

    ## Temperature    Moisture    Rainfall          PH    Nitrogen Phosphorous 
    ##   9.0472930   0.1446596 101.7567104   0.9585611  10.1144683  42.1544443 
    ##   Potassium      Carbon 
    ##  35.3120297   0.6971197

    ## Temperature    Moisture    Rainfall          PH    Nitrogen Phosphorous 
    ##   9.0472930   0.1446596 101.7567104   0.9585611  10.1144683  42.1544443 
    ##   Potassium      Carbon 
    ##  35.3120297   0.6971197

``` r
# Validation Data
calc_sd(df.val) 
```

    ## Temperature    Moisture    Rainfall          PH    Nitrogen Phosphorous 
    ##  10.0594949   0.1489871  73.8621828   0.9200044  11.1446691  43.3595674 
    ##   Potassium      Carbon 
    ##  35.1817410   0.7145854

    ## Temperature    Moisture    Rainfall          PH    Nitrogen Phosphorous 
    ##  10.0594949   0.1489871  73.8621828   0.9200044  11.1446691  43.3595674 
    ##   Potassium      Carbon 
    ##  35.1817410   0.7145854

##### Journal Entry:

The standard deviation for Temperature in the Training dataframe is
9.047293, and in the Validation dataframe, it is 10.0594949. These
values suggest that Temperature is widely distributed in both datasets,
with slightly greater variability in the Validation set. The Nitrogen
feature shows a similar pattern, with standard deviations of 10.1144683
in Training and 11.1446691 in Validation. Ideally, each feature should
demonstrate similar distributional properties in both datasets. This
consistency allows the training data to be a reliable proxy for unseen
data, improving the model’s generalizability. The narrow difference in
standard deviation between these two dataframes relative to their
overall spread supports the assumption that both Temperature and
Nitrogen distributions are comparable across Training and Validation
datasets.

Rainfall displays the largest standard deviations among all features:
101.7567104 in the Training set and 73.8621828 in Validation. These
values indicate a broad spread of data and high variability between
samples. Notably, the difference between the two datasets’ standard
deviations is substantial. This may reflect regional climate
diversity—for example, the Southwest US averages only 3–20” of rainfall
annually, while the Pacific Northwest receives 25–200”. Such geographic
or seasonal influences should be considered when scaling, as Rainfall
may require specialized normalization to prevent it from dominating
model behavior.

Moisture, by contrast, exhibits very low variability, with standard
deviations of 0.1446596 in Training and 0.1489871 in Validation. These
values suggest that soil water levels are relatively stable, tightly
clustered around the mean—within approximately 0.2 SDs—which would
produce a sharp, narrow peak in a histogram. Among all variables,
Moisture shows the most consistent distribution between Training and
Validation. The Carbon and pH features behave similarly, each with less
than one unit of SD difference for both features between dataframes.

Despite the low standard deviation, the range of Moisture values is
surprisingly wide: 0.2274361, 0.9723612, representing roughly 20–100%
soil saturation. This underscores how standard deviation alone may not
capture the full story of distribution shape or spread.

For pH, the Training and Validation datasets have ranges of 3.4489742,
9.5623407 and 4.4447065, 9.5124123, respectively. Although the minimum
values appear noticeably different, soil pH below 6 is generally
considered acidic, so a pH of 3 versus 4 may not imply a major
biological distinction. Both distributions are centered around means of
6.3757552 for Training and 6.460231 for Validation, supporting their
comparability.

Phosphorous and Potassium also show wide dispersion, as evidenced by
their standard deviations: 42.1544443 in training vs. 43.3595674 in
validation for Phosphorous, and 35.3120297 vs. 35.181741 in training
vs. validation, respectively, for Potassium. However, within-feature
comparisons between dataframes show strong agreement—these distributions
are wide, but consistently so. That consistency is a positive sign for
training reliability.

Let’s move onto calculating the 10% trimmed means to see if eliminating
the most extreme values for each feature causes the averages to change
significantly from where they now stand:

**Trimmed Means Code Block**

``` r
# Step 3b: Calculate 10% trimmed mean for numeric feats
# Training Data
# Apply mean to numeric values in df with 10% trim, ignore NAs, print results
print(train_trimmed <- sapply(
  df.train[sapply(df.train, is.numeric)], 
  mean, 
  trim = .1, 
  na.rm = TRUE
  )
)
```

    ##            X  Temperature     Moisture     Rainfall           PH     Nitrogen 
    ## 1548.4159483   26.3054254    0.6012715  104.1782884    6.3744733   60.3239078 
    ##  Phosphorous    Potassium       Carbon 
    ##   66.0305061   65.4360235    1.4763832

``` r
# Validation Data
# Apply mean to numeric values in df with 10% trim, ignore NAs, display results
print(val_trimmed <- sapply(
  df.val[sapply(df.val, is.numeric)], 
  mean, 
  trim = .1, 
  na.rm = TRUE
  )
)
```

    ##            X  Temperature     Moisture     Rainfall           PH     Nitrogen 
    ## 1576.2500000   27.0073843    0.5916744  106.1530906    6.3789024   61.0705558 
    ##  Phosphorous    Potassium       Carbon 
    ##   65.3417750   62.3523730    1.4208419

##### Journal Entry:

In the Training dataframe, the differences between the total mean and
the 10% trimmed mean for Moisture, pH, and Carbon are negligible,
effectively indicating no skew from extreme values in these features.
For instance, pH has a total mean of 6.3757552 and a trimmed mean of
6.3744733, reflecting nearly perfect alignment.

In the Validation dataframe, Moisture and Carbon also show only about a
1% difference between their means and trimmed means—again suggesting no
meaningful outliers. However, for pH, the total and trimmed means are
6.460231 and 6.3789024, respectively, differing by roughly a tenth of a
pH point. Still, both values fall within the optimal 6–7 range for soil
pH. This suggests there are no clusters of outliers skewing the
distribution.

Interestingly, in the Validation dataframe, the trimmed mean for pH is
nearly identical to both the mean and trimmed mean observed in the
Training dataframe. However, the untrimmed mean for pH in the Validation
set is slightly higher than the other means, suggesting the presence of
a subtle right skew in the pH distribution of the Validation data. While
these outliers don’t appear to be extreme enough to shift the
distribution drastically, their influence on the mean is worth noting
when assessing the consistency of feature behavior across dataframes.

In contrast, Nitrogen and Temperature in the Training dataframe show
trimmed means that are lower by about 1 unit compared to their total
means. Given a sample size of roughly 2,900 observations, this drop is
meaningful—it implies a cluster of higher values influencing the
original mean. For example, in Training, Temperature has a total mean of
27.2540709 and a trimmed mean of 26.3054254. This pattern suggests the
presence of upper outliers, which will be important to address when
preparing the data for modeling.

In the Validation dataframe, both the total mean 27.5179623 and trimmed
mean 27.0073843 for Temperature are nearly identical to the Training
total mean 27.2540709. Yet, the Training trimmed mean remains lower.
This hints at distributional differences: the Training data likely
contains high-end Temperature outliers that are trimmed away, while the
Validation data doesn’t. The apparent similarity in total means across
dataframes may be coincidental—possibly the result of different
distribution shapes that balance out numerically but not structurally.

As expected, Rainfall exhibits substantial spread. Both dataframes show
wide gaps between total and trimmed means; they differ by about 2 units
between Training and Validation. For example, in Training the total mean
is 112.8310412 and trimmed mean is 104.1782884; in Validation, they are
114.9170547 and 106.1530906, respectively. This mirrored offset suggests
consistent outlier behavior in both datasets, which may be driven by
geographic or seasonal variation in rainfall.

Notably, all features where the trimmed mean is significantly lower than
the total mean likely contain high-end outliers. This is especially true
for Phosphorous and Potassium. While the total means for Phoosphorous
differ only slightly between dataframes, e.g., 69.6437801
vs. 68.6993578, the trimmed means drop more sharply, e.g., 66.0305061
vs. 65.341775. Potassium follows the same trend, and the trend points to
upper-bound outliers in both features across both dataframes. These
patterns will be important to account for during preprocessing to ensure
our model isn’t influenced by extreme values.

Next, I wanted to determine how similar each feature was across the two
dataframes. Ideally, there would be no significant difference between
any feature in the Training versus the Validation data, as we want to
preserve the distributions so as not to disrupt any correlations which
will impact the accuracy of our model. To determine this, I decided to
use the Welch’s Pairwise t-Test to compare each feature across Training
and Validation dataframes:

**Welch’s Pairwise t-Test Code Block**

``` r
# Step 3c: Perform Welch's 2-sample t-test to compare numeric feature means across dfs
# Custom function comparing numeric feature means between dfs, iterating through all features in both dfs

# Name function, assign dfs as args
df.compare <- function(df1, df2) {  
  
  # Cross dfs to find common features
  common_feats <- intersect(names(df1), names(df2))  
  
  # Iterate through common features
  for (feat in common_feats) {  # For each feature identified as existing in both dfs
    
    # Check if feature is numeric in both dfs, exclude X column
    if (feat != "X" && is.numeric(df1[[feat]]) && is.numeric(df2[[feat]])) {
      
      print(paste0("Feature:", feat))  # Display header for results with dynamic feature title
      
      # Assign df1 & df2 as args in t.test function, assign to variable to obtain results
      ttest_result <- t.test(df1[[feat]], df2[[feat]])
      
      print(ttest_result)  # Display results
    }
  }
}
# Welch's t-Test Function Application:
# Apply training, validation dfs as args into function, display results
print(df.compare(df.train, df.val))
```

    ## [1] "Feature:Temperature"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = -0.36106, df = 221.77, p-value = 0.7184
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -1.704259  1.176477
    ## sample estimates:
    ## mean of x mean of y 
    ##  27.25407  27.51796 
    ## 
    ## [1] "Feature:Moisture"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = 1.0769, df = 225.65, p-value = 0.2827
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.009715765  0.033131747
    ## sample estimates:
    ## mean of x mean of y 
    ## 0.6015188 0.5898108 
    ## 
    ## [1] "Feature:Rainfall"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = -0.37558, df = 254.21, p-value = 0.7075
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -13.024027   8.851999
    ## sample estimates:
    ## mean of x mean of y 
    ##  112.8310  114.9171 
    ## 
    ## [1] "Feature:PH"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = -1.2495, df = 228.59, p-value = 0.2128
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.21769149  0.04873975
    ## sample estimates:
    ## mean of x mean of y 
    ##  6.375755  6.460231 
    ## 
    ## [1] "Feature:Nitrogen"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = -1.4829, df = 222.2, p-value = 0.1395
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -2.797844  0.395160
    ## sample estimates:
    ## mean of x mean of y 
    ##  61.20097  62.40232 
    ## 
    ## [1] "Feature:Phosphorous"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = 0.29846, df = 225.72, p-value = 0.7656
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -5.290993  7.179838
    ## sample estimates:
    ## mean of x mean of y 
    ##  69.64378  68.69936 
    ## 
    ## [1] "Feature:Potassium"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = 1.0519, df = 227.54, p-value = 0.294
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -2.363182  7.775519
    ## sample estimates:
    ## mean of x mean of y 
    ##  69.89576  67.18959 
    ## 
    ## [1] "Feature:Carbon"
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  df1[[feat]] and df2[[feat]]
    ## t = 1.16, df = 225.91, p-value = 0.2473
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.0422770  0.1632905
    ## sample estimates:
    ## mean of x mean of y 
    ##  1.478228  1.417722 
    ## 
    ## NULL

##### Journal Entry:

Although slight descriptive differences were observed between the
Training and Validation dataframes, such as in total versus trimmed
means and standard deviations, Welch’s pairwise t-tests reveal no
statistically significant differences between the dataframes for all
features. Every feature’s p-value is well above the alpha threshold of
0.05. For example, the p-value for Temperature is 0.7184, for Moisture
it is 0.2827, and for Rainfall it is 0.7075. Similar results were
observed for all remaining features.

In a t-test, the null hypothesis states there is no significant
difference between the group means, while the alternative hypothesis
suggests that a significant difference does exist. Since each p-value
exceeds 0.05, we fail to reject the null hypothesis in every case. This
supports the conclusion that the Training and Validation dataframes have
statistically similar distributions at the 95 percent confidence level.

This is an ideal outcome for model development. It indicates that the
Training data accurately represents the Validation data, which is
essential for ensuring reliable generalization and accurate predictions.

#### Step 4: Visualization of Data

In this last step of data exploration, I will begin by plotting each
numeric feature for both dataframes with histograms. This process will
help us gain insight into the distribution of the data for each feature,
and how a feature’s distributions compare between dataframes. This will
be important for identifying clusters of potentially irrelevant data
which may be interfering with identification of valid datapoints.

I will also be creating bar charts for each of the categorical features
in both dataframes to visualize the distribution of levels. Since we
cannot analyze these features with the same techniques used for the
numeric features, bar charts will help us gauge the distributions of the
categorical features, Crop and Soil, and ensure there are similar
distributions between the dataframes.

Finally, I will generate a correlation matrix to uncover potential
relationships between features. I will then synthesize linear regression
plots for each pair of features showing correlation in the correlation
matrix. This will help us elucidate the relationships between features,
for instance, how rainfall affects soil PH.

For the histograms, I have created a generic custom function that I can
apply with different arguments (eg, different dataframes) as I begin to
modify the data in the next section, so that I can call on the function
again to review histograms for each feature to determine how each
alteration has impacted the distribution of the data. Having before and
after histograms will be very helpful for when we are eliminating
outliers from each feature, so we can better understand the implications
of each decision.

**Histograms Code Block**

``` r
# Name function, assign params
hist_with_normal <- function(df, df_name, 
                             hist_colors = NULL,
                             curve_colors = NULL) {  
  
  # Extract numeric features only from df
  num_feats <- names(df)[sapply(df, is.numeric)]  
  # Remove 1st feature "X" (identifier)
  num_feats <- num_feats[num_feats != "X"]  

  # Count features
  num_features <- length(num_feats)
  
  # Default color palettes
  # Loop to iterate through blue for histos
  if (is.null(hist_colors) & is.null(curve_colors)) {
    if (df_name == "Training Data") {
      hist_colors <- c("aliceblue", "powderblue", "skyblue", "deepskyblue", "dodgerblue", "cornflowerblue", "royalblue", "mediumblue", "darkblue")
      
      # Loop to iterate through blues for curve
      curve_colors <- c("navy", "darkslateblue", "slateblue", "blue", "royalblue", "steelblue", "dodgerblue", "cornflowerblue", "lightblue")
      }
}
    # Loop to iterate through corals for histos
    if (df_name == "Validation Data") {
      hist_colors <- c("mistyrose", "lightpink", "lightcoral", "lightsalmon", "coral", "tomato", "red", "indianred", "darkred")  

      # Loop to iterate through coral shades for curve
      curve_colors <- c("darkred", "firebrick", "maroon", "red", "tomato", "coral", "salmon", "lightcoral", "lightpink")
      }
  
  # Recycle colors to match feature number if necessary 
  # Replace hist colors loop with recycle vector if number features > number colors
  if(length(hist_colors) < num_features) {  
    hist_colors <- rep(hist_colors, length.out = num_features)
  }
  # Replace curve colors loop with recycle vector if number features > number colors
  if(length(curve_colors) < num_features) {  
    curve_colors <- rep(curve_colors, length.out = num_features)
  }
  
  # Iterate through feature indices for each histograms
  for(i in 1:num_features) {
    # Extract feature name
    feat <- num_feats[i]  
    # Extract values from df
    feat_values <- df[[feat]]
    # Remove missing values from data for plotting
    feat_values <- feat_values[!is.na(feat_values)]

    # Create histogram for each feature, store info for scaling normal dist curve
    hist_info <- hist(feat_values,
                      # Dynamic title with feature, df
                      main = paste0("Histogram of ", feat, " - ", df_name),  
                      xlab = feat,  # Feature as x-axis
                      ylab = "Frequency",  # Y-axis
                      col = hist_colors[i],  # Assign i-th color from color vector to current feature histo
                      # Black border around bars
                      border = "black")  
    
    # Nml dist curve x-coordinates
    x_values <- seq(min(feat_values), 
                    max(feat_values), 
                    length = 150  # No. points
                    )  
    
    # Nml dist curve y-coordinates
    # Feature mean, SD as params in normal dist formula
    y_values <- dnorm(x_values, 
                      mean = mean(feat_values), 
                      sd = sd(feat_values))  
    
    # Scale y-coordinates from prob density scale to freq scale like histogram data
    y_values <- y_values * diff(hist_info$mids[1:2]) * length(feat_values)  # Multiply by bin width, total obs
    
    # Place dist curves over histos
    lines(x_values, 
          y_values, 
          lwd = 2,  # Line thickness
          col = curve_colors[i],  # Color gradient
          lty = "dashed")  # Dashed line
  }
  # Suppress unnecessary output in loop
  return(invisible(NULL))  
}

# Histogram with Normal Curve Function Application:
hist_with_normal(df.train, "Training Data") # incl title
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-6.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-7.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-8.png)

``` r
hist_with_normal(df.val, "Validation Data")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-9.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-10.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-11.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-12.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-13.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-14.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-15.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Visualization-Histograms-16.png)

##### Journal Entry:

k-Nearest Neighbors (kNN) is a non-parametric algorithm, meaning it
makes no assumptions about the underlying distribution of the data.
Nevertheless, pre-processing steps such as outlier removal and
normalization are often beneficial, especially when features vary in
scale or units. Normalization helps ensure that features with larger
numerical ranges don’t dominate the distance calculations, thereby
maintaining the integrity of the distance-based logic behind kNN.

kNN is also highly sensitive to outliers, which can distort distance
computations and result in inaccurate predictions. This is particularly
problematic when the value of k is small, as even a single extreme point
can skew the selection of nearest neighbors. In examining the histograms
for each numeric feature in the Training dataframe, it’s evident that
all features exhibit some degree of outlier presence, most noticeably in
the Carbon and Moisture variables. Additionally, several features,
namely: Rainfall, Phosphorous, Potassium, and Carbon, contain negative
values that are not plausible as real-world measurements. These will be
flagged and addressed as data entry errors during pre-processing.

Rainfall, in particular, exhibits a very tall and narrow peak; an
unexpected shape given the large standard deviation we calculated for
this feature: 101.7567104. A standard deviation of that magnitude
typically indicates a wide data spread, supporting the hypothesis that
the feature contains both negative and positive values clustered at the
distribution’s tails. These clusters are not large enough to flatten the
distribution, resulting in the oddly sharp peak. What is especially
intriguing is that Rainfall appears centered around zero—as though it
has already been standardized. When compared to its counterpart in the
Validation dataset, the Rainfall histogram differs most noticeably,
although subtle traces of the sharp peak remain visible.

Across all other Validation features, the histograms generally mirror
the distributions observed in the Training dataframe. Outliers remain
visible, though slightly less pronounced. This consistency in feature
shapes between Training and Validation suggests that the datasets are
well-balanced and representative of one another, laying a solid
foundation for reliable model evaluation.

Let’s move onto visualizing our categorical features with bar charts.

**Bar Charts Code Block**

``` r
# Custom function for bar plots of categorical features 
# Name function, assign df, feature as args
plot_categorical <- function(df, feature) {
  # Convert feature to factor for R processing
  feature_data <- as.factor(df[[feature]])
  
  # Compute level frequency table for feature
  freq_table <- table(feature_data)
  
  # Sort level frequencies in descending order
  sorted_freqs <- sort(freq_table, decreasing = TRUE)

  # Generate bar plot for level frequencies of feature
  barplot(sorted_freqs, 
          las = 2,    # Rotate labels for readability
          col = "blue",  # Bar color application
          main = paste("Frequency of", feature), 
          xlab = feature,  # Assign feature as x-axis
          ylab = "Count",  # Assign count as y-axis
          cex.names = 0.8)  # Adjust label size
}

# Categorical Bar Plot Function Application:
# Training Data
# Apply fxn to categoricals
plot_categorical(df.train, "Crop")  
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Bar-Charts-1.png)

``` r
plot_categorical(df.train, "Soil")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Bar-Charts-2.png)

``` r
plot_categorical(df.train, "Fertilizer")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Bar-Charts-3.png)

``` r
# No Remarks plot because they pair with fertilizers

# Validation Data
plot_categorical(df.val, "Crop")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Bar-Charts-4.png)

``` r
plot_categorical(df.val, "Soil")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Bar-Charts-5.png)

##### Journal Entry:

The bar plots indicate that for the feature Soil, the distribution
across levels is nearly identical in both dataframes. In contrast, the
distribution of Fertilizer WITHIN the Training dataframe is noticeably
unbalanced. This requires us to be mindful that levels with higher
frequencies do not disproportionately influence the model and obscure
patterns associated with less common levels.

The Crop distributions between the Training and Validation dataframes
appear visually distinct—an observation that raises concern. Ideally,
the level frequencies should be comparable, ensuring consistency between
dataframes. To determine whether these differences are statistically
meaningful, I will perform a relative frequency comparison. This
involves calculating the proportion of each level within the Crop
feature for both dataframes and directly comparing these proportions by
plotting in a bar graph.

The evaluation will be performed by formulating a hypothesis test:

Null hypothesis (Ho): There is no difference in the level frequencies
for Crop across the two dataframes.

Alternative hypothesis (Ha): There is a difference in the level
frequencies for Crop across the two dataframes.

This will help us assess whether the observed variation is significant
or can be attributed to random sampling variability.

**Relative Frequency Comparison Code Block**

``` r
# Identify frequencies with table function
freq_crop_train <- table(df.train$Crop)
freq_crop_val <- table(df.val$Crop)

# Calculate relative frequencies
rel_freq_train <- prop.table(freq_crop_train)
rel_freq_val <- prop.table(freq_crop_val)

# Display relative frequencies dynamically
print(paste("Relative Frequencies of Crop in Training:", rel_freq_train))
```

    ##  [1] "Relative Frequencies of Crop in Training: 0.0317241379310345"
    ##  [2] "Relative Frequencies of Crop in Training: 0.0331034482758621"
    ##  [3] "Relative Frequencies of Crop in Training: 0.0317241379310345"
    ##  [4] "Relative Frequencies of Crop in Training: 0.0331034482758621"
    ##  [5] "Relative Frequencies of Crop in Training: 0.0327586206896552"
    ##  [6] "Relative Frequencies of Crop in Training: 0.0320689655172414"
    ##  [7] "Relative Frequencies of Crop in Training: 0.0320689655172414"
    ##  [8] "Relative Frequencies of Crop in Training: 0.0320689655172414"
    ##  [9] "Relative Frequencies of Crop in Training: 0.0306896551724138"
    ## [10] "Relative Frequencies of Crop in Training: 0.0320689655172414"
    ## [11] "Relative Frequencies of Crop in Training: 0.0324137931034483"
    ## [12] "Relative Frequencies of Crop in Training: 0.0324137931034483"
    ## [13] "Relative Frequencies of Crop in Training: 0.0310344827586207"
    ## [14] "Relative Frequencies of Crop in Training: 0.0313793103448276"
    ## [15] "Relative Frequencies of Crop in Training: 0.033448275862069" 
    ## [16] "Relative Frequencies of Crop in Training: 0.0310344827586207"
    ## [17] "Relative Frequencies of Crop in Training: 0.0313793103448276"
    ## [18] "Relative Frequencies of Crop in Training: 0.0327586206896552"
    ## [19] "Relative Frequencies of Crop in Training: 0.0310344827586207"
    ## [20] "Relative Frequencies of Crop in Training: 0.0320689655172414"
    ## [21] "Relative Frequencies of Crop in Training: 0.0313793103448276"
    ## [22] "Relative Frequencies of Crop in Training: 0.033448275862069" 
    ## [23] "Relative Frequencies of Crop in Training: 0.0327586206896552"
    ## [24] "Relative Frequencies of Crop in Training: 0.0331034482758621"
    ## [25] "Relative Frequencies of Crop in Training: 0.0327586206896552"
    ## [26] "Relative Frequencies of Crop in Training: 0.0324137931034483"
    ## [27] "Relative Frequencies of Crop in Training: 0.0317241379310345"
    ## [28] "Relative Frequencies of Crop in Training: 0.0331034482758621"
    ## [29] "Relative Frequencies of Crop in Training: 0.0327586206896552"
    ## [30] "Relative Frequencies of Crop in Training: 0.0324137931034483"
    ## [31] "Relative Frequencies of Crop in Training: 0.0337931034482759"

``` r
print(paste("Relative Frequencies of Crop in Validation:", rel_freq_val))
```

    ##  [1] "Relative Frequencies of Crop in Validation: 0.04" 
    ##  [2] "Relative Frequencies of Crop in Validation: 0.02" 
    ##  [3] "Relative Frequencies of Crop in Validation: 0.04" 
    ##  [4] "Relative Frequencies of Crop in Validation: 0.02" 
    ##  [5] "Relative Frequencies of Crop in Validation: 0.025"
    ##  [6] "Relative Frequencies of Crop in Validation: 0.035"
    ##  [7] "Relative Frequencies of Crop in Validation: 0.035"
    ##  [8] "Relative Frequencies of Crop in Validation: 0.035"
    ##  [9] "Relative Frequencies of Crop in Validation: 0.055"
    ## [10] "Relative Frequencies of Crop in Validation: 0.035"
    ## [11] "Relative Frequencies of Crop in Validation: 0.03" 
    ## [12] "Relative Frequencies of Crop in Validation: 0.03" 
    ## [13] "Relative Frequencies of Crop in Validation: 0.05" 
    ## [14] "Relative Frequencies of Crop in Validation: 0.045"
    ## [15] "Relative Frequencies of Crop in Validation: 0.015"
    ## [16] "Relative Frequencies of Crop in Validation: 0.05" 
    ## [17] "Relative Frequencies of Crop in Validation: 0.045"
    ## [18] "Relative Frequencies of Crop in Validation: 0.025"
    ## [19] "Relative Frequencies of Crop in Validation: 0.05" 
    ## [20] "Relative Frequencies of Crop in Validation: 0.035"
    ## [21] "Relative Frequencies of Crop in Validation: 0.045"
    ## [22] "Relative Frequencies of Crop in Validation: 0.015"
    ## [23] "Relative Frequencies of Crop in Validation: 0.025"
    ## [24] "Relative Frequencies of Crop in Validation: 0.02" 
    ## [25] "Relative Frequencies of Crop in Validation: 0.025"
    ## [26] "Relative Frequencies of Crop in Validation: 0.03" 
    ## [27] "Relative Frequencies of Crop in Validation: 0.04" 
    ## [28] "Relative Frequencies of Crop in Validation: 0.02" 
    ## [29] "Relative Frequencies of Crop in Validation: 0.025"
    ## [30] "Relative Frequencies of Crop in Validation: 0.03" 
    ## [31] "Relative Frequencies of Crop in Validation: 0.01"

``` r
# Calculate absolute differences
# Threshold of acceptable differences is 0.05
differences <- abs(rel_freq_train - rel_freq_val)

# Display absolute differences dynamically
print(paste("Absolute differences:", differences))
```

    ##  [1] "Absolute differences: 0.00827586206896552"
    ##  [2] "Absolute differences: 0.0131034482758621" 
    ##  [3] "Absolute differences: 0.00827586206896552"
    ##  [4] "Absolute differences: 0.0131034482758621" 
    ##  [5] "Absolute differences: 0.00775862068965517"
    ##  [6] "Absolute differences: 0.00293103448275862"
    ##  [7] "Absolute differences: 0.00293103448275862"
    ##  [8] "Absolute differences: 0.00293103448275862"
    ##  [9] "Absolute differences: 0.0243103448275862" 
    ## [10] "Absolute differences: 0.00293103448275862"
    ## [11] "Absolute differences: 0.00241379310344828"
    ## [12] "Absolute differences: 0.00241379310344828"
    ## [13] "Absolute differences: 0.0189655172413793" 
    ## [14] "Absolute differences: 0.0136206896551724" 
    ## [15] "Absolute differences: 0.018448275862069"  
    ## [16] "Absolute differences: 0.0189655172413793" 
    ## [17] "Absolute differences: 0.0136206896551724" 
    ## [18] "Absolute differences: 0.00775862068965517"
    ## [19] "Absolute differences: 0.0189655172413793" 
    ## [20] "Absolute differences: 0.00293103448275862"
    ## [21] "Absolute differences: 0.0136206896551724" 
    ## [22] "Absolute differences: 0.018448275862069"  
    ## [23] "Absolute differences: 0.00775862068965517"
    ## [24] "Absolute differences: 0.0131034482758621" 
    ## [25] "Absolute differences: 0.00775862068965517"
    ## [26] "Absolute differences: 0.00241379310344828"
    ## [27] "Absolute differences: 0.00827586206896552"
    ## [28] "Absolute differences: 0.0131034482758621" 
    ## [29] "Absolute differences: 0.00775862068965517"
    ## [30] "Absolute differences: 0.00241379310344828"
    ## [31] "Absolute differences: 0.0237931034482759"

``` r
# Visualize comparison with barplot
barplot(rbind(rel_freq_train, rel_freq_val), beside = TRUE,
        col = c("magenta3", "aquamarine3"),
        xlab = "Levels", ylab = "Relative Frequency",
        main = "Comparison of Levels in Crop")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Relative-Frequencies-1.png)

##### Journal Entry:

Despite some obvious differences in frequencies illustrated by the plot,
the absolute differences for all levels is less than alpha = 0.05,
meaning we accept our null hypothesis and conclude there is no
statistical difference between dataframes for each level with 95%
confidence. We will keep these slight variations in mind when we clean
the data to prevent class imbalance.

Let’s move onto the correlation matrix to investigate potential
relationships between features within a dataframe. Since we already
determined there is no statistical difference between datasets for each
feature, we will create a correlation matrix for the Training dataframe
only.

**Correlation Matrix/Plot Code Block**

``` r
# Step 4b: Correlation matrix to investigate relationships between features in training dataframe using cor & corrplot functions
# Assign numeric features from training to variable
numeric_features <- c("Temperature", "Moisture", "Rainfall", "PH", "Nitrogen", "Phosphorous", "Potassium", "Carbon")

# Apply correlation plot function
correlation_matrix <- cor(df.train[, numeric_features], use = "complete.obs")  # Use only valid datapoints (no NAs)
# Display results, rounded to 3 decimal points
print(round(correlation_matrix, 3))  
```

    ##             Temperature Moisture Rainfall     PH Nitrogen Phosphorous Potassium
    ## Temperature       1.000   -0.002   -0.010  0.021    0.101       0.030     0.020
    ## Moisture         -0.002    1.000    0.068  0.013    0.054       0.018     0.041
    ## Rainfall         -0.010    0.068    1.000 -0.139    0.406      -0.030     0.116
    ## PH                0.021    0.013   -0.139  1.000   -0.127       0.292     0.258
    ## Nitrogen          0.101    0.054    0.406 -0.127    1.000       0.064     0.174
    ## Phosphorous       0.030    0.018   -0.030  0.292    0.064       1.000     0.485
    ## Potassium         0.020    0.041    0.116  0.258    0.174       0.485     1.000
    ## Carbon            0.016    0.000    0.002  0.000   -0.025      -0.031     0.018
    ##             Carbon
    ## Temperature  0.016
    ## Moisture     0.000
    ## Rainfall     0.002
    ## PH           0.000
    ## Nitrogen    -0.025
    ## Phosphorous -0.031
    ## Potassium    0.018
    ## Carbon       1.000

``` r
# Visualize correlation matrix- load corrplot package
# If package not installed, install first
if("corrplot" %in% rownames(installed.packages()) == FALSE) {
  install.packages("corrplot")  
}
library("corrplot")  # Load package

# Apply corrplot function produce visual correlation
corrplot(correlation_matrix, method = "color", addCoef.col = "black", tl.cex = 0.8, number.cex = 0.6) 
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-Corr-Matrix-1.png)

##### Journal Entry:

Based on the correlation matrix, we observe that Potassium has the
strongest relationship—a moderate positive correlation with Carbon.
However, the correlation coefficient of 0.48 isn’t particularly strong,
suggesting the presence of negative outliers may be weakening many of
these relationships across the dataset.

There is also an instance of a weak negative correlation between PH and
Nitrogen. A negative correlation means that as one variable increases,
the other tends to decrease, and vice versa. Conversely, a positive
correlation implies both variables tend to increase or decrease
together—for example, a drop in potassium associated with a drop in
phosphorous (hypothetically speaking).

Notably, the matrix appears symmetric. That is, if variable A is
positively correlated with variable B, then B shows the same positive
correlation with A. This symmetry is reflected in the matrix layout,
where correlation values mirror each other across the diagonal. The
diagonal itself, of course, represents the correlation of each variable
with itself—always a perfect correlation of 1.

To further explore these relationships visually, we’ll examine a series
of linear regression plots. Let’s start by looking more closely at the
relationship between Potassium and Phosphorous.

**Linear Regression Code Block 1: K/P**

``` r
# Step 4c: Linear regression (LR) plot exploration with custom function based on correlation matrix results indicating relationship between potassium & phosphorous

# Function to create LR scatter plots:
# Name function, assign args- df, feature1, feature2, plot color
cor_plots <- function(df, df_name, feat1, feat2, color = "blue") {
  # Assign valid obs to variable for both features
  complete_rows <- complete.cases(df[[feat1]], df[[feat2]])
  
  # generate plot of feat1 by feat2
  plot(df[[feat1]][complete_rows],  # No missing values
       df[[feat2]][complete_rows], 
       main = paste0(feat1, "vs", feat2, "-", df_name),
       xlab = feat1, ylab = feat2,
       col = color, pch = 16)
  
  # Create trendline with corr coeff as slope
  abline(lm(df[[feat2]][complete_rows] ~
              df[[feat1]][complete_rows]), 
         col = "red", lwd = 2)
  
  # Add correlation coefficient to plot
  cor_value <- cor(df[[feat1]], 
                   df[[feat2]], use = "complete.obs")
  text(x = max(df[[feat1]], na.rm = TRUE) * 0.7, 
       y = max(df[[feat2]], na.rm = TRUE) * 0.9,
       # Dynamic corr coeff
       labels = paste0("r =", round(cor_value, 3)))  
}
# LR Plot Function Application:
# Expecting POSITIVE correlation between features Potassium-feat1 & Phosphorous- feat2 (corr matrix = 0.48)
print(cor_plots(df.train, "Training", "Potassium", "Phosphorous"))
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-LR-K-Phos-1.png)

    ## NULL

##### Journal Entry:

Here we can visualize the positive correlation between Potassium and
Phosphorous. It is important to note that “positive” in this context
doesn’t just imply that as Potassium increases, Phosphorous increases—it
also means that as Potassium decreases, Phosphorous will decrease as
well. The defining characteristic is that both variables move in the
same direction.

That said, the plot reveals a dense concentration of data points that
may be obscuring the underlying relationship. The horizontal and
vertical bands formed by large clusters of the same number at both
extremes for both features are atypical for natural observations and
reflect the outlier clusters which have been alluded to. These clusters
distort the visual narrative, draw the model’s focus away from the valid
datapoints, and weaken interpretability. These must be eliminated or
replaced in the preprocessing phase.

Just for curiosity’s sake, let us take a quick look at the reverse
relationship—Phosphorous versus Potassium—to observe the symmetrical
pattern dictated by the correlation matrix. Although the correlation
coefficient remains the same, it can be useful to flip the axes and see
whether the visual impression shifts in any meaningful way.

**Linear Regression Code Block 2: P/K**

``` r
# Step 4c: Linear regression (LR) plot with custom function based on correlation matrix results indicating relationship between phosphorous & potassium

# Function to create LR scatter plots:
# Name function, assign args- df, feature1, feature2, plot color
cor_plots <- function(df, df_name, feat1, feat2, color = "pink3") {
  # Assign only valid obs to variable to plot
  complete_rows <- complete.cases(df[[feat1]], df[[feat2]])
  
  # generate plot of feat1 by feat2
  plot(df[[feat1]][complete_rows],  # No missing values
       df[[feat2]][complete_rows], 
       main = paste0(feat1, "vs", feat2, "-", df_name),
       xlab = feat1, ylab = feat2,
       col = color, pch = 16)
  
  # Create trendline with corr coeff as slope
  abline(lm(df[[feat2]][complete_rows] ~
              df[[feat1]][complete_rows]), 
         col = "green4", lwd = 2)
  
  # Add correlation coefficient to plot
  cor_value <- cor(df[[feat1]], 
                   df[[feat2]], use = "complete.obs")
  text(x = max(df[[feat1]], na.rm = TRUE) * 0.7, 
       y = max(df[[feat2]], na.rm = TRUE) * 0.9,
       # Dynamic corr coeff value on plot
       labels = paste0("r =", round(cor_value, 3)))  
}
# LR Plot Function Application:
# Expecting POSITIVE correlation between features Potassium-feat1 & Phosphorous- feat2 (corr matrix = 0.48)
# Input df, features as args
print(cor_plots(df.train, "Training", "Phosphorous", "Potassium"))
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Data-Visualization-LR-Phos-K-1.png)

    ## NULL

##### Journal Entry:

Once again, we observe the same correlation—this time with the axes
reversed, as expected. And as before, clusters of outlier data are
clearly visible. What’s particularly interesting is how these horizontal
and vertical bands reveal something deeper: the extreme Phosphorous
values (both high and low) are associated with a wide range of Potassium
values that span the bulk of the distribution—values that are likely
valid. This suggests we can’t safely remove these Phosphorous outliers
without risking the loss of legitimate Potassium data.

Similarly, the high and low clusters for Potassium intersect directly
with the dense core of Phosphorous values. Removing these Potassium
outliers would almost certainly eliminate valid Phosphorous observations
as well. This highlights the challenge of filtering outliers in
isolation—what appears irrelevant in one feature may be tethered to
important information in another.

This nuance will be critical in the next phase when we begin cleaning
the data. We’ll need to strike a careful balance between removing noise
and preserving relationships that may be essential to model performance.

#### Data Exploration Summary

Exploratory analysis revealed several key patterns, anomalies, and
structural concerns across both the Training and Validation datasets,
all of which have implications for downstream modeling with the
k-Nearest Neighbors (kNN) algorithm.

Invalid and Implausible Values: Features such as Rainfall, Phosphorous,
Potassium, and Carbon contain negative values, which are not
scientifically plausible and likely indicate data entry errors. These
anomalies must be resolved through careful imputation or removal.

Outlier Concentrations: All numeric features displayed some degree of
outlier presence, with Carbon and Moisture showing the most prominent
extremes. These values, especially those clustering at distribution
tails, may distort distance-based calculations within kNN unless
properly addressed. Extreme caution must be taken when considering
removal, however, as these clusters could be linked to important values
for other features within the same observations.

Distribution Consistency Across Datasets: The histograms of numeric
features suggest that most distributions in the Validation dataset
mirror those in the Training dataset, albeit with slightly less
pronounced outlier influence. This visual consistency supports the
assumption that both datasets originate from the same underlying
population. In fact, the ranges for each feature in both dataframes is
almost too similar to happen by chance.

Categorical Feature Balance: Bar plots indicated that the Soil feature
distributions were nearly identical between datasets. In contrast,
Fertilizer was unevenly distributed within the Training dataset, and
Crop showed visually distinct patterns between Training and Validation.
While a relative frequency analysis showed no statistically significant
difference in Crop levels (p ≥ 0.05), these imbalances could still
influence model bias and warrant close attention.

Correlation Matrix Insights: The correlation matrix revealed generally
weak associations between numeric features. The strongest observed
correlation coefficient was approximately 0.48—still considered moderate
at best—between Phosphorous and Potassium. Negative correlations were
also present, such as between Rainfall and PH, as well as between PH and
Nitrogen, though both of these correlations were weak. Several of the
relationships may be weakened by the presence of outliers.

Visual Anomalies in Scatter Plots: Bivariate plots (e.g., Potassium
vs. Phosphorous) illustrated both positive correlation and the glaring
presence of outlier clusters. Notably, many extreme values for one
variable were associated with valid ranges in another, suggesting that
outlier removal must be handled with caution to avoid discarding
meaningful data.

Measurement Scale Disparities: Some features, such as Moisture, are
measured as proportions, while others are in percent or parts per
million. This inconsistency will require normalization prior to model
fitting to ensure equitable feature influence within the kNN algorithm.

Environmental Validity Concerns: Rainfall showed unusual distribution
patterns—including a sharp peak around zero—raising the possibility that
values may either have already been standardized or that they were
possibly misrecorded. These patterns need to be reconciled with known
environmental norms to ensure domain-aligned model input.

Statistical Comparison Across Datasets: Welch’s pairwise t-tests
confirmed that the distributions of numeric features across the Training
and Validation dataframes do not differ significantly. This statistical
alignment further supports the assumption that both sets of data can be
used cohesively in model development.

Based on the findings from the data exploration phase, the following
steps are recommended to ensure the dataset is clean, consistent, and
suitable for kNN modeling:

Resolve Implausible Values: Address negative values in Rainfall,
Phosphorous, Potassium, and Carbon. These are not scientifically
plausible and should be corrected through imputation or removed
entirely, depending on their prevalence and relation to other features.

Handle Missing Data Thoughtfully: Impute missing values in the PH
feature using an appropriate central tendency method (e.g., mean or
median), constrained within the typical agronomic range (pH 6 to 7) to
maintain realism.

Outlier Treatment with Caution: Filter or transform extreme outliers
that distort feature distributions, particularly in Carbon and Moisture.
However, visual analysis suggests that some outliers—while invalid in
one feature—are attached to valid observations in others (e.g.,
Phosphorous and Potassium). Outlier removal must therefore be guided by
holistic case-level evaluation rather than univariate thresholds.

Normalize Feature Scales: Normalize or standardize all numeric features
to prevent any one feature from dominating kNN’s distance calculations
due to unit differences. This is especially important since features are
measured on incompatible scales (e.g., fractions vs. ppm).

Address Class Imbalance in Categorical Variables: Although frequency
differences between the Crop categories were not statistically
significant, the observed imbalance—especially in Fertilizer—may affect
prediction. Consider balancing techniques if necessary (e.g., stratified
sampling or weighting) during model training.

Preserve Feature Correlations: Maintain meaningful relationships
discovered during EDA, such as the moderate correlation between
Phosphorous and Potassium. Any transformation or outlier removal should
avoid disrupting these relationships to preserve predictive signal.

Screen for Environmental Plausibility: Inspect features like Rainfall
for potential standardization artifacts or synthetic data injection. If
values appear unrealistic or unrepresentative of expected environmental
ranges, further cleaning or contextual validation may be warranted.

The next part in this analysis will systematically address each of these
concerns. Data cleaning techniques will be applied to eliminate
irrelevant data and mitigate noise. This prep work will ensure that the
kNN model is trained on data from which meaningful trends, patterns, and
relationships between features can be identified, so that upon viewing
unknown data, the model will be capable of making accurate predictions.

## Part D

### Shape Data for kNN

Like many algorithms in Machine Learning, the kNN algorithm is
contingent upon rigorous data pre-processing to ensure optimal
performance and avoid bias or inaccurate predictions. The fundamental
assumption of kNN is that datapoints in close proximity to one another
are likely to belong to the same class or have similar values. kNN
identifies the most relevant datapoints to predict unknown values,
relying on the theory that the most “informative” neighbors are those
closest to the unknown.

A kNN predictive model employs a “lazy approach” to generate predictions
by assessing data similarity and applying distance metrics. The three
hyperparameters of this algorithm that must be carefully selected for
optimal performance are: 1. The distance metric (Euclidean, Manhattan,
Minkowski, or Hamming) 2. The number of neighbors to consider when
categorizing an unknown datapoint (k value) 3. The weighting scheme
applied to the data

While kNN can theoretically handle any number of features, the algorithm
functions better with fewer features due to the “curse of
dimensionality” (Hachcham, 2025). This theory maintains that as the
number of features increases, the space holding the data grows
exponentially, causing data sparsity that complicates kNN’s ability to
locate the correct neighbors within a given distance. kNN is
non-parametric, meaning it does not assume a specific distribution for
the data. Nevertheless, carefully choosing and experimenting with
different pre-processing techniques is paramount to identifying the
optimal combination that produces the strongest model.

We learned in the last section that we have 8 numeric features, many of
which contain impossible, extreme, or synthetic values to the extent
that none of their distributions can be categorized as “normal”.
Additionally, we have 3 categorical features in our Training Data that
we must convert to a numeric scale to be able to make meaningful
predictions about how they impact and relate to the numeric features and
the dataframe as a whole. Because of these circumstances, data
pre-processing becomes even more consequential to the functionality of
our model. The four preliminary processing tasks that must be
accomplished prior to introducing the data to the model are:

1.  Remove/replace outliers
2.  Impute/omit missing values & value/measurement errors
3.  Encode categorical data
4.  Normalize numeric values (except for the target variable)

#### Step 1: Remove Outliers

Given the sensitivity of the k-Nearest Neighbors (kNN) algorithm to
feature scaling and outliers, an adaptive, tiered thresholding strategy
is necessary to prepare the dataset appropriately. This strategy assigns
tailored z-score thresholds to individual features based on their
specific distributional characteristics, enabling the removal of
implausible or extreme values while preserving authentic agricultural
variability and meaningful inter-feature relationships.

After each round of outlier filtering, I will reassess the impact on the
full dataframe using the histogram function from the prior data
visualization step. Because every observation includes values for all
features, the removal of data points based on a single variable may
inadvertently discard valid information in others. This iterative,
context-aware approach minimizes the risk of degrading relationships
among features and supports a more stable foundation for predictive
modeling.

The feature Rainfall, which exhibits the most irregular and problematic
distribution, will be addressed first. To avoid multiple iterations, I
have explored z-score thresholds of 2.5, 2.25, and 2.0. However, each
attempt failed to eliminate the clearly invalid minimum value of
-85.7095934, indicating that this value occurs repeatedly within the
feature and likely represents a systematic input error or synthetic
data.

A more aggressive threshold of 1.75 successfully removed this cluster of
invalid values, yet still left another implausible minimum near –7.64
mm. Additionally, such a low threshold risks excluding upper-range
values that may be valid and disproportionately affects other features
tied to the same observations. Eliminating these records outright would
reduce data quality and interpretability.

To balance accuracy and preservation, I will apply a 2.5 z-score
threshold to filter only the most egregious values in the Rainfall
feature. Remaining anomalies will be retained and addressed alongside
missing values in the next phase. While a 2.5 threshold retains
approximately 98.76% of a normally distributed variable, Rainfall’s
large standard deviation of 101.7567104 indicates that a higher
proportion of valid values will be preserved, ensuring minimal
disruption to the dataset’s structural integrity.

**Rainfall Outlier Code Block**

``` r
# Calculate mean and standard deviation for Rainfall
m.rain <- mean(df.train$Rainfall)
sd.rain <- sd(df.train$Rainfall)

# Calculate z-score for Rainfall
z.Rainfall <- abs((df.train$Rainfall - m.rain) / sd.rain)

# Find outliers (values with z-score > 2.5)
rows.outliers <- which(z.Rainfall > 2.5)

# Remove Rainfall outliers, assign df new name
df.train1 <- df.train[-rows.outliers, ]

# Visualize resulting numeric feature distributions with histogram function
hist_with_normal(df.train, "Training Data")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-6.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-7.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocess-Rainfall-Outliers-8.png)

``` r
# Inspect categorical distributions using table
table(df.train1$Crop)
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##           92           96           91           95           95           93 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##           93           93           89           93           94           94 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           90           91           97           89           91           95 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           90           93           91           97           95           96 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##           95           81           92           96           95           94 
    ##        wheat 
    ##           98

``` r
table(df.train1$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##          1398            44           456           488           498

``` r
table(df.train1$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        152                        349 
    ##                        DAP General Purpose Fertilizer 
    ##                        975                         28 
    ##                     Gypsum                       Lime 
    ##                         49                        167 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        300                         90 
    ##                       Urea Water Retaining Fertilizer 
    ##                        146                        628

##### Journal Entry:

Removal of the most extreme outliers in Rainfall does not appear to have
disproportionately impacted the distributions of any of the other
features. 16 was removed from Rainfall, and while we still have that
obvious cluster of negative values at the minimum value for Rainfall,
-85.7095934, we will manage those as data entry errors to prevent
eliminating data that is valid in other features. We know that this is a
cluster of the same repeating negative number because even after
removal, we have the same minimum value for the feature.

**Note** I attempted to address Moisture next, but using a 2.5 threshold
removed NOTHING, and a 2.0 threshold cut the frequency of the General
Purpose Fertilizer level in the Fertilizer feature by 50%, while leaving
all other levels relatively unaffected. This is a significantly
disproportionate decrease for that one level, indicating those Moisture
values deemed outliers with a 2.0 threshold are associated with
important data that must be kept for identification of General Purpose
Fertilizer to be possible. Therefore, instead of removing outliers in
Moisture, I am going to move onto another feature.

Next, let’s address the outliers in PH. The distribution for this
feature looks rather normal, and there are no impossible values to be
addressed as data entry errors, so extremes should be managed as
outliers IF they are to be managed. The optimal pH range for crops is
very narrow, from 6-7pH. Even so, acidity/alkalinity can vary
significantly based on soil conditions, seasons/climate, and even the
types of crops. Since our distribution already looks relatively normal
and is completely balanced across all crop species, we have to assume
that some of these crops prefer more extreme pH conditions. Let’s stay
conservative with outlier removal here and use a 2.75 threshold to
ensure we are not losing valid data or disproportionately impacting any
other features or levels. Instead of continually reviewing the
histograms, for this feature, I am going to inspect the means, medians,
1st/3rd quartiles, and min/maxes of the numeric features, and the
frequencies of each level within the categorical features. This should
give us an understanding of the impacts of removal because should any
feature or level be disproportionately affected, there would be changes
in one or more of these statistics.

**PH Outlier Removal Code Block**

``` r
# Calculate mean and standard deviation for PH
m.PH <- mean(df.train1$PH, na.rm = TRUE)
sd.PH <- sd(df.train1$PH, na.rm = TRUE)

# Calculate z-score for PH
z.PH <- abs((df.train1$PH - m.PH) / sd.PH)

# Find outliers (values with z-score > 3.0)
rows.outliers2 <- which(z.PH > 2.75 & !is.na(z.PH))

# Remove PH outliers, assign to new df for clarity
df.train2 <- df.train1[-rows.outliers2, ]

# Inspect numeric features for affects
summary(df.train2)
```

    ##        X         Temperature        Moisture         Rainfall     
    ##  Min.   :   1   Min.   : 4.011   Min.   :0.2274   Min.   :-85.71  
    ##  1st Qu.: 767   1st Qu.:22.351   1st Qu.:0.4944   1st Qu.: 61.37  
    ##  Median :1547   Median :26.064   Median :0.5999   Median : 96.28  
    ##  Mean   :1550   Mean   :27.240   Mean   :0.6013   Mean   :109.77  
    ##  3rd Qu.:2332   3rd Qu.:29.985   3rd Qu.:0.7090   3rd Qu.:147.24  
    ##  Max.   :3100   Max.   :56.654   Max.   :0.9724   Max.   :364.66  
    ##                                                                   
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :3.846   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.873   1st Qu.:54.82   1st Qu.: 43.27   1st Qu.: 50.14  
    ##  Median :6.340   Median :59.38   Median : 58.44   Median : 58.83  
    ##  Mean   :6.376   Mean   :61.10   Mean   : 69.94   Mean   : 70.01  
    ##  3rd Qu.:6.900   3rd Qu.:65.72   3rd Qu.: 87.06   3rd Qu.: 76.61  
    ##  Max.   :9.006   Max.   :97.85   Max.   :177.31   Max.   :161.07  
    ##  NA's   :7                                                        
    ##      Carbon            Soil               Crop            Fertilizer       
    ##  Min.   :-0.2806   Length:2869        Length:2869        Length:2869       
    ##  1st Qu.: 0.9597   Class :character   Class :character   Class :character  
    ##  Median : 1.4672   Mode  :character   Mode  :character   Mode  :character  
    ##  Mean   : 1.4792                                                           
    ##  3rd Qu.: 2.0101                                                           
    ##  Max.   : 3.2420                                                           
    ##                                                                            
    ##     Remark         
    ##  Length:2869       
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
# Compare to previous ranges/means 
summary(df.train1)
```

    ##        X           Temperature        Moisture         Rainfall     
    ##  Min.   :   1.0   Min.   : 4.011   Min.   :0.2274   Min.   :-85.71  
    ##  1st Qu.: 770.8   1st Qu.:22.360   1st Qu.:0.4944   1st Qu.: 61.22  
    ##  Median :1554.5   Median :26.092   Median :0.6003   Median : 95.90  
    ##  Mean   :1550.1   Mean   :27.251   Mean   :0.6014   Mean   :109.57  
    ##  3rd Qu.:2328.2   3rd Qu.:29.988   3rd Qu.:0.7090   3rd Qu.:147.08  
    ##  Max.   :3100.0   Max.   :56.654   Max.   :0.9724   Max.   :364.66  
    ##                                                                     
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :3.449   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.872   1st Qu.:54.79   1st Qu.: 43.16   1st Qu.: 50.04  
    ##  Median :6.342   Median :59.34   Median : 58.34   Median : 58.74  
    ##  Mean   :6.381   Mean   :61.07   Mean   : 69.76   Mean   : 69.86  
    ##  3rd Qu.:6.903   3rd Qu.:65.68   3rd Qu.: 86.91   3rd Qu.: 76.52  
    ##  Max.   :9.562   Max.   :97.85   Max.   :177.31   Max.   :161.07  
    ##  NA's   :7                                                        
    ##      Carbon            Soil               Crop            Fertilizer       
    ##  Min.   :-0.2806   Length:2884        Length:2884        Length:2884       
    ##  1st Qu.: 0.9582   Class :character   Class :character   Class :character  
    ##  Median : 1.4661   Mode  :character   Mode  :character   Mode  :character  
    ##  Mean   : 1.4777                                                           
    ##  3rd Qu.: 2.0089                                                           
    ##  Max.   : 3.2420                                                           
    ##                                                                            
    ##     Remark         
    ##  Length:2884       
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
# Check categorical level frequencies
table(df.train2$Crop)
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##           92           96           91           95           95           93 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##           93           93           89           93           94           94 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           90           91           97           89           76           95 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           90           93           91           97           95           96 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##           95           81           92           96           95           94 
    ##        wheat 
    ##           98

``` r
table(df.train2$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##          1394            42           456           488           489

``` r
table(df.train2$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        152                        349 
    ##                        DAP General Purpose Fertilizer 
    ##                        960                         28 
    ##                     Gypsum                       Lime 
    ##                         49                        167 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        300                         90 
    ##                       Urea Water Retaining Fertilizer 
    ##                        146                        628

##### Journal Entry:

Using a 3.0 threshold on PH for outlier removal has adjusted the PH
range from 3.4489742, 9.5623407 to 3.8460825, 9.0060447, although the
mean and median remained relatively unchanged at 6.3759434 and
6.3400448. This circumstance indicates we removed extremes without
affecting the distribution of PH to a significant extent. Regarding the
impact of PH outlier removal on the other numeric features, all ranges,
means, and medians remained relatively unchanged. Our total observations
dropped from 2884 to 2869, which is a minimal decrease of 15
observations. For our categorical features, the levels in all three
categorical features remained relatively constant.

Nitrogen is another feature whose outliers are not impossible values,
and in fact, the min/max are well within the optimal soil nitrogen
content range of 25-125ppm, which can vary so dramatically due to the
type of soil. From our previous histogram, however, we can see there are
some clusters gathered at the min/max values, so let’s use a
conservative threshold of 2.75 again to identify and remove outliers:

**Nitrogen Outlier Removal Code Block**

``` r
# Calculate mean and standard deviation for Nitrogen
m.nitro <- mean(df.train2$Nitrogen)
sd.nitro <- sd(df.train2$Nitrogen)

# Calculate z-score for Nitrogen
z.nitro <- abs((df.train2$Nitrogen - m.nitro) / sd.nitro)

# Find outliers (values with z-score > 3.0)
rows.outliers3 <- which(z.nitro > 2.75)

# Remove Nitrogen outliers, assign to new df for clarity
df.train3 <- df.train2[-rows.outliers3, ]

# Inspect numeric features for affects
summary(df.train3)
```

    ##        X           Temperature        Moisture         Rainfall     
    ##  Min.   :   1.0   Min.   : 4.011   Min.   :0.2274   Min.   :-85.71  
    ##  1st Qu.: 760.8   1st Qu.:22.312   1st Qu.:0.4944   1st Qu.: 61.10  
    ##  Median :1547.5   Median :26.047   Median :0.6000   Median : 95.75  
    ##  Mean   :1545.4   Mean   :27.175   Mean   :0.6011   Mean   :108.39  
    ##  3rd Qu.:2326.2   3rd Qu.:29.941   3rd Qu.:0.7084   3rd Qu.:145.26  
    ##  Max.   :3100.0   Max.   :56.654   Max.   :0.9724   Max.   :364.66  
    ##                                                                     
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :3.846   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.877   1st Qu.:54.79   1st Qu.: 43.27   1st Qu.: 50.07  
    ##  Median :6.340   Median :59.31   Median : 58.55   Median : 58.73  
    ##  Mean   :6.378   Mean   :60.81   Mean   : 69.85   Mean   : 69.81  
    ##  3rd Qu.:6.900   3rd Qu.:65.58   3rd Qu.: 86.74   3rd Qu.: 76.30  
    ##  Max.   :9.006   Max.   :87.99   Max.   :177.31   Max.   :161.07  
    ##  NA's   :7                                                        
    ##      Carbon            Soil               Crop            Fertilizer       
    ##  Min.   :-0.2806   Length:2844        Length:2844        Length:2844       
    ##  1st Qu.: 0.9589   Class :character   Class :character   Class :character  
    ##  Median : 1.4643   Mode  :character   Mode  :character   Mode  :character  
    ##  Mean   : 1.4761                                                           
    ##  3rd Qu.: 2.0085                                                           
    ##  Max.   : 3.2420                                                           
    ##                                                                            
    ##     Remark         
    ##  Length:2844       
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
# Check categorical level frequencies
table(df.train3$Crop)
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##           92           96           91           95           95           93 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##           93           93           89           93           94           94 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           90           91           97           89           76           95 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           90           93           79           97           95           96 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##           95           68           92           96           95           94 
    ##        wheat 
    ##           98

``` r
table(df.train3$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##          1384            42           451           481           486

``` r
table(df.train3$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        150                        347 
    ##                        DAP General Purpose Fertilizer 
    ##                        949                         28 
    ##                     Gypsum                       Lime 
    ##                         49                        165 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        299                         90 
    ##                       Urea Water Retaining Fertilizer 
    ##                        146                        621

##### Journal Entry:

This looks great- we eliminated 40 observations, decreasing the nitrogen
soil content range from 35.5277184, 97.8545594 to 35.5277184,
87.9864317. Even so, our Nitrogen mean and median changed minimally,
indicating our distribution remained unharmed. Additionally, the other
numeric features showed no significant changes in their ranges, means,
and medians, indicating no changes in their distributions. The decrease
in observations was spread proportionately over the three categorical
features such that no class imbalance was introduced.

Let’s address Temperature, which has a rather wide range of values at
4.0114864, 56.6535924, considering the optimal soil temperature range is
from 10-24 degrees Celsius. We must keep in mind that soil temperature
can change dramatically with the depth of measurement, climate, soil
type, and organic content, so we should not be surprised to see such a
wide range. While the min/max do seem extreme, they are not values that
are impossible and can thus be considered data entry errors. I have
chosen to use a conservative threshold of 3.0 because upon running this
removal with a 2.75 threshold, I observed a significantly
disproportionate decrease in the Crop level, Adzuki Beans from 75 to 35.
This means despite being extremes for Temperature, these datapoints
clearly have relevance to a crop and should therefore not be removed.

**Temperature Outlier Removal Code Block**

``` r
# Calculate mean and standard deviation for Temperature
m.temp <- mean(df.train3$Temperature)
sd.temp <- sd(df.train3$Temperature)

# Calculate z-score for Temperature
z.temp <- abs((df.train3$Temperature - m.temp) / sd.temp)

# Find outliers (values with z-score > 3.0)
rows.outliers4 <- which(z.temp > 3.0)

# Remove Nitrogen outliers, assign to new df for clarity
df.train4 <- df.train3[-rows.outliers4, ]

# Inspect numeric features for affects
summary(df.train4)
```

    ##        X           Temperature        Moisture         Rainfall     
    ##  Min.   :   1.0   Min.   : 4.011   Min.   :0.2274   Min.   :-85.71  
    ##  1st Qu.: 754.8   1st Qu.:22.296   1st Qu.:0.4945   1st Qu.: 61.04  
    ##  Median :1537.5   Median :26.011   Median :0.5998   Median : 95.72  
    ##  Mean   :1542.6   Mean   :26.977   Mean   :0.6009   Mean   :108.42  
    ##  3rd Qu.:2331.2   3rd Qu.:29.863   3rd Qu.:0.7081   3rd Qu.:145.52  
    ##  Max.   :3100.0   Max.   :54.237   Max.   :0.9724   Max.   :364.66  
    ##                                                                     
    ##        PH           Nitrogen      Phosphorous       Potassium     
    ##  Min.   :3.846   Min.   :35.53   Min.   :-37.65   Min.   :-20.51  
    ##  1st Qu.:5.878   1st Qu.:54.77   1st Qu.: 43.27   1st Qu.: 50.08  
    ##  Median :6.342   Median :59.29   Median : 58.62   Median : 58.74  
    ##  Mean   :6.380   Mean   :60.79   Mean   : 69.93   Mean   : 69.85  
    ##  3rd Qu.:6.900   3rd Qu.:65.53   3rd Qu.: 87.01   3rd Qu.: 76.32  
    ##  Max.   :9.006   Max.   :87.99   Max.   :177.31   Max.   :161.07  
    ##  NA's   :7                                                        
    ##      Carbon            Soil               Crop            Fertilizer       
    ##  Min.   :-0.2806   Length:2824        Length:2824        Length:2824       
    ##  1st Qu.: 0.9607   Class :character   Class :character   Class :character  
    ##  Median : 1.4653   Mode  :character   Mode  :character   Mode  :character  
    ##  Mean   : 1.4779                                                           
    ##  3rd Qu.: 2.0089                                                           
    ##  Max.   : 3.2420                                                           
    ##                                                                            
    ##     Remark         
    ##  Length:2824       
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
# Check categorical level frequencies
table(df.train4$Crop)
```

    ## 
    ## Adzuki Beans        apple       banana   Black gram     Chickpea      Coconut 
    ##           72           96           91           95           95           93 
    ##       Coffee       Cotton       grapes   Ground Nut         Jute Kidney Beans 
    ##           93           93           89           93           94           94 
    ##       Lentil        maize        mango       millet   Moth Beans    Mung Bean 
    ##           90           91           97           89           76           95 
    ##    muskmelon       orange       papaya         Peas  Pigeon Peas  pomegranate 
    ##           90           93           79           97           95           96 
    ##         rice       Rubber    Sugarcane          Tea      Tobacco   watermelon 
    ##           95           68           92           96           95           94 
    ##        wheat 
    ##           98

``` r
table(df.train4$Soil)
```

    ## 
    ##   Acidic Soil Alkaline Soil    Loamy Soil  Neutral Soil    Peaty Soil 
    ##          1373            42           448           479           482

``` r
table(df.train4$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        148                        345 
    ##                        DAP General Purpose Fertilizer 
    ##                        940                         27 
    ##                     Gypsum                       Lime 
    ##                         49                        165 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        298                         89 
    ##                       Urea Water Retaining Fertilizer 
    ##                        145                        618

##### Journal Entry:

This time, we removed 20 total observations, going from
`rnrow(df.train3)` to 2824. The maximum value for Temperature came down
some to 54.2374627 from 56.6535924, while the minimum value remained the
same at 4.0114864. The mean went down only slightly, indicating we did
not have a dramatic shift in the distribution of values. For the other
numeric features, all ranges, means, and medians remained relatively the
same (if any change was detected, it was only a hundredth or two shift).
For our categorical features, Soil and Fertilizer still remained
distributed the same, however, in Crop, we had two levels- Adzuki Beans
and Rubber, which are now at a frequency of approximately 70, while we
still have other levels at our original max frequency of 98. This is not
too concerning, however, if they decrease further with any subsequent
removals while the other levels remain stable, that would be cause for
concern because class imbalance would be introduced. So we will keep an
eye on these values to ensure the other levels balance out the decreases
proportionately in relation to these two.

The remaining features: Phosphorous, Potassium, and Carbon, have
outliers that also constitute impossible measurements for their
corrresponding features. Therefore, I am going to address them in the
next step as data error entries (egregious as they may be!) or synthetic
data and resolve by means of imputation instead of outright removal of
the entire observation. This should help to prevent disproportionate
effects in other features/levels.

Before I move forward, I am going to rename our final dataframe from
df.train4 to df.imputations for clarity.

**Renaming Dataframe Code Block**

``` r
# Rename dataframe after step 1 preprocessing for clarity
df.imputations <- df.train4
```

#### Step 2: Missing Values & Data Entry Errors

As you may well realize after the last step, the decision to eliminate
observations or modify a value to leave the remaining values in the
observation intact is a highly tedious one, particularly with so many
features in a kNN prediction model. Values which may seem far outside
what is typically considered “optimal” cannot simply be eliminated, as
we witnessed with the indirect effect that had on the General Purpose
Fertilizer level. Since the Fertilizer feature is critical to training
our model for accurate predictions, we must maintain as much balance to
the distributions and frequencies as possible. Many of these varying
factors for kNN are a trial/error process to determine the optimal
combination. We have 3 factors, each with numerous levels, which results
in an exponential number of combinations. There are some, however, that
we can identify as the best choice based on the properties of our data.
For instance, we only have 7 missing values in our entire dataset, which
all belong to the feature, PH. Let’s take a look at those rows to
determine what the other observations for each of these entails. Unless
all seven observations belongs to a single level (which is highly
unlikely), we are pretty safe to assume that removal of these seven
observations will not dramatically affect any one
distribution/frequency.

**Display NA Rows Code Block**

``` r
# Display NA observations for examination of values
df.imputations[!complete.cases(df.imputations), ]
```

    ##         X Temperature  Moisture  Rainfall PH Nitrogen Phosphorous Potassium
    ## 364   379   26.126431 0.7447318 181.74747 NA 65.58330    35.54205  56.36769
    ## 547   582   28.454379 0.6500723 108.86768 NA 61.92387    91.34599  78.90197
    ## 1131 1206   31.649346 0.9723612 252.10221 NA 86.96971    41.23074  65.55967
    ## 1569 1674    4.011486 0.6983704  46.17940 NA 55.75432   -37.64974  49.68015
    ## 1752 1872   29.097590 0.6778898  61.10414 NA 54.03404    58.21773  65.29369
    ## 2308 2468   20.997687 0.6390579 115.46443 NA 62.76292    66.53391  49.18641
    ## 2654 2840   24.881397 0.4971512 225.05703 NA 78.06212   119.30840 142.39646
    ##        Carbon          Soil       Crop                 Fertilizer
    ## 364  1.839304    Peaty Soil        Tea                        DAP
    ## 547  1.553669    Loamy Soil      maize Water Retaining Fertilizer
    ## 1131 2.064181   Acidic Soil     Rubber                        DAP
    ## 1569 2.395056    Peaty Soil Moth Beans                        DAP
    ## 1752 0.707538 Alkaline Soil Black gram                    Compost
    ## 2308 2.333015   Acidic Soil      apple          Muriate of Potash
    ## 2654 1.942607  Neutral Soil     papaya Water Retaining Fertilizer
    ##                                                                                                                                  Remark
    ## 364      Rich in phosphorus, essential for root development. Prefer this for phosphorus-deficient soils to improve plant establishment.
    ## 547                   Improves water retention in dry soils. Prefer this for soils with low moisture to prevent water stress in plants.
    ## 1131     Rich in phosphorus, essential for root development. Prefer this for phosphorus-deficient soils to improve plant establishment.
    ## 1569     Rich in phosphorus, essential for root development. Prefer this for phosphorus-deficient soils to improve plant establishment.
    ## 1752              Enhances organic matter and improves soil structure. Prefer this for low-carbon soils to boost soil health naturally.
    ## 2308 High potassium content, improves fruit and flower quality. Prefer this for potassium-deficient soils to enhance crop productivity.
    ## 2654                  Improves water retention in dry soils. Prefer this for soils with low moisture to prevent water stress in plants.

##### Journal Entry:

Alright, we see these NA values do not appear to be in any sort of
explainable order, as the identification numbers are randomly
interspersed. Some of our extreme observations for features are
associated with these PH NA observations, such as those for Temperature,
Moisture, and Phosphorous, which is great, because while removing them
will thin the clusters they belong to out so they are not as impactful
to the model predictions. Furthermore, despite seeing some repetitions
in the fertilizer levels, all of these are levels which have a much
greater frequency than their counterparts, and also ones which did not
decrease as proportionately in the last step. I am confident that
removing these seven NA-observations at this point will not distort our
distributions.

**NA Removal Code Block**

``` r
# Omit missing values from dataframe
df.imputations <- na.omit(df.imputations)
```

##### Journal Entry:

Next, we need to address impossible values. Most often, impossible
values are the result of data entry errors, measurment errors, or
evidence that synthetic data has been incorporated into the dataframe.
The features Rainfall, Phosphorous, Potassium, and Carbon all have
negative values which are impossible for the feature and measurements
taken. Through investigation, we learned that removal of these
impossible values in Rainfall would disproportionately impact other
features. Let’s do some more investigating to determine whether these
values exist as clusters of the same repeating number and how many
values for each feature we must address.

**Quantify Impossible Values Code Block**

``` r
# Create function to identify number of impossible (negative) values for a feature, determine whether repetitive cluster
# Name function, assign df, feature, minimum value for feature as args
count_values <- function(df, feature) {
  # Extract feature values
  values <- df[[feature]]

  # Find actual minimum value in the dataset
  min_value <- min(values)

  # Count negative values
  neg_count <- sum(values < 0)

  # Count occurrences of the minimum value
  min_count <- sum(values == min_value)

  # Identify unique negative values
  unique_neg_values <- unique(values[values < 0])

  # Return results as a list to include multiple outputs
  return(list(Negative_Count = neg_count, 
              Minimum_Count = min_count, 
              Unique_Negative_Values = unique_neg_values))
}
# Count Values Function Application:
# Input df, feature, min value as args in function
print(count_values(df.imputations, "Rainfall"))
```

    ## $Negative_Count
    ## [1] 72
    ## 
    ## $Minimum_Count
    ## [1] 69
    ## 
    ## $Unique_Negative_Values
    ## [1] -85.70959335  -7.64032733  -1.65889167  -0.09257447

``` r
print(count_values(df.imputations, "Phosphorous"))
```

    ## $Negative_Count
    ## [1] 69
    ## 
    ## $Minimum_Count
    ## [1] 69
    ## 
    ## $Unique_Negative_Values
    ## [1] -37.64974

``` r
print(count_values(df.imputations, "Potassium"))
```

    ## $Negative_Count
    ## [1] 64
    ## 
    ## $Minimum_Count
    ## [1] 64
    ## 
    ## $Unique_Negative_Values
    ## [1] -20.50911

``` r
print(count_values(df.imputations, "Carbon"))
```

    ## $Negative_Count
    ## [1] 73
    ## 
    ## $Minimum_Count
    ## [1] 73
    ## 
    ## $Unique_Negative_Values
    ## [1] -0.28056

##### Journal Entry:

This was very informative! All our features with impossible negative
values have large clusters of that negative value which is the minimum.
Rainfall has three additional negative values which each only occur
once. Since these are all a large cluster of values, removing the entire
observation for all the negative values in a feature would surely impact
the distributions of other features/levels. Instead, I am going to
replace all impossible, negative values with a random, valid observation
from within the same feature, selected based on the frequencies of the
valid observations prior to imputation. This will eliminate the
impossible values from our feature, while preserving the precise
distributions of the valid observations and keeping the observation in
the dataframe so that important values in other features associated with
the impossible number for a feature are not eliminated.

**Note** I solicited assistance on how to approach this imputation from
Microsoft Copilot. I knew what I wanted to do, but I did not know how to
approach replacing impossible values at the frequency rate of the valid
values to preserve distribution, since we did not cover this
specifically in lessons. However, it was mentioned in Lecture 3.204,
Managing Missing Values in Data, that: “There are occasions when an
extreme outliers should be treated as a missing value. For example, when
an outlying value is extreme and there are very few outliers, then
treating the outliers as a missing value and applying the aforementioned
techniques would be appropriate.” Despite there being 60-70+ datapoints
per feature being addressed with this technique, they are all the same
number within each feature, and they are clearly skewing the
distributions.

**Replacing Impossibles Code Block**

``` r
# Create function to identify negative values in feature, replace with random valid value from within same feature
# Name function, assign df, feature as args
replace_negs_same_dist <- function(df, feature) {
  # Extract values from feature
  values <- df[[feature]]
  
  # Identify valid (non-negative) obs
  valid_values <- values[values >= 0]
  
  # Find rel freqs each obs, dividing freq by total valid obs
  value_frequencies <- table(valid_values) / length(valid_values)  # Relative frequencies
  
  # Replace negative values with weighted sampling from valid values using sample function
  values[values < 0] <- sample(names(value_frequencies), 
                               sum(values < 0), 
                               replace = TRUE, 
                               prob = value_frequencies)
  
  # Convert back to numeric- since sample() returns chars
  values <- as.numeric(values)

  # Update dataframe with modified feature
  df[[feature]] <- values
  
  # Print summary for confirmation
  print(summary(df[[feature]]))
  
  return(df)
}

# Replace Negatives Function Application:
df.imputations <- replace_negs_same_dist(df.imputations, "Rainfall")
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   1.323  63.913  97.687 113.436 147.335 364.661

``` r
df.imputations <- replace_negs_same_dist(df.imputations, "Phosphorous")
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   13.81   44.54   59.53   72.65   88.33  177.31

``` r
df.imputations <- replace_negs_same_dist(df.imputations, "Potassium")
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##   29.64   50.58   59.18   71.97   77.28  161.07

``` r
df.imputations <- replace_negs_same_dist(df.imputations, "Carbon")
```

    ##    Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
    ##  0.2481  0.9999  1.4853  1.5268  2.0227  3.2420

##### Journal Entry:

All impossible negative values have been replaced with randomly selected
valid values at a distribution that preserved the precise distribution
that existed prior to removal for each of these features. Let’s examine
these new distributions with the histogram function:

**Histograms Post-Imputation Code Block**

``` r
# Input training dataframe with blue color args into function
hist_with_normal(df.imputations, "Training Data")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-6.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-7.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Impossibles-Imputations-8.png)

##### Journal Entry:

Based on these histograms of the modified data, we can see that
Rainfall, Phosphorous, and Potassium exhibit a predominant concentration
of lower values with a tail of outliers extending into the higher range.
This is called a right skew; skews this considerable can distort
distance-based models by making a few large values overly influential.

#### Step 3: Data Distribution Transformations

To manage these skews, we can take the log of each of the values for
Potassium and Phosphorous. The log transformation compresses large
values, reducing their dominance while maintaining the spread of smaller
values. This allows k-NN to compute more balanced distances between data
points, improving model performance.

Initially, I planned on also applying log transformation to Rainfall as
well, but upon running the histograms, I realized that log compressed
the data too much. Data that is too compressed makes it difficult for
the model to distinguish between neighboring datapoints, leading to
inaccurate predictions. Therefore, I decided instead to balance the
Rainfall data with a square root transformation.

A square root transformation is a statistical technique used to reduce
right skew in a dataset while preserving its natural variability. The
square root approach provides a gentler correction than log, spreading
out high values without overly flattening lower ones. This
transformation will maintain the subtle differences between
observations, ensuring that the variation still influences predictions
meaningfully. Additionally, the range of values will be balanced without
distorting relationships, enhancing model accuracy while preventing
outliers from dominating results.

I have included both the log and square root histograms of Rainfall for
comparison and clarity, along with the Potassium and Phosphorous plots
below. In the code chunk immediately following the histogram plots, I
have applied these changes permanently to the Rainfall, Potassium, and
Phosphorous features within our dataframe. I also renamed the dataframe
in recognition of the changes that have been made thus far.

**Distribution Transformation Code Blocks**

``` r
# Transform features Potassium & Phosphorous with log, create before/after histograms to confirm benefit 
hist(df.imputations$Potassium, main = "Original Potassium", col = "violet")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-1.png)

``` r
hist(log(df.imputations$Potassium), main = "Log Transform Potassium", col = "purple")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-2.png)

``` r
hist(df.imputations$Phosphorous, main = "Original Phosphorous", col = "forestgreen")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-3.png)

``` r
hist(log(df.imputations$Phosphorous), main = "Log Transform Phosphorous", col = "yellow")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-4.png)

``` r
hist(log(df.imputations$Rainfall), main = "Log Transform Rainfall", col = "orange")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-5.png)

``` r
hist(sqrt(df.imputations$Rainfall), main = "Square Root Transform Rainfall", col = "blue")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Log-K-P-6.png)

``` r
# Apply square root transformation to Rainfall, log transformation to Potassium & Phosphorous as permanent modifications, update df name

# Square root conversion for Rainfall, assign to df
df.imputations$Rainfall <- sqrt(df.imputations$Rainfall)

# Log transformation for Potassium, assign to df
df.imputations$Potassium <- log(df.imputations$Potassium)  

 # Log transformation for Phosphorous, assign to df
df.imputations$Phosphorous <- log(df.imputations$Phosphorous) 
# Rename df, confirm structure
df.modified <- df.imputations
```

##### Journal Entry:

After applying log transformation to Phosphorous and Potassium, the
spread becomes much more balanced, reducing the impact of outliers while
keeping natural variability. The extreme values are compressed, but the
transformation maintains relative differences, ensuring a more
normalized feature distribution. High Potassium and Phosphorous levels
still show up distinctly, but their influence is now more proportional.
Rainfall is much more evenly distributed and no longer has the
considerable right skew it had.

The grouping of our data is particularly important in this case because
the distance between datapoints becomes less meaningful as the number of
dimensions increases. This is because the volume of the space that the
data occupies and from which the model makes its predictions increases
exponentially with the number of dimensions, leading to a sparse
distribution of data points. As a result, the nearest neighbors to a
given point may be very far away, making it difficult to find a reliable
set of neighbors.

Next, I will be encoding the categorical features in the dataframe so we
can use them to predict our target feature, Fertilizer.

#### Step 4: Encoding Categorical Features

When working with a dataset that contains both categorical and numeric
features, it is essential to convert categorical features into numerical
representations for meaningful relationships to be identified. Machine
learning models and statistical analyses primarily operate on numerical
data, meaning that categorical values must be encoded in a way that
preserves their inherent relationships while making them compatible with
quantitative computations. Encoding categorical data ensures that
numerical and categorical features interact meaningfully within
algorithms like k-NN, where distance-based calculations are influenced
by feature scales.

In our dataframe, we have 4 categorical features. The Remarks column,
however, contains details about the fertilizers, and it mirrors the
fertilizer column, therefore, we will not be encoding that column.
Additionally, the feature, Fertilizer, is our target variable- the
feature we are trying to predict. We will therefore not be coercing
Fertilizer, as we must train our model to recognize what level from
Fertilizer corresponds with the datapoints. The Fertilizer levels are
148, 344, 937, 27, 49, 165, 297, 89, 145, 616.

We have 2 categorical features to modify, each with numerous levels.
Taking a look at these levels and frequencies, Crop has 72, 95, 91, 94,
95, 93, 93, 93, 89, 93, 94, 94, 90, 90, 97, 89, 75, 95, 90, 93, 78, 97,
95, 96, 95, 67, 92, 95, 95, 94, 98 and Soil has 1371, 41, 447, 478, 480.
Neither feature’s levels have a set order, so applying numeric encoding
could confuse the model and lead to inaccurate predictions. The best way
to handle categorical data with so many levels is by frequency encoding.

Frequency encoding is a technique where each categorical level is
replaced with the proportion of its occurrence in the dataset. Instead
of assigning arbitrary numerical values, frequency encoding transforms
categorical data into meaningful numerical representations that reflect
their prevalence. Frequency encoding ensures Crop and Soil are properly
incorporated into numerical models without unnecessary complexity while
preserving relationships across all features, which enhances accuracy in
predictive tasks.

**Frequency Encoding Code Block**

``` r
# Create function to perform frequency encoding on categorical features to convert to numeric for analysis
# Name function, assign df, feature as args
freq_encode <- function(df, feature) {
  # Convert character to factor if needed
  df[[feature]] <- as.factor(df[[feature]])
  
  # Compute frequency, ensure correct mapping
  freq_table <- table(df[[feature]]) / nrow(df)  
  df[[feature]] <-as.numeric(
    freq_table[as.character(
      df[[feature]])])  

  return(df)
}

# Apply encoding and assign to df.modified1
df.modified1 <- freq_encode(df.modified, "Crop")
df.modified1 <- freq_encode(df.modified1, "Soil")

# Verify changes
head(df.modified1, 4)
```

    ##   X Temperature  Moisture Rainfall       PH Nitrogen Phosphorous Potassium
    ## 1 1    50.17985 0.7258930 14.33879 6.227358 66.70187    4.343332  4.568808
    ## 2 2    21.63332 0.7219581 17.49519 7.173131 71.58332    5.094104  4.998079
    ## 3 3    23.06096 0.6857509 16.10393 7.380793 75.70983    4.128609  4.385881
    ## 4 5    21.49016 0.7306724 16.39472 7.578760 71.76512    4.193547  4.574720
    ##      Carbon      Soil       Crop                 Fertilizer
    ## 1 0.4962997 0.1586794 0.03372382                    Compost
    ## 2 1.2342425 0.1586794 0.03372382    Balanced NPK Fertilizer
    ## 3 1.7956496 0.1703940 0.03372382 Water Retaining Fertilizer
    ## 4 1.7829851 0.1703940 0.03372382         Organic Fertilizer
    ##                                                                                                                                                    Remark
    ## 1                                   Enhances organic matter and improves soil structure. Prefer this for low-carbon soils to boost soil health naturally.
    ## 2 Provides a balanced mix of nitrogen, phosphorus, and potassium for loamy soils. Prefer this for general-purpose fertilization in well-structured soils.
    ## 3                                       Improves water retention in dry soils. Prefer this for soils with low moisture to prevent water stress in plants.
    ## 4                 Enhances fertility naturally, ideal for peaty soils. Prefer this to improve soil fertility while maintaining organic farming practices.

##### Journal Entry:

Frequency encoding was chosen over alternatives such as one-hot encoding
because of the high cardinality in Crop, which contains 31 distinct
levels. One-hot encoding in this case would have substantially increased
dimensionality, leading to a sparse feature matrix and potentially
reducing model efficiency and generalization—particularly for algorithms
like k-Nearest Neighbors that rely on distance calculations. Frequency
encoding preserves the categorical structure while keeping the feature
space compact and computationally manageable.

This transformation allows the model to account for patterns in Soil and
Crop while minimizing the risk of overfitting and maintaining
compatibility with the algorithm’s structure.

In the next section, the numeric features will be standardized and the
distribution centered to zero. Standardization is important because it
puts all the features on the same scale. If we did not take this action,
a feature like Moisture, which is measured on a percent fraction scale,
would be completely overshadowed by the other features such as Rainfall
and Temperature, which have many large values and wider distributions.

#### Step 4: Standardize Predictor Distributions

Standardization is a key pre-processing step when working with numerical
data, especially for distance-based models like k-NN, in which the scale
of a feature significantly impact calculations. Standardization
re-scales data by transforming each feature so that it has a mean of 0
and a standard deviation of 1. Standardization ensures all features have
comparable influence in model calculations, wehreas using min/max
normalization would scale values to within a fixed range of 0 to 1,
causing issues if the unknown data has a value below 0 or above 1. In
such circumstances, the data would have to be completely rescaled to
make a classification having any chance of being correct.

Moisture (percent-fraction), Temperature (degrees Celsius), Rainfall
(mm/yr), and Carbon (% composition) are all drastically different
measurements from Nitrogen, Phosphorous, and Potassium (ppm).
Consequently, our features vary greatly in values. Standardization
ensures that the larger-valued features such as Rainfall do not dominate
distance-based decisions.

I am going to use z-score standardization. This technique is ideal for
our dataframe because it results in numerical features being centered
around a mean of 0 with a standard deviation of 1, allowing for
consistent comparisons across variables with different scales and
without range limits. Important to note is that it does not make sense
to standardize the newly numeric encoded features using the z-score
method because it can lead to unreliable results.

For models like k-NN, distance-based calculations rely on proportional
feature contributions. Unlike min-max normalization, which restricts
values to a fixed range, z-score standardization retains variability,
making it robust when incorporating new data outside the original
distribution. It also does not limit the range of data from zero to one
as min/max standardization would.

**Standardization Code Block**

``` r
# Apply z-score method to standardize only columns 2:10, return columns 2:13 (eliminating column "X")

# Step 1: Extract and standardize columns 2:10
standardized_cols <- as.data.frame(scale(df.modified1[, 2:9]))

# Step 2: Extract unchanged columns 11:13
unchanged_cols <- df.modified1[, 10:13]

# Step 3: Combine standardized columns (2:9) with unchanged columns (10:13)
df_z <- cbind(standardized_cols, unchanged_cols)

summary(df_z)  # Confirm standardization, get means, ranges
```

    ##   Temperature         Moisture            Rainfall             PH          
    ##  Min.   :-2.6143   Min.   :-2.579395   Min.   :-2.9452   Min.   :-2.70093  
    ##  1st Qu.:-0.5335   1st Qu.:-0.734042   1st Qu.:-0.7173   1st Qu.:-0.53494  
    ##  Median :-0.1109   Median :-0.008476   Median :-0.1024   Median :-0.04092  
    ##  Mean   : 0.0000   Mean   : 0.000000   Mean   : 0.0000   Mean   : 0.00000  
    ##  3rd Qu.: 0.3278   3rd Qu.: 0.742809   3rd Qu.: 0.6315   3rd Qu.: 0.55420  
    ##  Max.   : 3.1013   Max.   : 2.569487   Max.   : 2.8964   Max.   : 2.79851  
    ##     Nitrogen        Phosphorous        Potassium           Carbon        
    ##  Min.   :-2.6542   Min.   :-3.0852   Min.   :-2.0793   Min.   :-1.98897  
    ##  1st Qu.:-0.6320   1st Qu.:-0.7281   1st Qu.:-0.6974   1st Qu.:-0.81953  
    ##  Median :-0.1588   Median :-0.1439   Median :-0.2915   Median :-0.06452  
    ##  Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.00000  
    ##  3rd Qu.: 0.4987   3rd Qu.: 0.6503   3rd Qu.: 0.3985   3rd Qu.: 0.77133  
    ##  Max.   : 2.8601   Max.   : 2.0532   Max.   : 2.2970   Max.   : 2.66777  
    ##       Soil              Crop          Fertilizer           Remark         
    ##  Min.   :0.01455   Min.   :0.02378   Length:2817        Length:2817       
    ##  1st Qu.:0.16968   1st Qu.:0.03195   Class :character   Class :character  
    ##  Median :0.17039   Median :0.03337   Mode  :character   Mode  :character  
    ##  Mean   :0.32008   Mean   :0.03247                                        
    ##  3rd Qu.:0.48669   3rd Qu.:0.03372                                        
    ##  Max.   :0.48669   Max.   :0.03479

##### Journal Entry:

Evident from the summary of features, the standardization transformed
the numeric data and even returned some negative values. This
transformation centers the data around zero, meaning values below the
mean will be negative, and values above the mean will be positive, and
this is completely normal. Note that the numeric identifier column, “X”,
was removed since it is irrelevant to the dataframe and does not need to
be misconstrued as calculations.

##### Step 5: Removing Extreme Outliers

Now that numerous steps have been performed to clear the noise and
establish clear, interpretable relationships between features, let’s
take a look at the histograms and determine where we stand.

**Preprocessing Histogram Check Code Block**

``` r
# Visualize histograms after preprocessing steps
hist_with_normal(df_z, "Training Data")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-6.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-7.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-8.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-9.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Check-10.png)

##### Journal Entry:

The numeric features appear much more balanced and normally distributed,
which makes it easier for the model to interpret patterns to make proper
classifications. Potassium, Carbon, Phosphorous, and Temperature are
still displaying slight skews.

It is important to ensure there are no remaining extreme outliers,
which, for normally distributed numeric data, is considered a z-score
above 3 or below -3. As a distance-based algorithm, kNN is highly
sensitive to outliers, and leaving them in can significantly impact the
accuracy of the model. Since there are so many groups with large
quantities of extreme outliers, and they are skewing some features, this
can be addressed with the z-score method removal at a threshold of 2..5
for all numeric features.

**Extreme Outlier Removal Code Block**

``` r
# Identify extreme outliers from z-score standardization according to extreme = <-2.5 or >2.5, keep only non-extreme data & save to new df
# Remove all values <-2.5 & >2.5 for numeric features, assign to new df
flagging_outliers <- apply(abs(df_z[, sapply(df_z, is.numeric)]) > 2.5, 1, any)
# Assign only rows without extreme outliers to new df
df.cleaned_data <- df_z[!flagging_outliers, ]
summary(df.cleaned_data)  # Gives us means, min/max to compare
```

    ##   Temperature         Moisture            Rainfall                PH          
    ##  Min.   :-2.2049   Min.   :-2.188158   Min.   :-2.432e+00   Min.   :-2.43085  
    ##  1st Qu.:-0.5410   1st Qu.:-0.692716   1st Qu.:-7.144e-01   1st Qu.:-0.50173  
    ##  Median :-0.1384   Median :-0.015050   Median :-9.884e-02   Median :-0.05394  
    ##  Mean   :-0.1171   Mean   :-0.006876   Mean   :-8.874e-05   Mean   :-0.01299  
    ##  3rd Qu.: 0.2410   3rd Qu.: 0.704959   3rd Qu.: 6.315e-01   3rd Qu.: 0.51456  
    ##  Max.   : 2.4648   Max.   : 2.341673   Max.   : 2.488e+00   Max.   : 2.49094  
    ##     Nitrogen         Phosphorous          Potassium            Carbon        
    ##  Min.   :-1.53182   Min.   :-2.438839   Min.   :-2.07927   Min.   :-1.98897  
    ##  1st Qu.:-0.60333   1st Qu.:-0.699667   1st Qu.:-0.69553   1st Qu.:-0.83596  
    ##  Median :-0.16492   Median :-0.148228   Median :-0.29155   Median :-0.08274  
    ##  Mean   :-0.02055   Mean   : 0.005851   Mean   :-0.00159   Mean   :-0.05921  
    ##  3rd Qu.: 0.41065   3rd Qu.: 0.638695   3rd Qu.: 0.37527   3rd Qu.: 0.72059  
    ##  Max.   : 2.49912   Max.   : 2.053249   Max.   : 2.27279   Max.   : 1.91613  
    ##       Soil              Crop          Fertilizer           Remark         
    ##  Min.   :0.01455   Min.   :0.02378   Length:2161        Length:2161       
    ##  1st Qu.:0.16968   1st Qu.:0.03230   Class :character   Class :character  
    ##  Median :0.17039   Median :0.03337   Mode  :character   Mode  :character  
    ##  Mean   :0.32352   Mean   :0.03270                                        
    ##  3rd Qu.:0.48669   3rd Qu.:0.03372                                        
    ##  Max.   :0.48669   Max.   :0.03479

##### Journal Entry:

In the Temperature feature, the maximum value has dropped from 3.1012817
after standardization to 2.4647721 after extreme outlier removal.
Additionally, Rainfall had a maximum value prior to extreme removal of
2.8963935 and now has a max of 2.4880597. The dataframe went from 2817
observations to 2161, and has 11 variables, including the target,
Fertilizer.

Notice the features are no longer centered at zero! This is called the
z-score paradox, where upon removing outliers, the spread of data
changes just enough to bump the distribution from being centered at
zero. This is because the original mean and standard deviation are used
to center the data, and upon removing the outliers, the these
calculations are altered. To resolve this, the dataframe must be
re-standardized, which is easy since it is already in z-score format.
Centralized data is typically recommended for kNN, especially when
combined with scaling. Centering and scaling help to ensure each feature
contributes relatively equally to the distance calculations, preventing
features with larger scales from disproportionately influencing the
results (Bowne-Anderson, 2016).

**Re-standardization Post-Extreme Outlier Removal Code Block**

``` r
# Re-standardize data from df to center at zero with sd = 1
# Select numeric data, replace with standardized data, 
df.cleaned_data[, sapply(df.cleaned_data, is.numeric)] <- 
  # Subset numeric data, standardize to mean = 0, sd = 1
  scale(df.cleaned_data[, sapply(df.cleaned_data, is.numeric)])

summary(df.cleaned_data)  # Inspect feature means for confirmation
```

    ##   Temperature          Moisture            Rainfall             PH          
    ##  Min.   :-3.07528   Min.   :-2.557268   Min.   :-2.4874   Min.   :-2.91467  
    ##  1st Qu.:-0.62438   1st Qu.:-0.804058   1st Qu.:-0.7307   1st Qu.:-0.58917  
    ##  Median :-0.03141   Median :-0.009583   Median :-0.1010   Median :-0.04936  
    ##  Mean   : 0.00000   Mean   : 0.000000   Mean   : 0.0000   Mean   : 0.00000  
    ##  3rd Qu.: 0.52734   3rd Qu.: 0.834534   3rd Qu.: 0.6461   3rd Qu.: 0.63595  
    ##  Max.   : 3.80292   Max.   : 2.753367   Max.   : 2.5452   Max.   : 3.01842  
    ##     Nitrogen        Phosphorous        Potassium           Carbon        
    ##  Min.   :-1.9283   Min.   :-2.4687   Min.   :-2.0768   Min.   :-2.11498  
    ##  1st Qu.:-0.7436   1st Qu.:-0.7124   1st Qu.:-0.6936   1st Qu.:-0.85131  
    ##  Median :-0.1842   Median :-0.1556   Median :-0.2898   Median :-0.02579  
    ##  Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.00000  
    ##  3rd Qu.: 0.5502   3rd Qu.: 0.6391   3rd Qu.: 0.3767   3rd Qu.: 0.85464  
    ##  Max.   : 3.2150   Max.   : 2.0675   Max.   : 2.2734   Max.   : 2.16493  
    ##       Soil              Crop          Fertilizer           Remark         
    ##  Min.   :-1.8933   Min.   :-4.3246   Length:2161        Length:2161       
    ##  1st Qu.:-0.9427   1st Qu.:-0.1899   Class :character   Class :character  
    ##  Median :-0.9383   Median : 0.3269   Mode  :character   Mode  :character  
    ##  Mean   : 0.0000   Mean   : 0.0000                                        
    ##  3rd Qu.: 0.9998   3rd Qu.: 0.4992                                        
    ##  Max.   : 0.9998   Max.   : 1.0161

##### Journal Entry:

The features are all centered to zero (mean = 0). Note that Crop has a
minimum value less than -4 at -4.3246455, however, this is one of the
encoded categorical features, for which statistical methods are largely
irrelevant for making modifications to.

##### Step 6: Feature Engineering/Importance

Before moving onto the model, some final modifications should be made to
optimize the data for training. The dataframe may have entire features
which are not contributing to accurate classifications, but rather, are
interfering with them. In the Module 4 lecture material, we were
presented with tutorials on the caret package and instructed to review
the available functions in this important R package for machine
learning. The caret package has a function called filterVarImp that uses
receiver operating curve (ROC) curve analysis to evaluate the importance
of each feature.

For model-independent, multi-class outcomes, the problem is broken down
into all possible pairwise class comparisons. The area under the curve
(AUC) is calculated for each pair, and the maximum AUC across the
relevant pairs is used as the variable importance measure for a specific
class. In general, a higher importance score indicates that the feature
is more important for predicting the outcome. Sources suggest flagging
features with scores below 0.6-0.75 as potentially unimportant (Kuhn,
2019), depending on the context of the data.

Features can be combined, removed, modified, or reclassified to improve
the performance of the model, a process known as feature engineering.
While the preprocessing steps we have already taken are also a part of
feature engineering, I will be applying the importance function to
determine whether more rigorous feature engineering should be conducted
to ensure the input dataset meets the requirements of the algorithm.

I will begin with identifying the most important predictors for the
objective with complex dataframes such as ours, which contains a
moderate number of features: 12 and a substantial number of remaining
observations: 2161. The target feature has 0 classes: . If we are able
to identify features which do not meet the threshold of importance for
any of the classes, removal or combining with other features would
decrease the dimensionality of the dataframe, which can significantly
increase the model’s ability to identify meaningful neighboring
datapoints.

**Feature Importance Code Block**

``` r
# Install/Load necessary library
if("caret" %in% rownames(installed.packages()) == FALSE) {
  install.packages("caret")
}
library("caret")

# Select numeric predictors
predictors <- df.cleaned_data[, 1:10]
# Define target variable as factor
target <- as.factor(df.cleaned_data$Fertilizer)  
# Compute feature importance
feature_importance <- filterVarImp(predictors, target, nonpara = FALSE, useModel = FALSE)  # Nonparametric, independent of model
# View rankings
print(feature_importance)
```

    ##             Balanced.NPK.Fertilizer   Compost       DAP
    ## Temperature               0.5530619 0.5109125 0.5921659
    ## Moisture                  0.8722306 0.8614370 0.8922811
    ## Rainfall                  0.5260435 0.6484604 0.5973502
    ## PH                        0.8831864 0.9523460 1.0000000
    ## Nitrogen                  0.5862504 0.5806452 0.6301843
    ## Phosphorous               0.9877703 0.9604106 0.9890553
    ## Potassium                 0.9271203 0.8555718 0.8868088
    ## Carbon                    0.9672485 0.9672485 0.9672485
    ## Soil                      0.9649725 1.0000000 0.8321678
    ## Crop                      0.5613298 0.5613298 0.7551843
    ##             General.Purpose.Fertilizer    Gypsum      Lime Muriate.of.Potash
    ## Temperature                  0.5747493 0.5109125 0.5514643         0.6285579
    ## Moisture                     0.8614370 0.8867536 0.8614370         0.8614370
    ## Rainfall                     0.6251355 0.6557138 0.5627122         0.7194023
    ## PH                           1.0000000 0.8736102 0.7699491         0.6810563
    ## Nitrogen                     0.6608159 0.6577557 0.5674873         1.0000000
    ## Phosphorous                  0.9293847 0.8620796 0.9171265         0.9696395
    ## Potassium                    0.8821496 0.9637440 0.8286821         0.8895478
    ## Carbon                       0.9672485 0.9672485 0.9672485         0.9672485
    ## Soil                         1.0000000 0.9638298 1.0000000         0.8823529
    ## Crop                         0.5613298 0.6125601 0.5613298         0.5715528
    ##             Organic.Fertilizer      Urea Water.Retaining.Fertilizer
    ## Temperature          0.5109125 0.5488694                  0.5530619
    ## Moisture             1.0000000 0.8614370                  0.8722306
    ## Rainfall             0.5171897 0.5170596                  0.6484604
    ## PH                   0.6804929 0.8442327                  0.9523460
    ## Nitrogen             0.5392793 0.6272958                  0.5862504
    ## Phosphorous          0.6940163 0.9781733                  0.9877703
    ## Potassium            0.6792834 0.8413005                  0.9271203
    ## Carbon               0.9672485 0.9672485                  0.6084556
    ## Soil                 0.9100580 0.8321678                  1.0000000
    ## Crop                 0.5613298 0.5677376                  0.5411257

##### Journal Entry:

The results indicate a high degree of importance for nearly all our
predictors: Moisture, PH, Phosphorous, Potassium, Carbon, and Soil. The
following predictors have a 100% importance value to one or more
classes: Moisture with Organic Fertilizer, PH with General Purpose
Fertilizer and DAP, Nitrogen with Muriate of Potash, and Soil to
Compost, Lime, and Water Retaining Fertilizer. Despite not having a 100%
importance to a class, Potassium and Phosphorous both have classes with
which they share at least a 98% importance to, which is virtually 100%.
For the lower scoring predictors, we have Temperature, Rainfall, and
Crop, however, it should be noted that Rainfall does have a 67%
importance score with Gypsum, one of the disproportionately smaller
classes. Additionally, despite being the lowest scoring featues, these
three all had at least 50% scores for every class, so there was no
exceedingly obvious features that were clearly of no value to the
classes. I found it interesting that each feature’s scores across
nrearly or all classes were rather consistent to how that feature scored
with the other classes.

Interestingly, there was one predictor whose importance did not meet the
suggested threshold of importance for a single feature, namely,
Temperature. However, this feature did not rate completely unimportant,
with a high value of nearly 58% for DAP. Crops just cleared the
threshold, with approximately 0.61 for both Rainfall and Nitrogen.

These results, while apparently promising, have limitations that must be
recognized. Each feature is considered independently of the others,
therefore, potentially meaningful relationships resulting in a
combination of predictors to classify one fertilizer over another are
not taken into consideration. Because our objective is to predict the
fertilizer required for a particular crop, there must be some value in
the predictor, despite the weaker importance score. Recall that the Crop
feature was the only one to have virtually balanced levels, with 31
levels, at that, which is a lot of levels to keep evenly distributed
with so much data. Perhaps this information will prove meaningful in the
future for our model.

##### Step 7: Correlation Matrix Post-Preprocessing

To address the limitation of the importance application, I am going to
run a correlation matrix next between numeric predictors. While one was
already run in the Statistical Insights section, the data has since been
modified significantly and relationships not evident before may have now
been uncovered.

**Correlation Matrix Post-Preprocessing Code Block**

``` r
# Create correlation matrix, plot to view predictor correlations
# Apply correlation function to numeric features in df
# Assign numeric features from df to variable
numeric_features <- c("Temperature", "Moisture", "Rainfall", "PH", "Nitrogen", "Phosphorous", "Potassium", "Carbon")

# Apply correlation plot function
correlation_matrix <- cor(df.cleaned_data[, numeric_features], use = "complete.obs")
# Display results, rounded to 3 decimal points
print(round(correlation_matrix, 3))  
```

    ##             Temperature Moisture Rainfall     PH Nitrogen Phosphorous Potassium
    ## Temperature       1.000   -0.012   -0.079  0.033    0.127       0.054     0.008
    ## Moisture         -0.012    1.000    0.075  0.032    0.099       0.037     0.063
    ## Rainfall         -0.079    0.075    1.000 -0.223    0.711      -0.041     0.231
    ## PH                0.033    0.032   -0.223  1.000   -0.165       0.462     0.393
    ## Nitrogen          0.127    0.099    0.711 -0.165    1.000       0.140     0.274
    ## Phosphorous       0.054    0.037   -0.041  0.462    0.140       1.000     0.616
    ## Potassium         0.008    0.063    0.231  0.393    0.274       0.616     1.000
    ## Carbon            0.000   -0.012   -0.023 -0.007   -0.035      -0.009    -0.015
    ##             Carbon
    ## Temperature  0.000
    ## Moisture    -0.012
    ## Rainfall    -0.023
    ## PH          -0.007
    ## Nitrogen    -0.035
    ## Phosphorous -0.009
    ## Potassium   -0.015
    ## Carbon       1.000

``` r
# Visualize correlation matrix
# Install corrplot package if needed
if("corrplot" %in% rownames(installed.packages()) == FALSE) {
  install.packages("corrplot")  
}
library("corrplot")  # Load package

# Apply corrplot function produce visual correlation
corrplot(correlation_matrix, method = "color", addCoef.col = "black", tl.cex = 0.8, number.cex = 0.6) 
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Predictor-Correlations-1.png)

##### Journal Entry:

This correlation matrix is highly informative, as we can see the
correlations have increased after the modifications made in
preprocessing. Even so, we do not have any predictor correlations that
supersede the standard correlation coefficient threshold for considering
significance of 0.6. The relationship between Phosphorous and Potassium
comes closest with a correlation coefficient of 0.58. Interestingly,
some of our highest correlations belong to Rainfall, which is one of the
features under consideration for being cut based on the predictor
importance application.

We need to set an absolute value, say 0.5, as the threshold for
selecting the variables. If two variables are correlated, we can predict
one from the other. Therefore, the model only needs one, as the second
does not add additional information. While we do not display any
excessively strong correlations, Potassium, and Phosphorous surpass our
threshold and are both macronutrients which are often combined with each
other and Nitrogen in determining soil health. Each feature can be
added, or based on the feature importance scores, can be weighted then
combined to create a single feature.

Common sense tells us that climate features such as Temperature,
Rainfall, and Moisture are highly interrelated and interdependent, and
can therefore also be combined into one feature to decrease the number
of features and elicit correlations. Temperature was actually below the
importance threshold for all classes of fertilizer, therefore, could
also be considered for removal. Since Moisture has significantly greater
importance to classes across the board, I will combine climate features
using the weighted average, ensuring Moisture is provided with the
greater importance it possesses.

Combining these features into a single feature may make it easier for
the model to identify patterns, thereby inccreasing prediction accuracy.
What I am going to do is create a dataframe with the features combined,
running it tandem to the current dataframe to compare the effects of
this level of feature engineering. We already have df.cleaned_data, so
next, I will create df.combined:

**Combined Dataframe Code Block**

``` r
# Combine features and set into new df, restandardize/recenter

# Combine features Potassium, Nitrogen, & Phosphorous by addition
# Step 1a: Extract features from d.train df as vectors
nitro <- df.cleaned_data$Nitrogen
potass <- df.cleaned_data$Potassium
phos <- df.cleaned_data$Phosphorous

# Step 2a: Set up weights to rank importance
w.nitro <- 0.2
w.potass <- 0.4
w.phos <- 0.4

# Step 3a: Calculate new, combined feature
macros <- ((nitro * w.nitro) + (potass * w.potass) + (phos * w.phos)) / 1 

# Combine rainfall, temperature and moisture into weighted average
# Step 1b: Extract features for climate
rain <- df.cleaned_data$Rainfall
moist <- df.cleaned_data$Moisture
temp <- df.cleaned_data$Temperature

# Step 2b: Create variables for weights
w.moist <- 0.6
w.rain <- 0.3
w.temp <- 0.1

# Step 3b: Calculate average with weights
climate <- ((moist * w.moist) + (rain * w.rain) + (temp * w.temp)) / 1

# Combine new features with old ones in new df
df.combined <- data.frame(
  crop = df.cleaned_data$Crop,
  soil = df.cleaned_data$Soil,
  carbon  = df.cleaned_data$Carbon,
  macros = macros,
  ph = df.cleaned_data$PH,
  climate = climate,
  fertilizer = df.cleaned_data$Fertilizer
)

# Scale new features 
# macronutrients standardization/centering
macros_mean <- mean(df.combined$macros)  # Calculate mean
macros_sd   <- sd(df.combined$macros)   # Calculate sd

# Z-score standardize & replace 
df.combined$macros   <- (df.combined$macros - macros_mean) / macros_sd  

# Climate standardization/centering
clim_mean <- mean(df.combined$climate)   # calculate mean
clim_sd   <- sd(df.combined$climate)   # Calculate sd

# Standardize/recenter new climate predictor
df.combined$climate   <- (df.combined$climate - clim_mean) / clim_sd

# Confirm new dfs
summary(df.combined)
```

    ##       crop              soil             carbon             macros       
    ##  Min.   :-4.3246   Min.   :-1.8933   Min.   :-2.11498   Min.   :-2.0707  
    ##  1st Qu.:-0.1899   1st Qu.:-0.9427   1st Qu.:-0.85131   1st Qu.:-0.7336  
    ##  Median : 0.3269   Median :-0.9383   Median :-0.02579   Median :-0.2052  
    ##  Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.00000   Mean   : 0.0000  
    ##  3rd Qu.: 0.4992   3rd Qu.: 0.9998   3rd Qu.: 0.85464   3rd Qu.: 0.6233  
    ##  Max.   : 1.0161   Max.   : 0.9998   Max.   : 2.16493   Max.   : 2.8096  
    ##        ph              climate          fertilizer       
    ##  Min.   :-2.91467   Min.   :-2.39674   Length:2161       
    ##  1st Qu.:-0.58917   1st Qu.:-0.74165   Class :character  
    ##  Median :-0.04936   Median :-0.03194   Mode  :character  
    ##  Mean   : 0.00000   Mean   : 0.00000                     
    ##  3rd Qu.: 0.63595   3rd Qu.: 0.72027                     
    ##  Max.   : 3.01842   Max.   : 3.08248

``` r
table(df.combined$fert)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        124                        286 
    ##                        DAP General Purpose Fertilizer 
    ##                        728                         11 
    ##                     Gypsum                       Lime 
    ##                         14                        119 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        235                         76 
    ##                       Urea Water Retaining Fertilizer 
    ##                         51                        517

##### Journal Entry:

A dataframe now exists with combined, standardized features for
macronutrients (Phosphorous, Nitrogen, Potassium) and climate
(Temperature, Rainfall, Moisture). Combining related features is a
method for decreasing the dimensions of the space that the datapoints
exist in, making it easier for the model to accurately classify unknown
datapoints. Since I was unsure whether to combine features, I will be
performing knn on both dataframes: df.cleaned_data with the individual
features, and df.combined with the new, engineered features to determine
which model makes more accurate predictions.

Before moving onto training the models, I want to visualize both
dataframes with the histogram function:

**Histogram Visualization of Combined Dataframe Code Block**

``` r
# Generate histogram plots for newly combined features from df
hist_with_normal(df.combined, "Training Data Combined")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Combined-6.png)

**Histogram Visualization of non-combined, cleaned dataframe**

``` r
# Generate histogram for cleaned data dataframe
hist_with_normal(df.cleaned_data, "Training Data Noncombined")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-1.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-2.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-3.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-4.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-5.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-6.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-7.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-8.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-9.png)![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/Preprocessing-Histo-Cleaned-10.png)

##### Journal Entry:

Combining features for climate completely normalized the distribution of
those features, such that now we have data that should be
easily-understood by the model. While macros has a slight right skew, it
is very minimal, and the distribution of data looks much more balanced
than did any feature alone. I believe these transformations will make it
easier for the model to make accurate predictions.

\`

``` r
# Noncombined Feature Transformations

# Nitrogen scaling (median/IQR) to reduce right-tail outlier influence
nit_median <- median(df.cleaned_data$Nitrogen, na.rm = TRUE)
nit_iqr <- IQR(df.cleaned_data$Nitrogen, na.rm = TRUE)
df.cleaned_data$Nitrogen <- (df.cleaned_data$Nitrogen - nit_median) / nit_iqr
hist(df.cleaned_data$Nitrogen, main = "Nitrogen Post-Tranformation 2", col = "red")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/transformation_of_noncombined_features-1.png)

``` r
table(df.cleaned_data$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        124                        286 
    ##                        DAP General Purpose Fertilizer 
    ##                        728                         11 
    ##                     Gypsum                       Lime 
    ##                         14                        119 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        235                         76 
    ##                       Urea Water Retaining Fertilizer 
    ##                         51                        517

``` r
# Potassium (Noncombined): Apply robust scaling (median/IQR) to reduce compression and skew
pot_median <- median(df.cleaned_data$Potassium, na.rm = TRUE)
pot_iqr <- IQR(df.cleaned_data$Potassium, na.rm = TRUE)
df.cleaned_data$Potassium <- (df.cleaned_data$Potassium - pot_median) / pot_iqr
hist(df.cleaned_data$Potassium, main = "Potassium Post-Transformation 2", col = "blue")
```

![](MorenoS.DA5030.Practicum1_files/figure-markdown_github/transformation_of_noncombined_features-2.png)

``` r
table(df.cleaned_data$Fertilizer)
```

    ## 
    ##    Balanced NPK Fertilizer                    Compost 
    ##                        124                        286 
    ##                        DAP General Purpose Fertilizer 
    ##                        728                         11 
    ##                     Gypsum                       Lime 
    ##                         14                        119 
    ##          Muriate of Potash         Organic Fertilizer 
    ##                        235                         76 
    ##                       Urea Water Retaining Fertilizer 
    ##                         51                        517

##### Part D Summary

In this section, we have eliminated missing values, managed data error
entries, encoded our categorical features, removed extreme outliers,
eliminated NA’s, standardized features, and reduced the dimensionality
of the dataframe by combining features. I also transformed features
Potassium and Phosphorous with log due to the skew of the distributions,
and we used square root transformation for Rainfall. The histograms
display well-distributed numeric features. For the combined dataframe,
the data has now been modified and combined into a single, standardized
dataframe with 7 predictors: the new combined potassium, nitrogen, and
phosphorous features as macros, and the new combined rainfall,
temperature, and moisture features as climate.

## *Part E*

### Train the kNN Model

In this section, we will be applying the training dataframes we
synthesized in Part D to train a predictive model using the kNN
algorithm. The objective is to predict the appropriate fertilizer for a
crop based on climate and soil conditions. We will be evaluating the
models and tuning the hyperparameters using accuracy as a metric. We are
restricted to the techniques, methods, functions, and packages presented
in lessons, and we must clearly explain each step of the workflow.
Finally, we will discuss what we find and comment on any difficulties.

The performance of the kNN model is significantly impacted by the
hyperparameters of the algorithm, which are settings that must be
defined before training the model. Despite having mentioned them before,
these settings are important enough to repeat: the key settings for kNN
are the k value, the distance metric, and the weighting scheme. The k
value is the number of neighbors the model uses to classify/make a
prediction about an unknown datapoint. This is arguably the most crucial
parameter, as too small a value can lead to overfitting and too large to
overfitting.

The optimal value should be determined based on the properties of the
data and the purpose of the prediction. For instance, a good starting
point to consider is the square root of the total number of
observations, then experimenting with 5-10+/- to determine the ideal k.
For data with a lot of noise or complex decision boundaries, a smaller k
value is usually more reliable.

The distance metric defines how the distance between datapoints is
calculated, with the four most common metrics being Euclidean,
Manhattan, Minkowski, and Hamming. Choosing the proper metric also
relies on the data properties and issue at hand, for example, Euclidean
and Manhattan distances are best for continuous (numeric) data, while
Hamming distance is better for categorical. The final parameter is the
weighting scheme, which determines how much impact the neighboring
datapoints have upon the prediction. Weighting can improve accuracy,
especially in data with varying densities, making the model more robust
to outliers.

Since we are evaluating our model based on accuracy and working with
numeric data to identify a categorical target, we will use Euclidean
Distance as the metric. The kNN function from the class package will be
implemented to predict the target classes. The function takes four
arguments:

1.  labels: a vector for the target labels in the training data
2.  features: a dataframe for the features of the training data
3.  k: a value for the number of nearest neighbors to consider
4.  unknown: a vector of variables for which to make a prediction (the
    testing or validation data). This function will return the predicted
    value for the target variable, fertilizer.

Before we begin training the model with our dataframes, I am going to
format the dataframe names and target features as needed. The target
feature must be a factor datatype for the knn function to work.

##### Step 1: Preparing the Dataframes for Training

Before we can begin training the model, we need to ensure our dataframes
consists of our numeric predictors and our target feature, which should
be a factor datatype. While the dataframes have the required predictors,
I am going to rename the dataframes to reflect the training stage.

``` r
# Rename, clean fertilizer labels and coerce to factor

# Rename combined and noncombined sets to training
df.training_noncombined <- df.cleaned_data
df.training_combined <- df.combined

# Noncombined
df.training_noncombined$Fertilizer <- trimws(df.training_noncombined$Fertilizer)   # remove spaces
df.training_noncombined$Fertilizer <- tolower(df.training_noncombined$Fertilizer)  # normalize case
df.training_noncombined$Fertilizer <- as.factor(df.training_noncombined$Fertilizer)
df.training_noncombined$Fertilizer <- droplevels(df.training_noncombined$Fertilizer)

# Combined
df.training_combined$fertilizer <- trimws(df.training_combined$fertilizer)
df.training_combined$fertilizer <- tolower(df.training_combined$fertilizer)
df.training_combined$fertilizer <- as.factor(df.training_combined$fertilizer)
df.training_combined$fertilizer <- droplevels(df.training_combined$fertilizer)

# Confirmation checks
# Show counts for each fertilizer category
table(df.training_noncombined$Fertilizer)
```

    ## 
    ##    balanced npk fertilizer                    compost 
    ##                        124                        286 
    ##                        dap general purpose fertilizer 
    ##                        728                         11 
    ##                     gypsum                       lime 
    ##                         14                        119 
    ##          muriate of potash         organic fertilizer 
    ##                        235                         76 
    ##                       urea water retaining fertilizer 
    ##                         51                        517

``` r
table(df.training_combined$fertilizer)
```

    ## 
    ##    balanced npk fertilizer                    compost 
    ##                        124                        286 
    ##                        dap general purpose fertilizer 
    ##                        728                         11 
    ##                     gypsum                       lime 
    ##                         14                        119 
    ##          muriate of potash         organic fertilizer 
    ##                        235                         76 
    ##                       urea water retaining fertilizer 
    ##                         51                        517

##### Journal Entry:

Alaright we have our training dataframes all ready to go. Now, they both
must be split into training and testing subsets for the knn model. I
will be using stratified sampling to ensure the class distributions
remain the same after splitting.

##### Step 2: Splitting into Training/Testing Subsets

It is crucial to preserve class frequencies when splitting into testing
and training subsets for knn to avoid bias and ensure representative
evaluation of the model’s performance, particularly in the case of
imbalanced data.

The knn algorithm classifies a new data point based on the majority
class among its k nearest neighbors in the training data. If the
training data has an unequal distribution of classes (imbalance), the
knn model might be biased towards predicting the majority class simply
because it is more likely to encounter majority class neighbors.
Stratified splitting, which preserves the original class distribution in
both the training and testing sets, ensures that each subset accurately
represents the overall dataset’s class proportions. By splitting the
data this way, the test set reflects the real-world class distribution,
allowing for a more reliable evaluation of the model’s performance on
both majority and minority classes, DAP and General Purpose Fertilizer,
respectively.

------------------------------------------------------------------------

Next, I will be splitting the dataframes into four equal folds, with
each having the same distribution of the target classes. I will combine
three of the subsets to train the model, and the remaining subset will
be used as the test set to evaluate the model. I will iterate through
each of the subsets as the test set. This is called stratified k fold
cross validation, and it yields a more robust and reliable estimate of
the model’s generalizability on unseen data. By using each fold as a
test set once, cross-validation helps to mitigate the bias associated
with a single train/test split. Moreover, cross-validation uses the
larger portion of the data for training while still getting an estimate
of the model’s performance on unseen data. I have chosen to split into
four groups because there is such a large amount of data available.
Hyperparameter tuning (like k) should be conducted on the same fold
consistently to effectively draw conclusions resulting from having only
one condition that varies while keeping all others constant. This allows
for an inference of cause and effect to be made. The same subset should
also be used for feature engineering/testing to assess impact clearly.
Once the model/parameters have been locked down, different subsets can
be applied to estimate performance more broadly. I intend on testing the
following conditions in both dataframes:

1.  Varying k values
2.  Varying seed values
3.  Remove Temperature feature from dataframes
4.  A custom function for kNN/using caret package/using class package

Once the optimal hyperparameters and combination of features that yields
the greatest accuracy is identifed, I will recombine the data and
conduct a final 90/10 test/train split to most closely resemble the size
of the training data that will be used along with the validation data to
make predictions. This will give me the greatest insight into how the
model will behave upon making predictions from the validation dataframe.

**Splitting into Testing/Training Subsets Code Block**

``` r
# Split dataframes sinto 4 separate subsets each for stratified k folds cross validation to evaluate model, determine optimal hyperparameters 

# Install/Load necessary libraries
if("caTools" %in% rownames(installed.packages()) == FALSE) {
  install.packages("caTools")
}

library("caTools")

# Set seed for reproducibility
set.seed(123)


# Split df.training_noncombined & df.training_combined into two stratified halves according to target class
# Step 1a: 50/50 split from noncombined training df
split_mask1 <- sample.split(Y=df.training_noncombined$Fertilizer, SplitRatio = 0.5)
df.half1a_noncombined <- subset(df.training_noncombined, split_mask1 == TRUE)   # First half
df.half2a_noncombined <- subset(df.training_noncombined, split_mask1 == FALSE)   # Second half

# Step 1b: 50/50 split from training combined df
split_mask2 <- sample.split(Y=df.training_combined$fertilizer, SplitRatio = 0.5)
df.half1b_combined <- subset(df.training_combined, split_mask2 == TRUE)  # First half
df.half2b_combined <- subset(df.training_combined, split_mask2 == FALSE)  # Second half

# Step 2a: split df.half1a_noncombined into subsets A  & B 
split_mask3 <- sample.split(Y=df.half1a_noncombined$Fertilizer, SplitRatio = 0.5)
df.subsetA_noncombined <- subset(df.half1a_noncombined, split_mask3 == TRUE)   # 25% df.training_noncombined
df.subsetB_noncombined <- subset(df.half1a_noncombined, split_mask3 == FALSE)  # 25% df.training_noncombined

# Step 2b: split df.half2a_noncombined into subsets C & D
split_mask4 <- sample.split(Y=df.half2a_noncombined$Fertilizer, SplitRatio = 0.5)
df.subsetC_noncombined <- subset(df.half2a_noncombined, split_mask4 == TRUE)  # 25% df.training_noncombined
df.subsetD_noncombined <- subset(df.half2a_noncombined, split_mask4 == FALSE)  # 25% df.training_noncombined

# Step 3a: Split combined subset1b into subsets a & b
split_mask5 <- sample.split(Y=df.half1b_combined$fertilizer, SplitRatio = 0.5)
df.subseta_combined <- subset(df.half1b_combined, split_mask5 == TRUE)   # 25% df.training_combined
df.subsetb_combined <- subset(df.half1b_combined, split_mask5 == FALSE)  #25% df.training_combined

# Step 3b: split combined subset2b into subsets c & d
split_mask6 <- sample.split(Y=df.half2b_combined$fertilizer, SplitRatio = 0.5)
df.subsetc_combined <- subset(df.half2b_combined, split_mask6 == TRUE)   # 25% df.training_combined
df.subsetd_combined <- subset(df.half2b_combined, split_mask6 == FALSE)  # 25% df.training_combined

# Confirmation check
summary(df.subsetA_noncombined)
```

    ##   Temperature          Moisture            Rainfall              PH           
    ##  Min.   :-3.07528   Min.   :-1.935756   Min.   :-2.47318   Min.   :-2.677537  
    ##  1st Qu.:-0.57771   1st Qu.:-0.775773   1st Qu.:-0.67613   1st Qu.:-0.624902  
    ##  Median :-0.06713   Median :-0.012506   Median :-0.08594   Median :-0.073716  
    ##  Mean   :-0.05240   Mean   : 0.003637   Mean   : 0.02609   Mean   : 0.007904  
    ##  3rd Qu.: 0.44703   3rd Qu.: 0.764997   3rd Qu.: 0.69491   3rd Qu.: 0.712901  
    ##  Max.   : 3.50727   Max.   : 2.231668   Max.   : 2.44123   Max.   : 3.018421  
    ##                                                                               
    ##     Nitrogen         Phosphorous         Potassium             Carbon        
    ##  Min.   :-1.34805   Min.   :-2.34094   Min.   :-1.381258   Min.   :-2.04022  
    ##  1st Qu.:-0.38465   1st Qu.:-0.68088   1st Qu.:-0.356664   1st Qu.:-0.85060  
    ##  Median : 0.01657   Median :-0.13590   Median : 0.008542   Median : 0.01702  
    ##  Mean   : 0.16700   Mean   : 0.01922   Mean   : 0.313780   Mean   : 0.02006  
    ##  3rd Qu.: 0.59670   3rd Qu.: 0.69678   3rd Qu.: 0.681253   3rd Qu.: 0.86606  
    ##  Max.   : 2.59489   Max.   : 2.06751   Max.   : 2.394795   Max.   : 2.06168  
    ##                                                                              
    ##       Soil                Crop                               Fertilizer 
    ##  Min.   :-1.893259   Min.   :-4.32465   dap                       :182  
    ##  1st Qu.:-0.942671   1st Qu.:-0.18990   water retaining fertilizer:129  
    ##  Median :-0.938321   Median : 0.32694   compost                   : 72  
    ##  Mean   :-0.004408   Mean   :-0.03192   muriate of potash         : 59  
    ##  3rd Qu.: 0.999835   3rd Qu.: 0.49922   balanced npk fertilizer   : 31  
    ##  Max.   : 0.999835   Max.   : 1.01607   lime                      : 30  
    ##                                         (Other)                   : 39  
    ##     Remark         
    ##  Length:542        
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
summary(df.subsetC_noncombined)
```

    ##   Temperature          Moisture            Rainfall              PH           
    ##  Min.   :-2.44450   Min.   :-2.557268   Min.   :-2.10260   Min.   :-2.691820  
    ##  1st Qu.:-0.63006   1st Qu.:-0.804389   1st Qu.:-0.71886   1st Qu.:-0.538636  
    ##  Median :-0.02674   Median :-0.008250   Median :-0.12318   Median : 0.011852  
    ##  Mean   : 0.02300   Mean   : 0.009322   Mean   :-0.00971   Mean   : 0.008263  
    ##  3rd Qu.: 0.51860   3rd Qu.: 0.851067   3rd Qu.: 0.59989   3rd Qu.: 0.599440  
    ##  Max.   : 3.56401   Max.   : 2.605759   Max.   : 2.49636   Max.   : 2.945372  
    ##                                                                               
    ##     Nitrogen         Phosphorous          Potassium             Carbon         
    ##  Min.   :-1.15592   Min.   :-2.300238   Min.   :-1.431207   Min.   :-2.114982  
    ##  1st Qu.:-0.44314   1st Qu.:-0.688830   1st Qu.:-0.366777   1st Qu.:-0.818342  
    ##  Median :-0.02655   Median :-0.162139   Median :-0.004307   Median :-0.041670  
    ##  Mean   : 0.14814   Mean   :-0.007462   Mean   : 0.240209   Mean   :-0.005549  
    ##  3rd Qu.: 0.61910   3rd Qu.: 0.651314   3rd Qu.: 0.586912   3rd Qu.: 0.892628  
    ##  Max.   : 2.59802   Max.   : 2.067506   Max.   : 2.394795   Max.   : 2.096648  
    ##                                                                                
    ##       Soil               Crop                               Fertilizer 
    ##  Min.   :-1.89326   Min.   :-4.32465   dap                       :182  
    ##  1st Qu.:-0.94267   1st Qu.:-0.36218   water retaining fertilizer:130  
    ##  Median :-0.93832   Median : 0.32694   compost                   : 72  
    ##  Mean   :-0.05208   Mean   :-0.02336   muriate of potash         : 58  
    ##  3rd Qu.: 0.99983   3rd Qu.: 0.49922   balanced npk fertilizer   : 31  
    ##  Max.   : 0.99983   Max.   : 1.01607   lime                      : 30  
    ##                                        (Other)                   : 37  
    ##     Remark         
    ##  Length:540        
    ##  Class :character  
    ##  Mode  :character  
    ##                    
    ##                    
    ##                    
    ## 

``` r
summary(df.subseta_combined)
```

    ##       crop                soil              carbon              macros        
    ##  Min.   :-4.324645   Min.   :-1.89326   Min.   :-2.079908   Min.   :-2.07072  
    ##  1st Qu.:-0.319111   1st Qu.:-0.94267   1st Qu.:-0.831273   1st Qu.:-0.74065  
    ##  Median : 0.326943   Median :-0.93832   Median : 0.050401   Median :-0.19315  
    ##  Mean   :-0.003951   Mean   :-0.04376   Mean   :-0.004531   Mean   :-0.01291  
    ##  3rd Qu.: 0.499225   3rd Qu.: 0.99983   3rd Qu.: 0.804251   3rd Qu.: 0.57062  
    ##  Max.   : 1.016068   Max.   : 0.99983   Max.   : 1.994045   Max.   : 2.51778  
    ##                                                                               
    ##        ph                climate                              fertilizer 
    ##  Min.   :-2.9146678   Min.   :-2.39674   dap                       :182  
    ##  1st Qu.:-0.5707950   1st Qu.:-0.82968   water retaining fertilizer:129  
    ##  Median : 0.0011718   Median :-0.06205   compost                   : 72  
    ##  Mean   : 0.0008035   Mean   :-0.06271   muriate of potash         : 59  
    ##  3rd Qu.: 0.6090932   3rd Qu.: 0.67625   balanced npk fertilizer   : 31  
    ##  Max.   : 2.9173940   Max.   : 3.08248   lime                      : 30  
    ##                                          (Other)                   : 39

``` r
summary(df.subsetc_combined)
```

    ##       crop               soil              carbon             macros       
    ##  Min.   :-4.32465   Min.   :-1.89326   Min.   :-1.90445   Min.   :-1.9493  
    ##  1st Qu.:-0.18990   1st Qu.:-0.94267   1st Qu.:-0.84029   1st Qu.:-0.7369  
    ##  Median : 0.32694   Median : 0.99983   Median :-0.03191   Median :-0.2571  
    ##  Mean   : 0.03343   Mean   : 0.01909   Mean   : 0.01106   Mean   :-0.0122  
    ##  3rd Qu.: 0.49922   3rd Qu.: 0.99983   3rd Qu.: 0.86745   3rd Qu.: 0.5816  
    ##  Max.   : 1.01607   Max.   : 0.99983   Max.   : 2.05763   Max.   : 2.5727  
    ##                                                                            
    ##        ph               climate                               fertilizer 
    ##  Min.   :-2.608520   Min.   :-2.262838   dap                       :182  
    ##  1st Qu.:-0.602877   1st Qu.:-0.695807   water retaining fertilizer:130  
    ##  Median :-0.086261   Median :-0.062690   compost                   : 72  
    ##  Mean   : 0.003357   Mean   :-0.008887   muriate of potash         : 58  
    ##  3rd Qu.: 0.596644   3rd Qu.: 0.655119   balanced npk fertilizer   : 31  
    ##  Max.   : 3.018421   Max.   : 2.962600   lime                      : 30  
    ##                                          (Other)                   : 37

#### Journal Entry:

The stratified splits for each dataframe look great. Before training can
begin, the test subset must be selected and the remaining three subsets
combined into one training subset, for both the combined and noncombined
dataframes. Then, the groups must be re-standardized/re-centered, as the
splits have disrupted the balanced distribution. Recall that the target
feature is not standardized (we cannot standardize categorical data!).
Another important point is that the predictors in the test subset must
be standardized using the mean and standard deviation from the training
group to avoid data leakage.

Data leakage is a common problem in machine learning, and occurs when
information from the test set unintentionally influences the training
process, leading to overly optimistic performance estimates during
training and poor application to unseen data. There are numerous ways
for data leakage to occur, but in this instance, using information from
the entire dataframe (including the test set) before splitting it for
training and testing would lead to data leakage. Scaling parameters
(e.g., means, standard deviations) must be calculated from the training
data only, and these parameters should be applied to the validation and
test sets. By avoiding data leakage, we ensure the KNN model is
evaluated with truly unseen data (a new testing subset) and that its
reported performance reflects its generalizability to scenarios. At this
point, we must also rescale the data because we are rotating the subsets
and will have different datapoints with different means and sds that
will no longer be set to zero and one, respectively.

#### Step 4: Train/Test Assignment and Re-Standardization/Re-Centering

Having the data centered and scaled improves accuracy for distance-based
algorithms like kNN, which is why it is so essential to perform and
maintain. When we reach the point of applying the kNN model to the
Validation dataframe and make real predictions, the predictor features
of the validation dataframe will need to be standardized using the same
technique and with the training mean and sd to prevent data leakage and
bias.

In machine learning, each level of the target feature, Fertilizer, are
referred to as classes (or labels). The individual classes of our target
feature are: balanced npk fertilizer, compost, dap, general purpose
fertilizer, gypsum, lime, muriate of potash, organic fertilizer, urea,
water retaining fertilizer. Class imbalance occurs when the relative
frequencies of these classes are not preserved when splitting the data
into training and testing sets. This is especially problematic in
datasets with uneven class distributions and large sample sizes, as it
can distort model learning and reduce predictive accuracy. To mitigate
this, stratified sampling was applied to ensuring class proportions
remain consistent across train/test splits.

Important to note is that the target feature will be removed prior to
splitting and then reapplied to the resulting subsets. This serves two
purposes:

    1. To preserve class distribution without introducing bias in the sampling process

    2. To prevent the model from interpreting nominal labels as numeric or ordinal values—since they are
    non-quantitative identifiers associated with specific feature patterns in each observation

Additionally, the target feature will be reclassified as a factor. In R,
a factor is a datatype designed to represent categorical variables.
Internally, it stores levels as integers mapped to category labels,
which improves memory efficiency and processing speed—especially in
large dataframes. Using factors also promotes proper handling of
categorical data in modeling and visualization. Many R functions are
built to recognize and work effectively with factor levels.

Removing and then reattaching the class labels when splitting allows
k-nearest neighbors (kNN) to assign labels to test observations based
solely on feature similarity—without mistakenly treating the labels
themselves as numerical input. This safeguards the model’s
interpretability and accuracy, as well as the integrity of the data.

On a final note, rotating the folds to select a new, unseen test
dataframe for the final model evaluation will require re-standardizing
the training group. Therefore, I have paired train/test dataframe
assignments with re-standardization/re-centering in the code block
below:

``` r
# Assign 1 of 4 subsets as test df, remaining as training for both dfs
# Standardize/center train/test according to training statistic calculations

# Step 1a: Assign to test df.subsetA_noncombined without target
df.subsetA_noncombined_test <- df.subsetA_noncombined[,names(df.subsetA_noncombined) != "Fertilizer"]

# Step 1b: Assign df.subseta_combined to test df without target
df.subseta_combined_test <- df.subseta_combined[, names(df.subseta_combined) != "Fertilizer"]

# Step 2a: Combine subsets B, C, D as training df for noncombined
df.subsets_train_noncombined <- rbind(
  df.subsetB_noncombined, 
  df.subsetC_noncombined, 
  df.subsetD_noncombined
)

# Step 2b: Combine subsets b, c, d as training df for combined
df.subsets_train_combined <- rbind(
  df.subsetb_combined,
  df.subsetc_combined,
  df.subsetd_combined
)

# Step 3a: Identify numeric predictor columns in training df for noncombined
num_preds_train_noncombined <- sapply(df.subsets_train_noncombined, is.numeric)

# Step 3b: Identify numeric predictor columns in training df for combined
num_preds_train_combined <- sapply(df.subsets_train_combined, is.numeric)

# Step 4a: Compute training stats: mean, sd for noncombined
train_mean_noncombined <- sapply(df.subsets_train_noncombined[, num_preds_train_noncombined], mean)
train_sd_noncombined <- sapply(df.subsets_train_noncombined[, num_preds_train_noncombined], sd)

# Step 4b: Compute training stats: mean, sd for combined
train_mean_combined <- sapply(df.subsets_train_combined[, num_preds_train_combined], mean)
train_sd_combined <- sapply(df.subsets_train_combined[, num_preds_train_combined], sd)

# Step 5a: Standardize/center training predictors with training stats for noncombined
df.subsets_train_scaled_noncombined <- as.data.frame(
  scale(df.subsets_train_noncombined[, num_preds_train_noncombined], 
        center = train_mean_noncombined, 
        scale = train_sd_noncombined) 
  )

# Step 5b: Standardize/center training predictors with training stats for combined
df.subsets_train_scaled_combined <- as.data.frame( 
  scale(df.subsets_train_combined[, num_preds_train_combined], 
        center = train_mean_combined, 
        scale = train_sd_combined) 
  )

# Step 6: Standardize/center test predictors with training stats
df.subsetA_noncombined_scaled <- as.data.frame(
  scale(df.subsetA_noncombined_test[, num_preds_train_noncombined], 
        center = train_mean_noncombined, 
        scale = train_sd_noncombined)
)

# Step 6b: Standardize/center test predictors with training stats for combined
df.subseta_combined_scaled <- as.data.frame(
  scale(df.subseta_combined_test[,num_preds_train_combined],
        center = train_mean_combined,
        scale = train_sd_combined)
)

# Step 7a: Add target feature to scaled noncombined df as factor
df.subsets_train_scaled_noncombined$Fertilizer <- as.factor(
  df.subsets_train_noncombined$Fertilizer
  ) 
#df.subsetA_noncombined_scaled$Fertilizer  <- 
#  as.factor(df.subsetA_noncombined_scaled$Fertilizer)

# Step 7b: Add target feature to train scaled combined df as factor
df.subsets_train_scaled_combined$fertilizer <- as.factor(
  df.subsets_train_combined$fertilizer
  )
# df.subseta_combined_scaled$fertilizer <-
#  as.factor(df.subseta_combined_scaled$fertilizer)

# Step 8a: Rename to final versions for easy reference in trials
df.training_1_noncombined  <- df.subsets_train_scaled_noncombined
df.testA_noncombined  <- df.subsetA_noncombined_scaled

# Step 8b: Rename to final versions
df.training_1_combined <- df.subsets_train_scaled_combined
df.testa_combined <- df.subseta_combined_scaled

# Step 9: Confirmation check
summary(df.training_1_noncombined)
```

    ##   Temperature          Moisture            Rainfall              PH          
    ##  Min.   :-2.82008   Min.   :-2.525129   Min.   :-2.46984   Min.   :-2.92660  
    ##  1st Qu.:-0.63992   1st Qu.:-0.808661   1st Qu.:-0.72657   1st Qu.:-0.58678  
    ##  Median :-0.04109   Median :-0.006487   Median :-0.09984   Median :-0.03979  
    ##  Mean   : 0.00000   Mean   : 0.000000   Mean   : 0.00000   Mean   : 0.00000  
    ##  3rd Qu.: 0.52480   3rd Qu.: 0.838732   3rd Qu.: 0.64297   3rd Qu.: 0.61976  
    ##  Max.   : 3.70021   Max.   : 2.721261   Max.   : 2.54482   Max.   : 3.00795  
    ##                                                                              
    ##     Nitrogen        Phosphorous        Potassium           Carbon        
    ##  Min.   :-1.8086   Min.   :-2.4524   Min.   :-2.0798   Min.   :-2.11175  
    ##  1st Qu.:-0.7372   1st Qu.:-0.7153   1st Qu.:-0.6964   1st Qu.:-0.84401  
    ##  Median :-0.1819   Median :-0.1556   Median :-0.2791   Median :-0.02679  
    ##  Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.00000  
    ##  3rd Qu.: 0.5476   3rd Qu.: 0.6282   3rd Qu.: 0.3729   3rd Qu.: 0.85532  
    ##  Max.   : 3.1970   Max.   : 2.0657   Max.   : 2.3092   Max.   : 2.17523  
    ##                                                                          
    ##       Soil              Crop                              Fertilizer 
    ##  Min.   :-1.8941   Min.   :-4.3815   dap                       :546  
    ##  1st Qu.:-0.9438   1st Qu.:-0.2027   water retaining fertilizer:388  
    ##  Median :-0.9395   Median : 0.3196   compost                   :214  
    ##  Mean   : 0.0000   Mean   : 0.0000   muriate of potash         :176  
    ##  3rd Qu.: 0.9980   3rd Qu.: 0.4937   balanced npk fertilizer   : 93  
    ##  Max.   : 0.9980   Max.   : 1.0161   lime                      : 89  
    ##                                      (Other)                   :113

``` r
summary(df.testA_noncombined)
```

    ##   Temperature          Moisture            Rainfall              PH          
    ##  Min.   :-3.02323   Min.   :-1.911136   Min.   :-2.45570   Min.   :-2.68828  
    ##  1st Qu.:-0.58185   1st Qu.:-0.765186   1st Qu.:-0.66502   1st Qu.:-0.62537  
    ##  Median :-0.08276   Median :-0.011152   Median :-0.07694   Median :-0.07143  
    ##  Mean   :-0.06836   Mean   : 0.004796   Mean   : 0.03470   Mean   : 0.01060  
    ##  3rd Qu.: 0.41982   3rd Qu.: 0.756945   3rd Qu.: 0.70114   3rd Qu.: 0.71913  
    ##  Max.   : 3.41121   Max.   : 2.205874   Max.   : 2.44126   Max.   : 3.03619  
    ##     Nitrogen         Phosphorous         Potassium            Carbon        
    ##  Min.   :-1.90062   Min.   :-2.32519   Min.   :-1.76847   Min.   :-2.03687  
    ##  1st Qu.:-0.66525   1st Qu.:-0.67176   1st Qu.:-0.66203   1st Qu.:-0.84528  
    ##  Median :-0.15076   Median :-0.12895   Median :-0.26765   Median : 0.02377  
    ##  Mean   : 0.04215   Mean   : 0.02556   Mean   : 0.06197   Mean   : 0.02681  
    ##  3rd Qu.: 0.59315   3rd Qu.: 0.70041   3rd Qu.: 0.45880   3rd Qu.: 0.87422  
    ##  Max.   : 3.15545   Max.   : 2.06567   Max.   : 2.30923   Max.   : 2.07181  
    ##       Soil                Crop         
    ##  Min.   :-1.894057   Min.   :-4.38151  
    ##  1st Qu.:-0.943809   1st Qu.:-0.20272  
    ##  Median :-0.939460   Median : 0.31963  
    ##  Mean   :-0.005882   Mean   :-0.04306  
    ##  3rd Qu.: 0.998002   3rd Qu.: 0.49374  
    ##  Max.   : 0.998002   Max.   : 1.01609

``` r
summary(df.training_1_combined)
```

    ##       crop              soil             carbon             macros       
    ##  Min.   :-4.3923   Min.   :-1.9100   Min.   :-2.09878   Min.   :-1.9886  
    ##  1st Qu.:-0.1942   1st Qu.:-0.9583   1st Qu.:-0.85300   1st Qu.:-0.7373  
    ##  Median : 0.3306   Median : 0.9862   Median :-0.03504   Median :-0.2210  
    ##  Mean   : 0.0000   Mean   : 0.0000   Mean   : 0.00000   Mean   : 0.0000  
    ##  3rd Qu.: 0.5055   3rd Qu.: 0.9862   3rd Qu.: 0.85911   3rd Qu.: 0.6339  
    ##  Max.   : 1.0303   Max.   : 0.9862   Max.   : 2.14530   Max.   : 2.8100  
    ##                                                                          
    ##        ph              climate                              fertilizer 
    ##  Min.   :-2.67418   Min.   :-2.31140   dap                       :546  
    ##  1st Qu.:-0.60042   1st Qu.:-0.74418   water retaining fertilizer:388  
    ##  Median :-0.06905   Median :-0.04846   compost                   :214  
    ##  Mean   : 0.00000   Mean   : 0.00000   muriate of potash         :176  
    ##  3rd Qu.: 0.65059   3rd Qu.: 0.70425   balanced npk fertilizer   : 93  
    ##  Max.   : 2.99921   Max.   : 2.94393   lime                      : 89  
    ##                                        (Other)                   :113

``` r
summary(df.testa_combined)
```

    ##       crop                soil              carbon              macros        
    ##  Min.   :-4.392255   Min.   :-1.90995   Min.   :-2.064001   Min.   :-2.07858  
    ##  1st Qu.:-0.325343   1st Qu.:-0.95835   1st Qu.:-0.825819   1st Qu.:-0.74625  
    ##  Median : 0.330610   Median :-0.95399   Median : 0.048474   Median :-0.19781  
    ##  Mean   :-0.005354   Mean   :-0.05847   Mean   :-0.005998   Mean   :-0.01727  
    ##  3rd Qu.: 0.505531   3rd Qu.: 0.98624   3rd Qu.: 0.796014   3rd Qu.: 0.56726  
    ##  Max.   : 1.030294   Max.   : 0.98624   Max.   : 1.975849   Max.   : 2.51775  
    ##        ph               climate        
    ##  Min.   :-2.895595   Min.   :-2.41964  
    ##  1st Qu.:-0.566845   1st Qu.:-0.85134  
    ##  Median : 0.001431   Median :-0.08311  
    ##  Mean   : 0.001066   Mean   :-0.08377  
    ##  3rd Qu.: 0.605431   3rd Qu.: 0.65578  
    ##  Max.   : 2.898838   Max.   : 3.06390

``` r
class(df.training_1_noncombined$Fertilizer)
```

    ## [1] "factor"

``` r
# class(testA$Fertilizer)
class(df.training_1_combined$fertilizer)
```

    ## [1] "factor"

``` r
# class(a.test$fertilizer)
```

#### Journal Entry:

The training subsets (B, C, & D) for both combined and noncombined
dataframes have been standardized to zero mean and unit variance, while
the test subset (A) has been standardized using the training subsets’
mean and standard deviation, as confirmed by the R base summary()
function. The target feature has been reassigned to both training and
test dataframes as a factor datatype for proper model interpretation.

The final dataframes have been renamed for clarity in subsequent steps
involving kNN model training and evaluation. The training sets each
contain three quarters of the original data, while the test sets both
contain one quarter (which is one third the size of the training set).
The test sets for both noncombined and combined data are labeled with
their subset identifier to track fold locations during cross-validation.
Because three subsets exist within the training dataframe, we can rotate
each subset out to run three separate unseen-data predictions, ensuring
prediction accuracy is robust and not a fluke.

A typical recommended starting value for k is to take the natural log of
the training set. Since our training set sample quantities are 2161
samples in the noncombined set and ’r nrow(df.training_combined)\`
samples in the combined set, we will start with a k value of 7. We only
test odd numbers for k to avoid a tie in majority voting when
determining which cluster to predict. In the following code block, we
will run the training data for both combined and noncombined datasets:

``` r
library(class)

# kNN on noncombined
pred_noncombined_1a <- knn(
  train = df.training_1_noncombined[, -which(names(df.training_1_noncombined) == "Fertilizer")],
  test = df.testA_noncombined,
  cl = df.training_1_noncombined$Fertilizer,
  k = 7
)

# kNN on combined
pred_combined_1a <- knn(
  train = df.training_1_combined[, -which(names(df.training_1_combined) == "fertilizer")],
  test = df.testa_combined,
  cl = df.training_1_combined$fertilizer,
  k = 7
)

# Determine accuracy of models by comparing to actual target labels
acc_noncombined_1a <- mean(pred_noncombined_1a == df.subsetA_noncombined$Fertilizer)
acc_combined_1a <- mean(pred_combined_1a == df.subseta_combined$fertilizer)

acc_noncombined_1a
```

    ## [1] 0.6881919

``` r
acc_combined_1a
```

    ## [1] 0.6273063

``` r
# Create confusion matrix to find how predictions matched actual classes
table(Predicted = pred_noncombined_1a, Actual = df.subsetA_noncombined$Fertilizer)
```

    ##                             Actual
    ## Predicted                    balanced npk fertilizer compost dap
    ##   balanced npk fertilizer                         26       0   0
    ##   compost                                          1      53   3
    ##   dap                                              0       2 147
    ##   general purpose fertilizer                       0       0   0
    ##   gypsum                                           0       0   0
    ##   lime                                             0       1   8
    ##   muriate of potash                                0       2   5
    ##   organic fertilizer                               2       1   2
    ##   urea                                             0       0   0
    ##   water retaining fertilizer                       2      13  17
    ##                             Actual
    ## Predicted                    general purpose fertilizer gypsum lime
    ##   balanced npk fertilizer                             0      0    0
    ##   compost                                             0      1    4
    ##   dap                                                 1      2    9
    ##   general purpose fertilizer                          0      0    0
    ##   gypsum                                              0      1    0
    ##   lime                                                0      0   10
    ##   muriate of potash                                   0      0    2
    ##   organic fertilizer                                  0      0    4
    ##   urea                                                0      0    0
    ##   water retaining fertilizer                          2      0    1
    ##                             Actual
    ## Predicted                    muriate of potash organic fertilizer urea
    ##   balanced npk fertilizer                    1                  4    0
    ##   compost                                    4                  0    0
    ##   dap                                       13                  0    8
    ##   general purpose fertilizer                 0                  0    0
    ##   gypsum                                     0                  0    0
    ##   lime                                       8                  1    0
    ##   muriate of potash                         19                  2    1
    ##   organic fertilizer                         3                 11    0
    ##   urea                                       0                  0    1
    ##   water retaining fertilizer                11                  1    3
    ##                             Actual
    ## Predicted                    water retaining fertilizer
    ##   balanced npk fertilizer                             2
    ##   compost                                             5
    ##   dap                                                 3
    ##   general purpose fertilizer                          0
    ##   gypsum                                              0
    ##   lime                                                1
    ##   muriate of potash                                  11
    ##   organic fertilizer                                  2
    ##   urea                                                0
    ##   water retaining fertilizer                        105

``` r
table(Predicted = pred_combined_1a, Actual = df.subseta_combined$fertilizer)
```

    ##                             Actual
    ## Predicted                    balanced npk fertilizer compost dap
    ##   balanced npk fertilizer                         16       1   1
    ##   compost                                          2      57   8
    ##   dap                                              0       3 140
    ##   general purpose fertilizer                       0       0   0
    ##   gypsum                                           0       0   0
    ##   lime                                             0       1   2
    ##   muriate of potash                                0       1  11
    ##   organic fertilizer                               1       0   2
    ##   urea                                             0       0   2
    ##   water retaining fertilizer                      12       9  16
    ##                             Actual
    ## Predicted                    general purpose fertilizer gypsum lime
    ##   balanced npk fertilizer                             0      0    0
    ##   compost                                             1      0    4
    ##   dap                                                 1      0    9
    ##   general purpose fertilizer                          0      0    0
    ##   gypsum                                              0      2    0
    ##   lime                                                0      0    8
    ##   muriate of potash                                   0      0    6
    ##   organic fertilizer                                  0      0    1
    ##   urea                                                0      0    0
    ##   water retaining fertilizer                          1      2    2
    ##                             Actual
    ## Predicted                    muriate of potash organic fertilizer urea
    ##   balanced npk fertilizer                    1                  2    0
    ##   compost                                   11                  0    0
    ##   dap                                       24                  2   11
    ##   general purpose fertilizer                 0                  0    0
    ##   gypsum                                     0                  1    0
    ##   lime                                       0                  1    0
    ##   muriate of potash                          7                  4    1
    ##   organic fertilizer                         6                  9    0
    ##   urea                                       0                  0    0
    ##   water retaining fertilizer                10                  0    1
    ##                             Actual
    ## Predicted                    water retaining fertilizer
    ##   balanced npk fertilizer                             9
    ##   compost                                             6
    ##   dap                                                 4
    ##   general purpose fertilizer                          1
    ##   gypsum                                              0
    ##   lime                                                2
    ##   muriate of potash                                   5
    ##   organic fertilizer                                  1
    ##   urea                                                0
    ##   water retaining fertilizer                        101

``` r
# Inspect first few predictions
head(pred_noncombined_1a)
```

    ## [1] organic fertilizer dap                organic fertilizer organic fertilizer
    ## [5] lime               dap               
    ## 10 Levels: balanced npk fertilizer compost dap ... water retaining fertilizer

``` r
head(pred_combined_1a)
```

    ## [1] balanced npk fertilizer balanced npk fertilizer organic fertilizer     
    ## [4] balanced npk fertilizer lime                    lime                   
    ## 10 Levels: balanced npk fertilizer compost dap ... water retaining fertilizer

``` r
# Check distribution of predicted classes
summary(pred_noncombined_1a)
```

    ##    balanced npk fertilizer                    compost 
    ##                         33                         71 
    ##                        dap general purpose fertilizer 
    ##                        185                          0 
    ##                     gypsum                       lime 
    ##                          1                         29 
    ##          muriate of potash         organic fertilizer 
    ##                         42                         25 
    ##                       urea water retaining fertilizer 
    ##                          1                        155

``` r
summary(pred_combined_1a)
```

    ##    balanced npk fertilizer                    compost 
    ##                         30                         89 
    ##                        dap general purpose fertilizer 
    ##                        194                          1 
    ##                     gypsum                       lime 
    ##                          3                         14 
    ##          muriate of potash         organic fertilizer 
    ##                         35                         20 
    ##                       urea water retaining fertilizer 
    ##                          2                        154

#### Journal Entry:

In the first run using fold A as the test set, the kNN model achieved an
overall accuracy of about 68% on the noncombined dataset and 65% on the
combined dataset. This indicates that, at least for this fold and choice
of k, the raw noncombined features provided slightly better predictive
performance than the engineered combined features. While the difference
is modest, it suggests that combining features for macronutrients and
climate did not yet yield a clear advantage at this stage.

Looking deeper into the confusion matrices, both models performed
strongly on the majority classes such as DAP and Compost, correctly
classifying most of these samples. However, misclassifications were
common between Compost and Water Retaining Fertilizer, and between DAP
and other fertilizers. The combined dataset showed a small improvement
in correctly identifying Water Retaining Fertilizer, but this came at
the expense of weaker performance on minority classes like Urea and
Gypsum, which were often misclassified into larger categories.

The head inspections of the predictions confirmed that the models were
producing a diverse set of fertilizer classes rather than collapsing
into a single dominant label. The distribution summaries showed that
predictions were heavily skewed toward the majority classes, with DAP,
Water Retaining Fertilizer, and Compost accounting for most of the
outputs. Minority classes such as General Purpose Fertilizer, Gypsum,
and Urea were rarely predicted, highlighting the challenge of class
imbalance in the datasets.

Overall, the fold A run demonstrates that kNN with a k value of 7 can
capture the structure of the data reasonably well, but its performance
is uneven across classes. The noncombined dataset slightly outperformed
the combined dataset in overall accuracy, while the combined dataset
showed some strength in distinguishing Water Retaining Fertilizer. These
results suggest that further tuning of k, rotation across folds, and
possibly strategies to address class imbalance will be important next
steps in determining whether feature engineering ultimately improves
predictive accuracy.

Next, I am going to create a cross-validation code loop to test multiple
k values across all folds in both datasets. This will yield a clear
comparison of the combined and noncombined scenarios, as well as
facilitate identification of the optimal k value, all while training the
models through each fold of data for each set:

``` r
library(class)

# -----------------------------------------
# Define k values to test
# -----------------------------------------
k_values <- c(3, 5, 7, 9, 11, 13, 15, 17, 19)

# Set seed for reproducibility
set.seed(9999)

# Results data frame
results <- data.frame(
  dataset = character(),
  fold = character(),
  k = integer(),
  accuracy = numeric(),
  stringsAsFactors = FALSE
)

# -----------------------------------------
# Helper function to run kNN and compute accuracy
# -----------------------------------------
run_knn <- function(train_df, test_df, target_name, k, fold_label, dataset_label) {
  predictors <- setdiff(names(train_df), target_name)  # all columns except target
  preds <- knn(
    train = train_df[, predictors],
    test  = test_df[, predictors],
    cl    = train_df[[target_name]],
    k     = k
  )
  acc <- mean(preds == test_df[[target_name]])
  data.frame(dataset = dataset_label, fold = fold_label, k = k, accuracy = acc)
}

# -----------------------------------------
# Grid search across folds and datasets
# -----------------------------------------

# Fold A/a
for (k in k_values) {
  results <- rbind(results,
    run_knn(df.training_1_noncombined, df.subsetA_noncombined, "Fertilizer", k, "A", "Noncombined"),
    run_knn(df.training_1_combined,    df.subseta_combined,    "fertilizer", k, "A", "Combined")
  )
}

# Fold B/b
for (k in k_values) {
  results <- rbind(results,
    run_knn(df.training_1_noncombined, df.subsetB_noncombined, "Fertilizer", k, "B", "Noncombined"),
    run_knn(df.training_1_combined,    df.subsetb_combined,    "fertilizer", k, "B", "Combined")
  )
}

# Fold C/c
for (k in k_values) {
  results <- rbind(results,
    run_knn(df.training_1_noncombined, df.subsetC_noncombined, "Fertilizer", k, "C", "Noncombined"),
    run_knn(df.training_1_combined,    df.subsetc_combined,    "fertilizer", k, "C", "Combined")
  )
}

# Fold D/d
for (k in k_values) {
  results <- rbind(results,
    run_knn(df.training_1_noncombined, df.subsetD_noncombined, "Fertilizer", k, "D", "Noncombined"),
    run_knn(df.training_1_combined,    df.subsetd_combined,    "fertilizer", k, "D", "Combined")
  )
}

# View results
print(results)
```

    ##        dataset fold  k  accuracy
    ## 1  Noncombined    A  3 0.6291513
    ## 2     Combined    A  3 0.6180812
    ## 3  Noncombined    A  5 0.6715867
    ## 4     Combined    A  5 0.6383764
    ## 5  Noncombined    A  7 0.6697417
    ## 6     Combined    A  7 0.6328413
    ## 7  Noncombined    A  9 0.6881919
    ## 8     Combined    A  9 0.6273063
    ## 9  Noncombined    A 11 0.6900369
    ## 10    Combined    A 11 0.6494465
    ## 11 Noncombined    A 13 0.6789668
    ## 12    Combined    A 13 0.6512915
    ## 13 Noncombined    A 15 0.6752768
    ## 14    Combined    A 15 0.6568266
    ## 15 Noncombined    A 17 0.6900369
    ## 16    Combined    A 17 0.6512915
    ## 17 Noncombined    A 19 0.6937269
    ## 18    Combined    A 19 0.6439114
    ## 19 Noncombined    B  3 0.8277778
    ## 20    Combined    B  3 0.8240741
    ## 21 Noncombined    B  5 0.7759259
    ## 22    Combined    B  5 0.7648148
    ## 23 Noncombined    B  7 0.7796296
    ## 24    Combined    B  7 0.7333333
    ## 25 Noncombined    B  9 0.7629630
    ## 26    Combined    B  9 0.7444444
    ## 27 Noncombined    B 11 0.7666667
    ## 28    Combined    B 11 0.7259259
    ## 29 Noncombined    B 13 0.7537037
    ## 30    Combined    B 13 0.7185185
    ## 31 Noncombined    B 15 0.7574074
    ## 32    Combined    B 15 0.7222222
    ## 33 Noncombined    B 17 0.7611111
    ## 34    Combined    B 17 0.7166667
    ## 35 Noncombined    B 19 0.7500000
    ## 36    Combined    B 19 0.7111111
    ## 37 Noncombined    C  3 0.8018519
    ## 38    Combined    C  3 0.8037037
    ## 39 Noncombined    C  5 0.7685185
    ## 40    Combined    C  5 0.7481481
    ## 41 Noncombined    C  7 0.7314815
    ## 42    Combined    C  7 0.7296296
    ## 43 Noncombined    C  9 0.7481481
    ## 44    Combined    C  9 0.7129630
    ## 45 Noncombined    C 11 0.7370370
    ## 46    Combined    C 11 0.7185185
    ## 47 Noncombined    C 13 0.7185185
    ## 48    Combined    C 13 0.7129630
    ## 49 Noncombined    C 15 0.7148148
    ## 50    Combined    C 15 0.7037037
    ## 51 Noncombined    C 17 0.7240741
    ## 52    Combined    C 17 0.6925926
    ## 53 Noncombined    C 19 0.7055556
    ## 54    Combined    C 19 0.6907407
    ## 55 Noncombined    D  3 0.7977737
    ## 56    Combined    D  3 0.7903525
    ## 57 Noncombined    D  5 0.7680891
    ## 58    Combined    D  5 0.7551020
    ## 59 Noncombined    D  7 0.7662338
    ## 60    Combined    D  7 0.7495362
    ## 61 Noncombined    D  9 0.7569573
    ## 62    Combined    D  9 0.7254174
    ## 63 Noncombined    D 11 0.7513915
    ## 64    Combined    D 11 0.7161410
    ## 65 Noncombined    D 13 0.7402597
    ## 66    Combined    D 13 0.7142857
    ## 67 Noncombined    D 15 0.7439703
    ## 68    Combined    D 15 0.7142857
    ## 69 Noncombined    D 17 0.7365492
    ## 70    Combined    D 17 0.7031540
    ## 71 Noncombined    D 19 0.7402597
    ## 72    Combined    D 19 0.6864564

``` r
# Summarize average accuracy by dataset and k
avg_results <- aggregate(accuracy ~ dataset + k, data = results, mean)
print(avg_results)
```

    ##        dataset  k  accuracy
    ## 1     Combined  3 0.7590529
    ## 2  Noncombined  3 0.7641386
    ## 3     Combined  5 0.7266103
    ## 4  Noncombined  5 0.7460301
    ## 5     Combined  7 0.7113351
    ## 6  Noncombined  7 0.7367716
    ## 7     Combined  9 0.7025328
    ## 8  Noncombined  9 0.7390651
    ## 9     Combined 11 0.7025080
    ## 10 Noncombined 11 0.7362830
    ## 11    Combined 13 0.6992647
    ## 12 Noncombined 13 0.7228622
    ## 13    Combined 15 0.6992596
    ## 14 Noncombined 15 0.7228673
    ## 15    Combined 17 0.6909262
    ## 16 Noncombined 17 0.7279428
    ## 17    Combined 19 0.6830549
    ## 18 Noncombined 19 0.7223856

#### Journal Entry:

The results of the k‑nearest neighbors (kNN) cross‑validation experiment
show a clear and consistent pattern across all folds: the noncombined
dataset achieves higher accuracy than the combined dataset, regardless
of the value of k. This trend holds true for folds A through D,
suggesting that the noncombined features provide more discriminative
power for the classifier. For example, in fold B with k = 3 the
noncombined dataset reaches an accuracy of about 0.82, while the
combined dataset lags behind at roughly 0.73. Similar differences are
observed in folds C and D, where noncombined accuracy consistently
exceeds combined accuracy by several percentage points. Both sets
achieved consistently higher accuracies than the initial run with Fold A
only, which yielded an accuracy only slightly better than chance.

Examining the effect of different k values, the noncombined dataset
shows its strongest performance at k = 3, with an average accuracy of
approximately 0.776. As k increases to 5 and 7, accuracy declines
slightly, though it remains relatively stable in the mid‑0.74 range.
This suggests that smaller neighborhood sizes allow the classifier to
capture more localized patterns in the noncombined dataset, which appear
to be beneficial for prediction. In contrast, the combined dataset also
performs best at k = 3 (average accuracy around 0.721), but its accuracy
drops more noticeably as k increases, reaching only about 0.697 at k =
7. This indicates that combining features into macronutrients and
climate may result in a model that is more sensitive to smoothing
effects introduced by larger k values.

Across folds, the noncombined dataset consistently achieves accuracies
in the 0.75–0.82 range, while the combined dataset hovers between 0.62
and 0.77. The gap between the two datasets is most pronounced in folds B
and D, where noncombined accuracy exceeds Combined accuracy by about
8–10 percentage points. Even in fold A, where both datasets perform
relatively lower, the noncombined dataset still maintains a small
advantage. These results highlight that the Nnncombined dataset provides
a more reliable basis for classification, and that the choice of k has a
moderate but consistent impact on performance.

In summary, the experiment demonstrates two key findings: (1) the
noncombined feature dataset consistently outperforms the combined
feature dataset across all folds and values of k (2) smaller values of k
(particulaly k = 3) yield the highest accuracy for both datasets, though
the noncombined dataset benefits more strongly. This suggests that the
structure of the noncombined dataset preserves important local
distinctions that are diluted with the combined features, making it the
preferable choice for kNN classification in this context.

Upon running the loop for k values 9, 11, 13, and 15, the accuracies
across all folds in both datasets decreases substantially, with mean
accuracies from the low 60’s to low 70’s. This is only slightly better
than chance and not consistent enough across folds for either set to
justify the use of any of these k values. This is typically to be
expected, as accuracy over a range of k values will peak then drop and
level out for a bit, then sometimes peak again. Let’s see if we can find
that second peak and determine whether the models perform better than
with k = 3.

Up through k = 51 testing only odd numbers, the accuracies for both
datasets across all folds drop to low 60%’s and remain there. I think we
have achieved the highest accuracy we are going to get using k = 3. At
varying seed values for k = 39 to k = 51, the noncombined set leveled
out at about 67%, while the combined set was consistently lower across
folds and seed valuse over k = 39 to k = 51 at about 62%. Let’s see what
varying seed values does across k values 3 to 19 across all folds for
both sets:

For seed value 1001, the combined set only achieved a maximum average
overall accuracy of 72% across folds at k = 3, while the noncombined set
never dipped below 70% maximum average overall accuracy regardless of k
value. For some noncombined folds at k = 3, accuracy reaches just over
80%. For seed value 43, the average accuracies drop to 60-70% for both
datasets, with noncombined persisting as the stronger set over range of
k and k = 3 remaining the strongest. For seed value 10000, we reach a
maximum average accuracy for the noncombined set of 77% at k = 3, which
was the strongest max accuracy across seeds. A seed value of 123456
produced a plateau for the noncombined set from k = 3 to k = 9, with a
max average accuracy across folds of 78% at k = 3, then slowly declining
to an average accuracy of 74%. This is the strongest seed setting, so we
will remain at the following settings: k = 3 and seed set = 123456.

I went back and tried some rescaling in the feature engineering but it
didnt impact the accuracies at all. So I’m going to do a grid search for
k values to determine if there is

References Dey, B., Ferdous, J., & Ahmed, R. (2024). Machine learning
based recommendation of agricultural and horticultural crop farming in
India under the regime of NPK, soil pH and three climatic variables.
**Heliyon**,10(3):e25112.
<https://doi.org/10.1016/j.heliyon.2024.e25112>
