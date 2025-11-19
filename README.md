
# Financial Analysis Chatbot Prototype

## Overview

This project demonstrates a simplified financial analysis workflow and a prototype AI-powered chatbot. It focuses on extracting key financial metrics from company filings, analyzing trends, and enabling a basic chatbot to answer predefined financial queries.

The project uses 10-K filings data for **Apple (APLE), Microsoft (MSFT), and Tesla (TSLA)** over the last three fiscal years.

---

## Features

1. **Financial Data Analysis**

   * Parses CSV files with financial metrics.
   * Calculates revenue growth and net income growth percentages.
   * Generates summary tables for insights.

2. **Chatbot Prototype**

   * Command-line chatbot that responds to predefined queries:

     * Total Revenue
     * Net Income
     * Total Assets
     * Total Liabilities
     * Cash Flow from Operating Activities
     * Net Income Growth
   * Validates user input for company and year.
   * Loop interaction until the user types `"exit"`.

3. **Data Visualization**

   * Optional: integrates plots to visualize financial trends over time using Python libraries like `matplotlib` or `seaborn`.

---

## Project Structure

```
financial-chatbot/
│
├── financial_analysis.csv      # Raw analyzed financial data
├── financial_summary.csv       # Cleaned and summarized data
├── chatbot.py                  # Python script for chatbot interaction
├── analysis_notebook.ipynb     # Jupyter Notebook with data analysis & visualizations
└── README.md                   # Project documentation
```

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/yourusername/financial-chatbot.git
cd financial-chatbot
```

2. Install dependencies:

```bash
pip install pandas matplotlib seaborn
```

---

## Usage

### Run Chatbot

```bash
python chatbot.py
```

* Enter the **company code** (`APLE`, `MSFT`, `TSLA`).
* Enter the **year** (e.g., `2023`).
* Ask a **financial query** such as:

  * "What is the total revenue?"
  * "How has net income changed over the last year?"
* Type `exit` to quit.

### Run Analysis Notebook

* Open `analysis_notebook.ipynb` in Jupyter.
* Explore data trends and visualizations.

---

## Data Sources

* Financial data extracted manually from SEC 10-K filings.
* Last three fiscal years for Apple, Microsoft, and Tesla.

---

## Limitations

* Chatbot supports only **predefined queries**.
* Manual extraction of financial data may contain minor discrepancies.
* Does not include natural language understanding or AI-driven prediction.

---

## Future Enhancements

* Web-based interactive chatbot using Flask or Streamlit.
* Integration with XBRL parsing for automatic financial data extraction.
* Adding more companies and metrics for comprehensive analysis.
* Incorporate AI/NLP for more flexible query handling.

---

## License

This project is open-source under the MIT License.

---


