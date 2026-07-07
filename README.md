<div align="center">

# ✈️ Airline Passenger Satisfaction Analysis

### Exploratory analysis of passenger experience, delays, cabin class, and satisfaction drivers using Python

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

</div>

---

# 📖 Project Overview

This project presents a complete exploratory analysis of a realistic synthetic airline passenger satisfaction dataset.

The goal was to study satisfaction patterns across cabin class, travel purpose, airline, and delays, then identify the main dissatisfaction drivers and provide practical recommendations.

---

# 🎯 Business Problem

**Why is dissatisfaction concentrated among economy-class passengers, and which operational and service factors should airlines prioritize to improve passenger satisfaction?**

---

# 📈 Project Statistics

📄 Raw Records: 50,200

🧹 Cleaned Records: 50,000

🗑 Duplicate Rows Removed: 200

⚠️ Missing Cells in Raw Data: 6,528

✅ Overall Satisfaction Rate: 73.11%

✈️ Economy Satisfaction Rate: 63.59%

💺 Business Satisfaction Rate: 91.05%

👑 First Class Satisfaction Rate: 95.93%

⏱ Average Total Delay Minutes: 37.47

💰 Average Ticket Price: $675.61

📅 Years Covered: 2019–2023

🏢 Airlines: 6

🪑 Cabin Classes: 4

🎯 Travel Purposes: 4

---

# 🔄 Analysis Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Problem Identification
6. Root Cause Analysis
7. Recommendations
8. Report Generation

---

# 📂 Dataset

This project uses a realistic synthetic airline passenger satisfaction dataset designed to simulate real passenger experience drivers such as delays, cabin class, service ratings, value for money, and travel purpose.

### Key Variables

- FlightDate
- Airline
- DepartureAirport
- ArrivalAirport
- FlightDistance
- FlightDurationHours
- CabinClass
- TicketPrice
- LoyaltyStatus
- Age
- Gender
- TravelPurpose
- CheckinRating
- BoardingRating
- SeatComfort
- FoodAndBeverage
- WiFiService
- Entertainment
- CabinCleanliness
- BaggageHandling
- DepartureDelayMinutes
- ArrivalDelayMinutes
- ValueForMoney
- Satisfaction

The CSV is included in the **data/** folder so the analysis is fully reproducible.

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- HTML
- Microsoft Word
- Git
- GitHub

---

# 📁 Project Structure

```text
airline-passenger-satisfaction-analysis
│
├── data
├── images
├── notebooks
├── reports
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📓 Analysis Notebook

➡️ **[Open the Jupyter Notebook](notebooks/Airline_Passenger_Satisfaction_Analysis.ipynb)**

---

# 📊 Visualizations

## Passenger Satisfaction Distribution

![Satisfaction Distribution](images/satisfaction_distribution.png)

## Satisfaction Rate by Cabin Class

![Satisfaction by Cabin Class](images/satisfaction_by_class.png)

## Satisfaction Rate by Travel Purpose

![Satisfaction by Purpose](images/satisfaction_by_purpose.png)

## Total Delay Minutes by Satisfaction

![Delay by Satisfaction](images/delay_by_satisfaction.png)

## Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

## Average Service Ratings by Cabin Class

![Service Ratings by Cabin Class](images/service_ratings_by_class.png)

## Passenger Volume by Year

![Yearly Passenger Trend](images/yearly_passenger_trend.png)

## Satisfaction Rate by Airline

![Satisfaction by Airline](images/satisfaction_by_airline.png)

---

# 🔍 Key Findings

- Overall satisfaction rate is **73.11%**.
- Economy class has the lowest satisfaction rate at **63.59%**.
- First class has the highest satisfaction rate at **95.93%**.
- Dissatisfied passengers experience an average total delay of **55.99 minutes**, compared with **30.67 minutes** for satisfied passengers.
- Seat comfort, food and beverage, and value for money are the strongest positive service-related satisfaction drivers.
- Departure and arrival delays are the strongest negative satisfaction drivers.

---

# 🚨 Problem Identified

The analysis revealed that dissatisfaction is concentrated among economy-class passengers and is strongly associated with long delays and weaker service ratings.

This suggests that airlines need to improve both operational punctuality and the economy-class passenger experience.

---

# 🔎 Root Cause Analysis

- Economy passengers receive the lowest service ratings and the lowest satisfaction scores.
- Long delays are much more common among dissatisfied passengers.
- Value-for-money ratings are noticeably weaker for dissatisfied travelers.
- Service experience variables such as seat comfort and food quality are strongly linked to satisfaction.

---

# 💡 Recommendations

- Reduce departure and arrival delays through stronger operational planning.
- Improve economy-class seat comfort and onboard service.
- Use value-for-money improvements to strengthen leisure traveler satisfaction.
- Monitor service ratings and delays by cabin class monthly.
- Focus on early intervention for routes and airlines with repeated low ratings.

---

# ✅ Conclusion

This project shows that airline satisfaction is not evenly distributed across passengers. The strongest dissatisfaction is concentrated in economy class and is closely linked to delays and weaker service experiences.

Targeted improvements in punctuality, cabin comfort, and perceived value can significantly improve passenger satisfaction.

---

# 📄 Reports

- 📓 Jupyter Notebook
- 🌐 HTML Report
- 📄 Microsoft Word Report
- 📈 Charts and visualizations

---

# 👨‍💻 Author

**Princetova Toby-Diala**

If you found this project useful, feel free to ⭐ the repository.
