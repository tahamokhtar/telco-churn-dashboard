# Telco customer churn dashboard (Power BI)

A Power BI report on customer churn for a telecom operator: six pages that move
from why customers leave to which segments to act on.

Full write-up of every page, the fields behind it and the gaps:
[DETAILS.md](DETAILS.md).

| Path | What it is |
|---|---|
| [`telco-churn-dashboard.pbix`](telco-churn-dashboard.pbix) | The report. 6 pages, 16 visuals, one table `telco_churn_cleaned` |

Open it in Power BI Desktop or publish it to a Power BI workspace. The model is
stored inside the file, so it opens with the data it was built on.

## What is in it

| Page | Visuals | What it shows |
|---|---|---|
| Page 1 | Key influencers | The built-in Key Influencers visual, the page that would explain which attributes drive churn |
| Page 2 | Decomposition tree, donut, card | Churn broken down by contract, internet service, payment method and tech support; the donut counts customers by churn; the card sums monthly and total charges |
| Page 3 | Line, gauge, donut | `Churn Rate` against `tenure`, a gauge on `OnlineBackup`, and the payment-method split of customers |
| Page 4 | Ribbon, donut, clustered bar | Contract against internet service by monthly charges, a `contract_risk` split, and `Total Revenue` by contract and risk |
| Segmentation | Donut, line, bar | Internet-service mix, `Churn Rate` by contract and `tenure_group`, churn status by segment |
| Retention | Clustered bar, clustered column, table | `Churn Rate` by contract and `contract_risk`, churn by internet service with paperless billing and tech support, and an action-plan table with risk level and segment profile |

Two measures carry the numbers: `Churn Rate` and `Total Revenue`. The table also
has the derived columns `contract_risk`, `tenure_group` and `Churn Status`.

## The data

One table, `telco_churn_cleaned`, with the fields of the well-known telecom
customer churn dataset: `customerID`, `tenure`, `Contract`,
`InternetService`, `PaymentMethod`, `TechSupport`, `OnlineBackup`,
`PaperlessBilling`, `MonthlyCharges`, `TotalCharges`, `Churn`, plus the derived
`Churn Status`, `contract_risk`, `tenure_group`, and a small hand-made `Table`
holding `Risk Level`, `Segment Profile` and `Action Plan` for the retention page.

The CSV itself is not in this repo and the file does not record where it was
loaded from, so a refresh needs the reader to supply the dataset with those
column names.

## Notes

- the file bundles six custom-visual packages (two radar charts, a KPI matrix, a
  table heat map, two violin plots and a risk heat map). They ship inside the
  `.pbix`, but the six pages use standard visuals plus the built-in Key
  Influencers visual, so those custom visuals are not placed on any page
- no visual has a title, and pages 1 to 4 are still called `Page 1` to `Page 4`;
  only the last two are named
- there are no page filters and no slicers
