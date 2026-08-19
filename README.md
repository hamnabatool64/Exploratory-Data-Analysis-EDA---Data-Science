# Exploratory-Data-Analysis-EDA---Data-Science
# DecodeLabs Data Analytics – Project 02


This project was completed as part of my **Data Analytics Internship at DecodeLabs**.

The objective of this project was to perform **Exploratory Data Analysis (EDA)** on a cleaned dataset to uncover meaningful patterns, trends, distributions, relationships, and potential outliers.


## 🎯 Project Objective

The main objective was to analyze the dataset and transform raw transactional information into meaningful analytical insights.

The analysis focused on:

- Calculating basic statistical measures
- Understanding data distributions
- Identifying trends over time
- Detecting potential outliers
- Exploring relationships between numerical variables
- Summarizing key observations from the analysis


## 🛠️ Tools & Technologies

- **Python**
- **Pandas**
- **NumPy**
- **Matplotlib**
- **Google Colab**
- **Microsoft Excel**

## 📊 Exploratory Data Analysis

The following analyses were performed during the project:

### 1. Basic Statistics

Statistical measures were calculated for the numerical variables, including:

- Count
- Mean
- Median
- Minimum
- Maximum

The numerical variables analyzed included:

- `Quantity`
- `UnitPrice`
- `ItemsInCart`
- `TotalPrice`

These statistics were used to understand the central tendency and overall distribution of the numerical data.


### 2. Categorical Analysis

The distribution of categorical variables was analyzed to understand transaction patterns.

The analysis included:

- Product distribution
- Payment method distribution
- Order status distribution

Visualizations were created to make these distributions easier to interpret.

### 3. Distribution Analysis

Histograms were used to examine the distributions of numerical variables such as:

- `TotalPrice`
- `Quantity`

This helped identify the general spread and distribution of the data.

### 4. Correlation Analysis

Correlation analysis was performed on the numerical variables:

- `Quantity`
- `UnitPrice`
- `ItemsInCart`
- `TotalPrice`

A correlation matrix was created to explore relationships between these variables.

A scatter plot was also used to examine the relationship between **Quantity and TotalPrice**.

### 5. Trend Analysis

The `Date` column was used to analyze order activity over time.

The project examined:

- Monthly order trends
- Monthly total-price trends

Line charts were used to visualize changes in transaction activity over time.


### 6. Outlier Detection

The **Interquartile Range (IQR)** method was used to identify potential outliers in numerical variables.

Boxplots were created to visually inspect unusual values in:

- `Quantity`
- `UnitPrice`
- `ItemsInCart`
- `TotalPrice`


## 🔍 Key Insights

The analysis was used to identify:

- Differences between mean and median values
- Frequently ordered products
- Common payment methods
- Distribution of order statuses
- Changes in order activity over time
- Changes in total transaction values over time
- Relationships between numerical variables
- Potential unusually high or low observations

