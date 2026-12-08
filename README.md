✈️ Airline Performance Dashboard

An interactive web-based analytics dashboard built with Python, Dash, Plotly, and Pandas to explore historical U.S. airline performance, flight delays, carrier volumes, and departure patterns.

📊 Overview

This project analyzes 27,000+ historical flight records (57 features) spanning 1987–2020 across 33 reporting airlines and 52 destination states. Using real-time Dash callbacks, users can dynamically filter the dataset by Year and Flight Distance to inspect seasonal trends and carrier-level metrics across five coordinated visualizations.

✨ Features & Visualizations

The dashboard is organized into interactive sections driven by two user inputs (Input Year and Input Distance):

Monthly Average Arrival Delay (Line Chart)

Tracks the average arrival delay time (ArrDelay) across all 12 months for the selected year.

Distance Group Proportion by Month (Pie Chart)

Displays the proportional distribution of flight distance groups across months for the selected year.

Flights by Destination State (Bar Chart)

Compares the total number of flights arriving in each destination state (DestState) for the selected year.

Carrier Flight Volume (Bubble Chart)

Visualizes the number of flights operated by each reporting airline (Reporting_Airline), with bubble sizes scaled by total flight count.

Departure Time vs. Flight Distance (Scatter Plot)

Filters flights by a user-specified distance (Distance) to inspect departure time (DepTime) distributions.

🛠️ Tech Stack

Language: Python 3

Dashboard Framework: Dash (dash, dcc, html, Input, Output)

Data Visualization: Plotly (plotly.express, plotly.graph_objects)

Data Manipulation: Pandas

Environment: Jupyter Notebook

📁 Project Structure

├── airline_dashboard.ipynb   # Main Jupyter Notebook containing the Dash app & callbacks
├── clean_airline_data.csv    # Cleaned historical airline dataset (27,000 rows × 57 columns)
└── README.md                 # Project documentation


🚀 Getting Started

1. Clone the Repository

git clone https://github.com/Stavan-k/<your-repo-name>.git
cd <your-repo-name>


2. Install Dependencies

Make sure you have Python 3 installed, then install the required libraries:

pip install dash plotly pandas jupyter


3. Run the Dashboard

Ensure clean_airline_data.csv is in the same directory as the notebook.

Launch Jupyter Notebook:

jupyter notebook


Open the notebook and run all cells.

The Dash server will start locally on port 8051. Open your browser and navigate to:

http://127.0.0.1:8051/
