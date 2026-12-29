# 🛒 Flipkart Laptop Data Collection, Cleaning & Exploratory Data Analysis

A real-time data analytics project that demonstrates the complete data analysis workflow—from collecting live data through web scraping to performing data cleaning, exploratory data analysis (EDA), and deriving meaningful insights.

This project uses Python to scrape laptop listings from Flipkart, preprocess the raw data, and analyze trends related to laptop pricing, brands, specifications, ratings, and customer preferences.

---

## 📌 Project Overview

The objective of this project is to build an end-to-end data analytics pipeline using real-time data collected from Flipkart.

The project covers:

- Web Scraping using Requests and BeautifulSoup
- Data Collection from a live e-commerce website
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization
- Business Insights

Unlike static datasets, this project works with dynamically collected real-world data, making it closer to real industry data analysis workflows.

---

## 🚀 Project Highlights

- Scraped **480+ laptop listings** from Flipkart
- Extracted **15+ product attributes**
- Built a reusable web scraper using Python
- Cleaned and transformed raw scraped data
- Performed comprehensive Exploratory Data Analysis
- Generated meaningful business insights using visualizations
- Organized the project following a real-world data analytics workflow

---

## 📊 Features Collected

The scraper extracts the following information for every laptop:

- Brand
- Product Name
- Current Price
- Original Price
- Discount
- Rating
- Number of Ratings
- Processor
- RAM
- Storage
- Display Size
- Operating System
- Graphics Card
- Warranty
- Product URL

---

## 🛠 Technologies Used

- Python
- Jupyter Notebook

### Python Libraries

- Requests
- BeautifulSoup (bs4)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- SciPy
- Regular Expressions (re)

---

## 📂 Project Workflow

```
Live Flipkart Website
        │
        ▼
Web Scraping
(Requests + BeautifulSoup)
        │
        ▼
Raw Dataset
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Visualizations
        │
        ▼
Business Insights
```

---

## 🧹 Data Cleaning

The following preprocessing steps were performed:

- Duplicate record handling
- Missing value analysis
- Data type conversion
- Price cleaning
- Discount cleaning
- Rating conversion
- Feature extraction
- Numeric value extraction
- Data validation

---

## 📈 Exploratory Data Analysis

The project includes multiple analyses such as:

- Brand Distribution
- Laptop Price Distribution
- Rating Analysis
- Discount Analysis
- Operating System Analysis
- RAM Distribution
- Storage Distribution
- Price vs Rating
- Brand vs Price
- RAM vs Price
- Storage vs Price
- Correlation Analysis
- Outlier Detection

---

## 📊 Key Insights

Some of the insights obtained include:

- Distribution of laptop prices across different brands
- Most popular laptop brands available on Flipkart
- Relationship between ratings and pricing
- Most common RAM and storage configurations
- Operating system trends
- Discount patterns across products
- High-value laptops with strong customer ratings

---

## 📁 Project Structure

```
Flipkart-Laptop-Analysis/
│
├── notebook/
│   └── Flipkart_Laptop_Analysis.ipynb
│
├── data/
│   ├── flipkart_laptops%.csv
│   ├── flipkart_laptops_cleaned.csv
│   └── flipkart_laptops_final.csv
│
├── README.md
│
└── requirements.txt
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/flipkart-laptop-analysis.git
```

2. Navigate to the project folder

```bash
cd flipkart-laptop-analysis
```

3. Install the required libraries

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook

```bash
jupyter notebook
```

5. Run all cells sequentially.

---

## 🎯 Learning Outcomes

This project demonstrates practical knowledge of:

- Web Scraping
- HTML Parsing
- Data Collection
- Data Cleaning
- Feature Engineering
- Exploratory Data Analysis
- Data Visualization
- Business Insight Generation
- Python Programming
- Pandas Data Manipulation
- Real-world Dataset Handling

---

## 💼 Real-World Relevance

This project simulates a real-world data analytics workflow where data is collected directly from a live e-commerce platform instead of using a pre-existing dataset.

It demonstrates the ability to gather, preprocess, analyze, and visualize real-time product data, making it relevant for Data Analyst, Business Analyst, and Python Developer portfolios.

---

## 👨‍💻 Author

** C . Jagadheesh **

BBA – Business Adiminstration

Aspiring Data Analyst | Python | SQL | Data Analytics | Excel

---

## ⭐ If you found this project useful, consider giving it a Star!
