# Flipkart Mobile Analysis | Python & EDA

An end-to-end e-commerce analytics project that uses **web scraping, data cleaning, exploratory data analysis (EDA), and data visualization** to explore mobile phone prices, specifications, discounts, and customer engagement on Flipkart.

## Business Context

Online mobile phone listings contain a wide range of prices, technical specifications, and promotional offers. Comparing these attributes can help customers understand available options and help businesses explore product positioning and pricing patterns.

## Project Objectives

- Collect mobile phone listing data from Flipkart using Python.
- Transform unstructured HTML content into a structured dataset.
- Clean and standardize product names, prices, and numerical attributes.
- Explore brand-wise pricing, RAM, storage, battery capacity, and discounts.
- Communicate findings through visualizations.

## Tools & Technologies

| Tool / Library | Purpose |
| --- | --- |
| Python | Programming and analysis |
| Requests | Retrieving web page content |
| BeautifulSoup | Extracting data from HTML |
| Pandas | Data cleaning and analysis |
| Matplotlib | Data visualization |
| Seaborn | Visualization library imported in the notebook |
| Jupyter Notebook | Interactive development and documentation |

## Project Workflow

**Web Scraping → DataFrame Creation → Data Cleaning → Data Transformation → EDA → Visualization**

### 1. Web Scraping

Extracted product names, prices, RAM and storage specifications, camera details, battery capacity, discount percentages, and customer rating and review counts from Flipkart mobile listings.

### 2. Data Cleaning & Transformation

- Standardized product names and extracted brand names.
- Removed currency symbols and commas from price values.
- Used regular expressions to extract numerical specifications.
- Separated RAM and storage, and front and rear camera attributes.
- Converted numerical fields into appropriate data types and exported the resulting dataset to CSV.

### 3. Exploratory Data Analysis & Visualizations

| Analysis | Visualization | Purpose |
| --- | --- | --- |
| Brand-wise pricing | Bar chart | Compare average listed prices by brand |
| RAM vs. price | Scatter plot | Explore the relationship between recorded RAM values and price |
| Storage comparison | Bar chart | Compare the frequency of recorded storage values |
| Battery comparison | Bar chart | Compare battery capacity for the first 10 distinct product–battery combinations |
| Discount analysis | Bar chart | Compare average listed discount by brand |

The charts and their Python code are included in the Jupyter Notebook.

## Dataset Overview

| Metric | Value |
| --- | ---: |
| Collected records | 1,176 |
| Columns | 11 |
| Distinct product names | 20 |
| Extracted brand labels | 8 |
| Distinct rows | 31 |
| Minimum listed price | ₹989 |
| Maximum listed price | ₹74,999 |

The dataset contains 11 attributes: product name, brand, price, RAM, storage, battery, front camera, back camera, discount, total ratings, and total reviews.

## Key Observations

- The collected listings cover a broad price range, from ₹989 to ₹74,999.
- The data contains eight extracted brand labels, including Samsung, Google, Motorola, Realme, Vivo, Nokia, Lava, and Ai (the notebook's extracted label for Ai+).
- The notebook explores differences in listed prices, specifications, and discounts across products and brands.

## Data Quality & Limitations

This project is an exploratory analysis of the collected listings, rather than a representative study of the entire mobile market.

- The CSV contains 1,145 exact duplicate rows beyond their first occurrence. The current notebook does not remove these before its main analysis.
- The scraping URL does not explicitly pass a `page` query parameter, so repeated retrieval of the same listings is a likely contributor to duplication.
- RAM and storage extraction does not distinguish MB from GB in the final numerical columns. These units need to be standardized before specification comparisons can be interpreted reliably.
- Front camera, back camera, and discount fields contain missing values.
- Prices, offers, and website HTML may change over time.

## Repository Contents

| File | Description |
| --- | --- |
| [Flipkart_Mobile_Analysis.ipynb(2).ipynb](Flipkart_Mobile_Analysis.ipynb%282%29.ipynb) | Web scraping, data cleaning, analysis, and visualizations |
| [Flipkart_Mobile_Analysis.csv.csv](Flipkart_Mobile_Analysis.csv.csv) | Processed mobile listing dataset |
| README.md | Project documentation |

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries:

   ```bash
   pip install requests beautifulsoup4 pandas matplotlib seaborn notebook
   ```

3. Open the Jupyter Notebook and review the saved outputs. Running the scraping cells requires internet access and may produce different results; the notebook can export a fresh CSV. Follow the website's applicable access rules when collecting data.

## Future Improvements

- Correct the pagination logic and validate unique product records.
- Standardize RAM and storage units and improve brand extraction.
- Handle missing specifications and validate extracted product attributes.
- Analyze price segments and build an interactive analytics dashboard.

## Author

**Mohammed Ibraheem**  
Aspiring Data Analyst | Python | SQL | Power BI | Exploratory Data Analysis

---

If you find this project useful, consider giving the repository a star.
