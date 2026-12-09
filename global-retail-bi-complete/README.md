# Global Retail Business Intelligence

Interactive Power BI dashboards designed to support retail revenue analysis, market prioritization, product mix decisions and customer account planning.

## Project overview

Using the Global Superstore dataset (2011–2014), this project consolidates seven market labels into four broader markets: EMEA, Asia-Pacific, North America and Latin America. Two dashboard layouts provide executive-level and detailed regional views.

## Technical implementation

- Power BI dashboard design and visual interactions
- Geographic market grouping and revenue aggregation
- Annual sales trends and product category comparisons
- Dynamic top-10 customer rankings
- Cross-filtering by market and product category

## Executive dashboard

![Global sales overview](dashboards/01-global-overview.png)

## Key findings

| Metric | Reported result |
|---|---:|
| EMEA revenue | $4.53M (35.82%) |
| Asia-Pacific revenue | $3.59M (28.36%) |
| Technology revenue | $4.74M |
| EMEA technology revenue | $1.74M |
| Asia-Pacific technology revenue | $1.36M |

Technology leads overall product revenue. Within EMEA, Technology contributes approximately $1.74M, Office Supplies $1.59M and Furniture $1.20M.

## Interactive analysis

Selecting Technology changes the geographic, annual and customer views.

![Technology filter](dashboards/02-technology-market-filter.png)

Selecting EMEA isolates the market's product mix and customer rankings.

![EMEA filter](dashboards/03-emea-market-filter.png)

## Custom business decision dashboard

The custom layout replaces the consolidated market view with detailed regional rankings while retaining linked annual, category and customer visuals. Central leads the unfiltered regional ranking. Customer rankings change when switching product categories.

![Custom dashboard](dashboards/04-custom-overview.png)

[Technology selection](dashboards/05-custom-technology.png) | [Furniture selection](dashboards/06-custom-furniture.png)

## Business applications

The dashboards support market focus, sales account prioritization, inventory planning and customer retention discussions.

## Limitations and reproducibility

The original [Power BI report](global-superstore-dashboard.pbix) is included with its embedded data model. Download and open it in Power BI Desktop to explore the report. The screenshots document the October 10 submission; the supplied PBIX is dated October 24 and has not been opened in Power BI Desktop to verify that it matches every screenshot. The original filename references 2011–2015, whereas the written submission references 2011–2014; confirm the actual date coverage before relying on annual trends. No separate source dataset is included. Findings are reported from the original submission and have not been independently recalculated. Validate date conversion and annual totals against source data before using the trend for forecasting. Confirm dataset and screenshot publication permissions before making this repository public.

## Academic context

Tyler Simmons — MSBA 305, Golden Gate University. Interactive Dashboard Exercise 2/2, October 2026. Graduate coursework adapted for a technical portfolio.
