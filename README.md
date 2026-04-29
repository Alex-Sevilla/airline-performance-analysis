# Airline Performance Analysis

## Overview 

This project analyzes airline performance data to indetfy patterns in flight pricing, delays, and onboard services. The goal is to understand how different factors influence ticket prices and passenger experience.

---

## Objective

The goal of this project is to explore relationships between flight prices, delays, and flight characteristics such as duration, onboard services, and flight timing (weekday vs weekend, redeye vs non-redeye).

---

## Dataset

* Source: Airline dataset '/data/raw/flight.csv'
* Features include:
    * Ticket prices (coach & first class)
    * Flight duration
    * Delay times
    * Onboard services (WiFi, meals, entertainment)
    * Flight type (redeye, weekend)

---

## Key Questions

* How are coach ticket prices distributed?
* Is there a relationship between coach and first-class prices?
* How are flight delays distributed?
* Do onboard services impact ticket prices?
* Are there differences between redeye and non-redeye flights?

---

## Key Visualizations

1. *Price Distribution* 

    Distribution of coach ticket prices showing high variability.
    ![Coach Price distribution](images/coach_price_distribution.png)

2. *Delay Distribution*
    
    Flight delays are right-sekewed, with most flights experiencing small delays.
    ![Delay distribution](images/delay_distribution.png)

3. *Coach vs First Class Prices*

    Strong positive relationship between coach and first-class ticket prices.
    ![Coach vs First Class](images/coach_vs_firstclass_price.png)

4. *Onboard Services impact*

    Flights with additional services show differences in pricing.
    ![Price per onboard service](images/onboard_services_vs_coach.png)

5. *Redeye vs Non-redeye*

    Pricing variation depending on flight timing.
    ![Redeye or not impact](images/redeye_vs_no_redeye_coach.png)

---

## Insights

* Ticket prices show high variability, indicating multiple influencing factors.
* Flight delays are mostly small, witha few extreme cases.
* Coach and first-class prices are strongly correlated.
* Onboard services may influence ticket pricing.
* Redeye flights show different pricing behavior compared to regular flights.

---

## Conclusion

Airline pricing is influenced by a combination of factors, including service offerings and ticket class relationships. While delays and passenger distribution show independent patterns, pricing structures remain consistent across different flight types with some variation in specific conditions such as redeye flights.

---

## Tools & Technologies

* Python, 
* Pandas,
* Matplotlib/ Seaborn,
* Jupyter Notebook

---

## Poject Structure

    airline-performance-analysis/
    ├── data/
    |   └── raw/
    |
    ├── notebooks/
    |   └── Airline-analysis.ipynb
    |
    ├── images/
    |   ├── coach_price_distribution.png
    |   ├── coach_vs_first-class_price.png
    |   ├── delay_distribution.pngx
    |   └── ...
    |
    ├── README.md
    ├── requirements.txt
    └── .gitignore

---

## How to Run

1. Clone the repository
2. Open the notebook in Jupyter
3. Run all cells

---

## Author

_Alex Sevilla_