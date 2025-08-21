🚗 Uber Ride Analytics 2024

This project provides a detailed analysis of Uber ride-sharing operations for the year 2024. Using a comprehensive dataset of 148,770 rides, the project uncovers insights into booking patterns, vehicle performance, revenue distribution, cancellation behaviors, customer satisfaction, and operational trends.

⚙️ Tech Stack

Python 3.x – Data manipulation & analysis

Pandas, NumPy – Data cleaning & preprocessing

Matplotlib, Seaborn – Visualization of trends and patterns (EDA)

Power BI – Interactive dashboard (.pbix)

GIF – Demo visualization of key findings

📊 Dataset Overview

The dataset captures ride-sharing activity across multiple vehicle types, highlighting successful rides, cancellations, customer and driver behaviors, and financial metrics.

Key Statistics:

| Metric                 | Value                        |
| ---------------------- | ---------------------------- |
| Total Bookings         | 148,770 rides                |
| Success Rate           | 65.96% (93K completed rides) |
| Cancellation Rate      | 25% (37.43K cancelled rides) |
| Customer Cancellations | 19.15% (27K rides)           |
| Driver Cancellations   | 7.45% (10.5K rides)          |


| Column Name                       | Description                                                                  |
| --------------------------------- | ---------------------------------------------------------------------------- |
| Date                              | Date of the booking                                                          |
| Time                              | Time of the booking                                                          |
| Booking ID                        | Unique identifier for each ride                                              |
| Booking Status                    | Status of booking (Completed, Cancelled, etc.)                               |
| Customer ID                       | Unique identifier for customers                                              |
| Vehicle Type                      | Type of vehicle (Go Mini, Go Sedan, Auto, eBike/Bike, UberXL, Premier Sedan) |
| Pickup Location                   | Ride starting location                                                       |
| Drop Location                     | Ride destination                                                             |
| Avg VTAT                          | Average Vehicle Time at Arrival                                              |
| Avg CTAT                          | Average Customer Time at Arrival                                             |
| Cancelled Rides by Customer       | Customer-initiated cancellations                                             |
| Reason for cancelling by Customer | Explanation for customer cancellation                                        |
| Cancelled Rides by Driver         | Driver-initiated cancellations                                               |
| Driver Cancellation Reason        | Explanation for driver cancellation                                          |
| Incomplete Rides                  | Flag for incomplete rides                                                    |
| Incomplete Rides Reason           | Reason for incomplete rides                                                  |
| Booking Value                     | Total fare amount                                                            |
| Ride Distance                     | Distance covered (km)                                                        |
| Driver Ratings                    | Rating given to driver (1-5)                                                 |
| Customer Rating                   | Rating given by customer (1-5)                                               |
| Payment Method                    | UPI, Cash, Credit Card, Uber Wallet, Debit Card                              |



| Vehicle Type  | Total Bookings | Success Rate | Avg Distance | Total Distance |
| ------------- | -------------- | ------------ | ------------ | -------------- |
| Auto          | 12.88K         | 91.1%        | 25.99 km     | 602K km        |
| eBike/Bike    | 11.46K         | 91.1%        | 26.11 km     | 537K km        |
| Go Mini       | 10.34K         | 91.0%        | 25.99 km     | 482K km        |
| Go Sedan      | 9.37K          | 91.1%        | 25.98 km     | 433K km        |
| Premier Sedan | 6.28K          | 91.2%        | 25.95 km     | 292K km        |
| UberXL        | 1.53K          | 92.2%        | 25.72 km     | 72K km         |


💰 Revenue Distribution by Payment Method

UPI: ~40% of total revenue

Cash: ~25%

Credit Card: ~15%

Uber Wallet: ~12%

Debit Card: ~8%


🚫 Cancellation Patterns

Customer Cancellation Reasons:

Wrong Address: 22.5%

Driver Issues: 22.4%

Driver Not Moving: 22.2%

Change of Plans: 21.9%

App Issues: 11.0%

Driver Cancellation Reasons:

Capacity Issues: 25.0%

Customer Related Issues: 25.3%

Personal & Car Issues: 24.9%

Customer Behavior: 24.8%



⭐ Rating Analysis

Customer Ratings: 4.40–4.41 across all vehicle types

Driver Ratings: 4.23–4.24

Highest Rated Vehicle: Go Sedan (4.41 customer rating)

Most Satisfied Drivers: UberXL (4.24 rating)


📈 Key Insights

Certain vehicle types dominate the fleet and bookings.

UPI is the most popular payment method, driving the highest revenue.

Cancellations occur almost equally from customers and drivers but for different reasons.

Ratings are consistent and indicate high satisfaction overall.

Daily and vehicle-wise trends highlight operational strengths and areas for improvement.


🎨 Demo Visualization

![Demo GIF](Dasboard.gif)


📊 Dashboard

The interactive Power BI dashboard allows deeper exploration of metrics and trends:

Download Power BI Dashboard (PBIX)
![Overall Insights](overallnsights.png)

📝 How to Use

Open the Jupyter Notebook to explore step-by-step data analysis.

Note ive only used jupyter and python to explore the dataset and perform EDA,dashboard is done in powerBI.

Run the notebook to reproduce cleaning, EDA, and visualizations.

Download and open the PBIX dashboard in Power BI Desktop for interactive exploration.

Optionally, view the demo GIF for a quick summary of insights.

📂 Dataset

Source: NCR rides Dataset Uber

Local CSV:  download ncr_ride_bookings.csv from above repo.

📌 Future Improvements

Incorporate multi-year analysis for trend comparison.

Build predictive models for cancellations or ride demand forecasting.

Add geographic visualizations with map overlays.