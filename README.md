# Flipkart Smartphone Analysis

Analysis of 627 smartphone listings (200 models) scraped from Flipkart: how phones are priced, how they are rated, and which features go with price. Built with Python (requests, BeautifulSoup, Pandas, Matplotlib, Seaborn).

**Full report:** [reports/Flipkart_Smartphone_Analysis_Final.pdf]([reports/Flipkart_Smartphone_Analysis.pdf](https://github.com/EternaTech/Flipkart_Smartphone_Analysis/blob/main/Flipkart_Smartphone_Analysis.pdf))

## Key findings

- The middle price is **₹28,999**. The average (₹44,643) is higher because a few phones cost a lot.
- **74%** of listings (465 of 627) are priced between ₹10,000 and ₹50,000. Only 16 listings are under ₹10,000.
- **Samsung** has the most listings (128, 20%). Apple and Google have no listings under ₹50,000.
- Costlier phones have higher ratings: the average goes from **4.10** (under ₹10,000) to **4.59** (above ₹1,00,000).
- Price follows **RAM** (0.88) and **storage** (0.82) closely, but not **battery size** (0.07).
- **67%** of listings have 5G in the name. It is most common between ₹20,000 and ₹30,000 (88%).

## Charts

### Price distribution
Half of all listings cost between ₹18,999 and ₹49,999. The average is higher than the middle price because a few phones cost a lot.

![Price distribution](images/01_price_distribution.png)

### Listings by price band
Most listings are priced between ₹10,000 and ₹50,000. Only 16 are under ₹10,000.

![Listings by price band](images/02_listings_by_price_band.png)

### Brands
Samsung has the most listings. Apple and Google have the highest prices.

![Brands](images/03_brands.png)

### Rating by price
The average rating rises from 4.10 to 4.59 as price goes up.

![Rating by price](images/04_rating_by_price.png)

### RAM and storage
Price rises steadily with both RAM and storage.

![RAM and storage](images/05_ram_and_storage.png)

### Battery size
Battery size does not follow price. The high "Under 5000" bar is premium Samsung and Google phones.

![Battery size](images/06_battery.png)

### 5G
5G is most common between ₹20,000 and ₹30,000.

![5G share](images/07_5g_share.png)

## Project files

| File | What it does |
|---|---|
| `scraper.py` | Collects the listings from the Flipkart search results and saves `flipkart_smartphones.csv` (984 rows) |
| `01_cleaning.ipynb` | Removes repeated rows, handles missing values, extracts RAM, storage, battery and brand, saves `flipkart_smartphones_clean.csv` |
| `02_analysis.ipynb` | Answers six business questions with charts and tables |
| `reports/` | The final report (PDF) |
| `images/` | Charts used in this README |

## How to run

```bash
pip install -r requirements.txt
python scraper.py            # creates flipkart_smartphones.csv
jupyter notebook             # run 01_cleaning.ipynb, then 02_analysis.ipynb
```

Run the notebooks in order. `02_analysis.ipynb` reads the file that `01_cleaning.ipynb` saves.

## Business questions

1. What is the overall price range?
2. Which price band has the most listings?
3. Which brands have the most listings, and what do they charge?
4. Do costlier phones get better ratings?
5. What do RAM, storage and battery cost?
6. Which phones are best rated for the money, and how common is 5G?

## Data

The data was scraped from the smartphone section of Flipkart and is **not included** in this repository. Run the scraper to collect it. Flipkart flagged the scraper as a bot at about 40 pages, so the data covers 984 rows from those pages only. The scraper waits 3 seconds between pages and stops when a page returns no products.

## Limits

- About 40 pages of search results (984 rows), so the data is not every smartphone on Flipkart or in India.
- The scraper reads Flipkart's page class names, which can change, so it may need updating.
- No sales, review counts, discounts or dates, so the analysis cannot show demand or market share.
- The 5G count reads the product name only, so it is a minimum.
- Apple does not publish RAM, so Apple RAM values are estimates by model.
- A higher rating for costlier phones shows a link, not a cause.
