# DIGITAL SKILLUP AFRICA CAPSTONE PROJECT


## PROJECT TOPIC: Finsight Nigeria Business Analytics

### PROJECT OVERVIEW
This real world business case is designed for analysts and students mastering Data analytics, Power BI, Power query, Data modelling, DAX, and Financial reporting.
This project analyses financial transaction data covering the 2024 and 2025 financial periods to evaluate revenue performance, cost structure, profitability, operating expenses and overall financial performance.
The dashboard transforms raw financial data into interactive visual reports that help management understand business performance, identify financial trends, monitor KPIs, and make informed business decisions.

### BUSINESS PROBLEM
Over the last two financial years (2024-2025), Finsight Ltd. experienced aggressive topline revenue growth across its wholesale and retail distributions channels. However, during the recent executive board meeting, the managing director expressed grave concern:
- Revenue is surging but profit margins are actively compressing and net profit before tax is flat to declining.
- We need to understand exaclty why revenue growth is not translating into profit growth.

 ### PROJECT OBJECTIVES
- Produce monthly interactive profit and loss statement
- Compare period over period financial performance (2024 vs 2025)
- Pinpoint the major operational and macroeconomic expense drivers behing profit margins compressions
- Evaluate branch level and department level cost efficiencies
- Provide data-backed actionable strategic recommendations for executive leadership.

 ### TOOLS
 - Microsoft Excel (Source data and initial data inspection)
 - Power Query (Data cleaning and preparation)
 - DAX (Financial calculations and Time intelligence)
 - Microsoft Power BI (Data modeling and Visualization).
 
### DATASET
 This project uses financial transaction data covering 2024 and 2025 which includes the following tables:
- FactFinancialTransactions
- DimAccount
- DimDepartment
- DimBranch
- DimCostCentre.
   
### DATA CLEANING AND PREPARATION
Data cleaning and preparation was carried out using Power Query. The key activities included:
- Getting the data into Power Query
- promoting the headers
- Checking for duplicates and correcting data types
- identifying missing or unmatched departemnt and costcentre identifiers.
      Missing department and costcentre identifiers were assigned to designated unassigned categories to maintain data integrity.

### DATA MODELING
 A relational data model was created using a star-schema approach. The financial transaction table serves as the central fact table.

 ### FINANCIAL METRICS AND DAX MEASURES
 This project includes financial measures such as: 
- Total Revenue
- Total Costs
- PL Amount
- Profit Before TAx
- Cost of Sales
- Gross Profit
- Gross Margin
- Operating Expenses
- Other expenses
- Other Income
- Revenue Growth
- Revenue YoY
- Revenue MoM and So on.(https://github.com/aderibigbemariam72-del/DIGITAL-SKILLUP-AFRICA_CAPESTONE_PROJECT/blob/main/FINSIGHT%20BUSINESS%20ANALYTICS%20DAX%20MEASURES.pdf)

### DASHBOARD FEATURES
The executive dashboard is designed to provide a view of the organization's financial performance. Its key reporting areas includes:
- Revenue trend and growth
- Profitability
- Monthly trend
- Expenses Breakdown
- Revenue and cost by Branch
- Year, Month, Branch and Department slicers.

### VISUALIZATION
![Dashboard Preview](https://github.com/aderibigbemariam72-del/DIGITAL-SKILLUP-AFRICA_CAPESTONE_PROJECT/blob/main/Dashboard.png)

### KEY FINDINGS
- Revenue grew up by 52.63% in 2025 but gross profit only grew by 6.41%
- Gross margin fell from 16.73% to 11.67% and the PBT loss widened from 691.10m naira to 1.38bn
- Landed cost items (import, customs and freight) and Diesel are the main drivers
- The biggest losses sit in Lagos Mainland, Lagos Island Kano and Ibadan.

### BUSINESS RECOMMENDATION
Based on the financial trends identified, the following management actions are recommended: 
- Cut the energy cost base
- Protect landed cost margin
- Fix distribution efficiency and branch acccountability.

### CONCLUSION 
The Finsight Business Analytics project demonstartes the application of data analytics and business intelligence in financial performance monitoring.
By transforming financial transaction records into meaningful insights, the project highlights the importance of looking beyond revenue growth to understanding profitability, cost efficiencies and overall business performance.







