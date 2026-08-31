# Dimensionality Reduction with PCA

## Project Overview

This project demonstrates **Dimensionality Reduction using Principal Component Analysis (PCA)** on a Sales Analysis dataset.

The dataset contains three worksheets. For this project, only the **`Sales_Data`** worksheet is used.

The main objective is to reduce the dimensionality of customer-level sales features and visualize the transformed data using two principal components.

## Objective

* Perform feature reduction using PCA.
* Transform multiple numerical features into a smaller number of principal components.
* Analyze the explained variance of the principal components.
* Visualize the reduced dataset in two dimensions.
* Demonstrate the application of PCA on real-world sales data.

## Dataset

The project uses the `Sales_Data` sheet from the Sales Analysis Excel workbook.

The original dataset contains the following columns:

* Order_ID
* Order_Date
* Customer_Name
* Customer_Segment
* Product_Name
* Category
* Sub_Category
* Region
* Quantity
* Unit_Price
* Discount
* Sales
* Profit
* Payment_Method
* Year
* Month
* Month_Number
* Quarter
* Profit_Margin

## Feature Engineering

Since the original data is transaction-level, the data is aggregated by `Customer_Name`.

The following customer-level numerical features are created:

* Total Sales
* Total Profit
* Total Quantity
* Average Discount
* Average Profit Margin
* Number of Orders
* Average Order Value

## Methodology

### 1. Data Loading

The `Sales_Data` worksheet is loaded from the Excel workbook using Pandas.

### 2. Customer-Level Aggregation

Transaction-level records are grouped by customer to create meaningful customer-level numerical features.

### 3. Feature Selection

Seven numerical features are selected for PCA:

```text
Total_Sales
Total_Profit
Total_Quantity
Average_Discount
Average_Profit_Margin
Number_of_Orders
Average_Order_Value
```

### 4. Standardization

The selected features have different numerical scales. Therefore, `StandardScaler` is used to standardize the features before applying PCA.

### 5. Principal Component Analysis

PCA is applied to transform the original seven-dimensional feature space into two principal components:

* PCA1
* PCA2

### 6. Explained Variance

The explained variance ratio is calculated to determine how much information from the original features is retained by PCA1 and PCA2.

### 7. Visualization

A two-dimensional scatter plot is created using PCA1 and PCA2 to visualize the transformed customer data.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* OpenPyXL
* Google Colab
* Jupyter Notebook
* GitHub

## Project Structure

```text
sales-dimensionality-reduction-pca/
│
├── Sales_PCA_Dimensionality_Reduction.ipynb
├── Sales_PCA_Dimensionality_Reduction.xlsx
├── README.md
└── requirements.txt
```

## Results

The project produces:

* Standardized customer-level features
* PCA1 and PCA2
* Explained variance percentages
* PCA component contribution table
* PCA two-dimensional visualization
* Final PCA output Excel file

The PCA visualization provides a two-dimensional representation of the original multidimensional customer data.

## Conclusion

Principal Component Analysis successfully reduces the dimensionality of the selected customer-level sales features while retaining the most important variation in the data.

The transformation from seven original features to two principal components makes the data easier to visualize and analyze while demonstrating the practical application of dimensionality reduction to sales data.

## How to Run

1. Open `Sales_PCA_Dimensionality_Reduction.ipynb`.
2. Open the notebook in Google Colab.
3. Upload the Sales Analysis Excel file.
4. Ensure the workbook contains the `Sales_Data` worksheet.
5. Run the notebook cells in order.
6. Review the explained variance results.
7. View the PCA visualization.
8. Download the generated PCA output file.

## Author

**Sana Kishore**

Academic Project — Dimensionality Reduction with PCA
