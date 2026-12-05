# ☕ Cafe Sales: Data Cleaning and Analysis

A data cleaning and visualization project in Python. I took a messy dataset of 10,000 cafe transactions, cleaned it with **pandas**, and explored it with **matplotlib** to find which products drive revenue and how sales behave over time.

---

## Dataset

**Source:** [Cafe Sales – Dirty Data for Cleaning Training](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training) (Kaggle)

The data is synthetic: it was made on purpose with errors, so it can be used to practise data cleaning. It covers the year 2023.

| Column | Description |
|---|---|
| Transaction ID | Unique ID of each sale |
| Item | Product sold (Coffee, Tea, Cake, Cookie, Juice, Salad, Sandwich, Smoothie) |
| Quantity | Number of units |
| Price Per Unit | Price of one unit |
| Total Spent | Quantity × Price Per Unit |
| Payment Method | Cash, Credit Card or Digital Wallet |
| Location | In-store or Takeaway |
| Transaction Date | Date of the sale |

---

## Data Quality Problems

| Problem | Details |
|---|---|
| Placeholder values | `ERROR` and `UNKNOWN` written in place of real values in every column except Transaction ID |
| Blank cells | Empty values in every column except Transaction ID |
| Wrong data types | Number and date columns were stored as text because of the placeholders |
| Hidden missing data | Missing values counted before and after replacing placeholders: Item 333 → 969, Payment Method 2,579 → 3,178 |

Missing values after converting all placeholders to `NaN`:

| Column | Missing |
|---|---|
| Item | 969 |
| Quantity | 479 |
| Price Per Unit | 533 |
| Total Spent | 502 |
| Payment Method | 3,178 |
| Location | 3,961 |
| Transaction Date | 460 |

---

## Cleaning Process

1. **Explored the data** with `info()`, `isna().sum()` and `value_counts(dropna=False)` to find every kind of bad value.
2. **Replaced placeholders** (`ERROR`, `UNKNOWN`) with `NaN`, so all missing data could be handled the same way.
3. **Fixed data types** with `pd.to_numeric()` for the number columns and `pd.to_datetime()` for the dates.
4. **Found two business rules in the data:**
   - every item always has the same price (Coffee = 2.0, Salad = 5.0, …)
   - `Total Spent = Quantity × Price Per Unit` holds in every complete row
5. **Filled missing prices from the item**, using an item → price dictionary and `.map()`.
6. **Filled missing items from the price**, but only where the price belongs to exactly one item (1.0 Cookie, 1.5 Tea, 2.0 Coffee, 5.0 Salad). Prices 3.0 (Cake or Juice) and 4.0 (Sandwich or Smoothie) are shared, so those items were not guessed.
7. **Calculated missing numbers** with the math rule: Total = Quantity × Price, Quantity = Total ÷ Price, Price = Total ÷ Quantity. Then steps 5–6 were run again to use the newly calculated prices.
8. **Filled text columns** (Item, Payment Method, Location) with `"Unknown"`, because there were too many missing values to drop those rows.
9. **Dropped 26 rows** where two of the three number columns were missing, so the values could not be recovered.
10. **Kept 460 rows with missing dates** as `NaT`. The rest of each transaction is valid, so the rows still count in totals and are only left out of time-based charts.

### Result

| | Before | After |
|---|---|---|
| Rows | 10,000 | 9,974 |
| Missing numeric values | 1,514 | 0 |
| `ERROR` / `UNKNOWN` placeholders | Yes | None |
| Total = Quantity × Price | Could not be checked in 1,456 rows | True for every row |

**1,951 missing values were recovered** with the business rules instead of being deleted:

| Column | Values recovered |
|---|---|
| Item | 489 |
| Quantity | 456 |
| Price Per Unit | 527 |
| Total Spent | 479 |

---

## Key Insights

- **Salad earns the most money** (≈19,095), while **Coffee sells the most units** (3,904) but earns much less, because it costs 2.0 compared with Salad's 5.0. Units sold and revenue tell different stories.
- **Sales are steady through the year.** Monthly revenue stays between about 6,600 and 7,350. February is lowest, most likely because it has fewer days.
- **No day of the week stands out.** Daily totals are all between about 11,700 and 12,400.
- **Payment methods are used equally:** Cash, Credit Card and Digital Wallet each make up about 33% of the transactions where the method is known.
- **In-store and Takeaway orders are almost even**, with small differences by product.

Total revenue in the cleaned data: **89,042**.

---

## Visualizations

**Revenue by item**

![Revenue by item](images/total%20revenue%20by%20Item.png)

**Units sold vs revenue**

![Units sold vs revenue](images/units%20sold%20by%20Item.png)

**Monthly revenue in 2023**

![Monthly revenue](images/monthly%20revenue%20in%202023.png)

**Payment methods**

![Payment methods](images/payment%20methods.png)

**Revenue by day of the week**

![Revenue by day](images/revenue%20by%20day%20of%20the%20week.png)

**Amount spent per order**

![Order size](images/how%20much%20customers.png)

**In-store vs Takeaway by item**

![In-store vs Takeaway](images/orders%20by%20item.png)

---

## Tools

- Python
- pandas and NumPy for cleaning
- matplotlib for charts
- Google Colab

---

## How to Run

1. Download or clone this repository.
2. Install the libraries:
   ```bash
   pip install pandas numpy matplotlib
   ```
3. Run the notebooks in this order:
   - `notebooks/cafe.ipynb` cleans `data/raw/dirty_cafe_sales.csv` and saves `clean_data.csv`
   - `notebooks/matplotlib_cafe.ipynb` loads `clean_data.csv` and draws the charts

The notebooks were written in Google Colab. To run them there, upload the CSV file to the Colab session first. To run them locally, change the file path in `pd.read_csv()` to point to the `data/` folder, for example `../data/raw/dirty_cafe_sales.csv`.

---

## Project Structure

```
cafe-sales-analytics/
├── data/
│   ├── raw/
│   │   └── dirty_cafe_sales.csv     # original messy data
│   └── clean/
│       └── clean_data.csv           # cleaned data
├── notebooks/
│   ├── cafe.ipynb                   # data cleaning
│   └── matplotlib_cafe.ipynb        # charts and analysis
├── images/                          # saved charts
├── LICENSE
└── README.md
```

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
