# Economic Data Analysis and Forecasting System

Welcome to the Economic Data Analysis and Forecasting System! This is a command-line tool designed to help you analyze, forecast, and report on key economic indicators for a country. Whether you're a student, analyst, or policymaker, this tool provides a simple way to work with real economic data.

## Features
- **Analyze GDP, Inflation, Trade Balance, Exchange Rate, and PPP**
- **Trend detection and summary statistics**
- **Advanced recession prediction using multiple leading indicators**
- **Policy impact assessment and suggestions**
- **Load and save data in both JSON and CSV formats**
- **Easily add or update data points and indicators**
- **Unit tests for core analysis functions**

## Getting Started

### Requirements
- Python 3.8 or newer (Python 3.10+ recommended)

### Setup
1. Clone or download this repository to your computer.
2. Make sure you have Python installed. You can check by running:
   ```
   python --version
   ```

3. No extra packages are required; all dependencies are from the Python standard library.

### Running the Program
1. Open a terminal or command prompt in the project folder.
2. Run the main program:
   ```
   python main.py
   ```
3. When prompted, choose your data source (JSON or CSV). Example data is provided in `data.csv`.
4. Use the menu to view reports, add data, save/load, or run tests.

## Data Format
- **CSV:** See `data.csv` for the required structure. Columns: `Indicator,Period,Value`.
- **JSON:** The program will create a `economic_report.json` file automatically if you save data in JSON format.

## Main Menu Options
- Display all economic indicators
- Generate a comprehensive economic report
- Add or update data points for any indicator
- Save or load data (JSON/CSV)
- Run built-in unit tests
- Exit

## How Recession Prediction Works
The program uses GDP, inflation, exchange rate, and PPP trends to assess recession risk. It looks for negative GDP growth, high inflation, currency depreciation, and declining purchasing power to provide a nuanced risk level and policy suggestions.

## Customization
You can add new indicators or periods directly from the menu. The code is modular and easy to extend for more advanced analysis or new data sources.
