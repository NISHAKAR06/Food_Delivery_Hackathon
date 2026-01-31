# Food Delivery Hackathon Analysis

This project is designed to process, merge, and analyze food delivery data from multiple sources as part of a hackathon challenge. The analysis combines data in CSV, JSON, and SQL formats to derive meaningful insights about customer behavior, restaurant performance, and revenue trends.

## Project Overview

The goal of this project is to integrate disparate data sources into a unified dataset and perform exploratory data analysis (EDA). The project involves:

1. **Data Ingestion**: Reading user data (JSON), order data (CSV), and restaurant data (SQL).
2. **Data Merging**: Combining datasets based on common identifiers (`user_id`, `restaurant_id`).
3. **Data Analysis**: Extracting key metrics such as:
   * Total revenue by city.
   * Average spend of "Gold" membership users.
   * Order volume for high-rated restaurants.
   * Quarterly revenue trends.

## Files Description

* **`Food_Delivery_Hackathon_Final.ipynb`**: The main Jupyter Notebook containing the code for data loading, processing, and analysis.
* **`dataset/` (directory)**:
  * `users.json`: specific user information including ids, names, and membership tiers.
  * `orders.csv`: details of individual food orders.
  * `restaurants.sql`: SQL script to initialize the restaurant database.
* **`final_food_delivery_dataset.csv`**: (Generated) The final merged output file used for analysis.

## Prerequisites

To run this project, you need the following Python libraries:

* `pandas`
* `sqlite3` (usually included with Python standard library)

You can install the necessary packages using pip:

```bash
pip install pandas
```

## How to Run

1. Clone the repository.
2. Ensure the dataset files are in the correct `dataset/` directory or adjust the paths in the notebook accordingly.
3. Open `Food_Delivery_Hackathon_Final.ipynb` in Jupyter Notebook or VS Code.
4. Run all cells to execute the data pipeline and view the analysis results.

## Key Insights

* **Membership Analysis**: Comparison of spending habits between different membership tiers (e.g., Gold).
* **Geographical Trends**: Revenue breakdown across different cities.
* **Time-Series Analysis**: Revenue performance tracked over quarterly periods.
