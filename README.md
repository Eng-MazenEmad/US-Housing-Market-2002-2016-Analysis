# US Housing Market 2002–2016 Analysis

A Power BI dashboard that looks at US house prices, mortgage risk and borrowing costs from 2002 to 2016, with a focus on the 2008 financial crisis and the recovery that followed.

## What's inside

- **Dataset/**: the modeled dataset (`Modeled_Dataset_2002_2016.xlsx`) with state-level house price index, mortgage delinquency and foreclosure data, and mortgage rates.
- **Dashboard/**: the Power BI project (`US_Housing_Report.pbip`), including the data model, DAX measures and report pages.
- **Assets/**: background image and Icons used in the report.

## Report pages

1. **Housing Market Overview**: house price index and annual growth, with the pre-crisis, crisis and recovery phases marked on the chart.
2. **Mortgage Risk**: late payments (90+ days), foreclosures and 30-year mortgage rates.
3. **State Table**: a map and a table comparing all states on price decline, recovery and growth.
4. **Quarterly Data**: quarterly values for the selected states and years.

## Key measures

- **HPI YoY Growth (%)**: house price change compared with the same quarter one year earlier.
- **Maximum HPI Decline (%)**: the drop from each state's peak price to its lowest point.
- **Recovery Growth (%)**: the rise from the lowest point to the end of the period.
- **Peak Recovery Ratio (%)**: end price as a share of the peak price.

## Data sources

- FHFA house price index (state, quarterly)
- Freddie Mac mortgage performance data (delinquency and foreclosure shares)
- Freddie Mac Primary Mortgage Market Survey (30-year fixed mortgage rate, weekly)

## How to open

1. Install Power BI Desktop and enable the **Power BI Project (.pbix) save option** in Preview features.
2. Open `Dashboard/US_Housing_Report.pbix`.
