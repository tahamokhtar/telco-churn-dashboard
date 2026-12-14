# DETAILS: telco customer churn dashboard

## What it is

A Power BI report on customer churn for a telecom operator, built from a single
cleaned table (`telco_churn_cleaned`). Six pages: one that ranks churn drivers,
one that breaks churn down by contract and service, one on tenure and payment
method, one on contract risk and revenue, then two pages named Segmentation and
Retention that end in an action-plan table.

It is a report file, not an app: no code, no refresh pipeline, no publishing
step beyond opening it.

## Repo layout

| Path | Size | What it holds |
|---|---:|---|
| `telco-churn-dashboard.pbix` | 2.9 MB | Report layout, data model, and six bundled custom visuals |

A `.pbix` is a zip. This one contains `Report/Layout` (the pages, visuals and
field references as JSON), `DataModel` (the compressed model), `Settings`,
`Metadata`, `Version`, the theme resources, and a `Report/CustomVisuals/` folder
with six custom-visual packages.

## How it works inside

**Pages and visuals.**

- **Page 1**: a single Key Influencers visual, which Power BI fills by analysing
  the target column against the other fields. Nothing else is on the page.
- **Page 2**: a decomposition tree over `Churn`, `Contract`, `InternetService`,
  `PaymentMethod` and `TechSupport`; a donut of churn counted by `customerID`;
  a card with `MonthlyCharges` and `TotalCharges`.
- **Page 3**: a line chart of the `Churn Rate` measure against `tenure`; a gauge
  on `OnlineBackup`; a donut of `PaymentMethod` counted by `customerID`.
- **Page 4**: a ribbon chart of `MonthlyCharges` by `Contract` and
  `InternetService`; a donut of `contract_risk` counted by `customerID`; a
  clustered bar of the `Total Revenue` measure by `Contract` and `contract_risk`.
- **Segmentation**: a donut of `InternetService`; a line chart of `Churn Rate`
  by `Contract` and `tenure_group`; a bar chart of `Churn Status`.
- **Retention**: a clustered bar of `Churn Rate` by `Contract` and
  `contract_risk`; a clustered column of `Churn Rate` by `InternetService`,
  `PaperlessBilling` and `TechSupport`; a table of `Risk Level`,
  `Segment Profile` and `Action Plan`.

**Measures and derived fields.** Two DAX measures, `Churn Rate` and
`Total Revenue`. Derived columns `Churn Status`, `contract_risk` and
`tenure_group` are used as groupings on the segmentation and retention pages. A
separate small table called `Table` holds the retention action plan, which means
the last page mixes calculated insight with hand-written text.

**Custom visuals.** Six packages are embedded: `radarChart` (two different
builds), `kpi_matrix`, `TableHeatMap`, `violinPlot` (two builds) and
`RiskHeatmap`. They are shipped inside the file so it opens without fetching
them from AppSource, but none of them appears on the six pages: the visual types
used are key influencers, decomposition tree, donut, card, line, gauge, ribbon,
clustered bar, bar, clustered column and table. A reader opening the file will
see the standard visuals.

## How to open it

Power BI Desktop, or publish to a Power BI workspace. No build step, no
dependencies. The model is inside the file, so the pages render immediately.

## Data and hardware

- one table, `telco_churn_cleaned`, with the fields of the well-known telecom
  customer churn dataset: `customerID`, `tenure`, `Contract`, `InternetService`,
  `PaymentMethod`, `TechSupport`, `OnlineBackup`, `PaperlessBilling`,
  `MonthlyCharges`, `TotalCharges`, `Churn`, plus the derived `Churn Status`,
  `contract_risk` and `tenure_group`
- the CSV is not in the repo and the file records no source path, so refreshing
  needs the reader to supply a dataset with those column names
- Power BI Desktop (Windows) or the Power BI service to open it; nothing else

## What is specific to this project and what is standard

Specific:

- the page order, which follows an argument: drivers, then the breakdown, then
  tenure and payment behaviour, then contract risk and revenue, then segments,
  then a retention action plan
- the `contract_risk` and `tenure_group` buckets, and the `Churn Rate` and
  `Total Revenue` measures built on them
- the retention page's action-plan table, which is written by hand rather than
  calculated
- the decision to embed six custom visuals in the file

Standard:

- donuts, cards, gauges, ribbon and clustered bar charts on a single flat table
- the built-in Key Influencers and decomposition-tree visuals
- no explicit titles, default page names for the first four pages

## Known limitations

- the six bundled custom visuals are not used on any page, so they add file size
  without adding anything a viewer sees
- no visual has a title, so a reader has to infer each chart's meaning from its
  axes and legend
- pages 1 to 4 are still called `Page 1` to `Page 4`
- no page or visual filters and no slicers anywhere, so nothing can be explored
  interactively
- `Churn Rate` is a measure over a single flat table; there is no date table and
  no time intelligence, so "churn over time" is really churn by tenure bucket
- the retention action plan is hardcoded text in a separate table, so it does not
  follow the data if the model is refreshed
- the data source is not recorded in the file, and the CSV is not in the repo, so
  the report cannot be refreshed from a fresh clone
