# Supervised Learning Techniques on Macro-financial Indicators

This project is an adapted version of individual coursework completed for LSE DS202W.

## Part 1: Predicting Next-Month Gold Returns (50 marks)

Gold is often described as a hedge against inflation and a “safe haven” during periods of financial stress. Because gold does not generate cash flows (unlike bonds or equities), its valuation is closely linked to real interest rates, inflation expectations, global uncertainty, currency movements, and financial conditions. That makes gold an interesting forecasting target: its dynamics may reflect macroeconomic conditions, risk sentiment, currency movements, and global real activity.

#### Main monthly dataset

[![Download CSV](https://img.shields.io/badge/Download-monthly_indicators_dataset_(csv_file)-b284be?style=for-the-badge&logo=download)](gold_price_prediction_dataset.csv)

Contains monthly gold prices and a set of macro-financial predictors.

#### Weekly financial conditions dataset

[![Download CSV](https://img.shields.io/badge/Download-NFCI_data_(csv_file)-b284be?style=for-the-badge&logo=download)](nfci-data-series-csv.csv)

Contains the Chicago Fed National Financial Conditions Index (weekly frequency).

## Part 2: Predicting Sovereign Credit Ratings (50 marks)

Sovereign credit ratings reflect assessments of a country’s ability and willingness to meet its debt obligations. These ratings are issued by credit rating agencies such as Standard & Poor’s, Moody’s, and Fitch. While agencies may differ slightly in methodology, ratings broadly reflect macroeconomic performance, institutional quality, fiscal sustainability, and external vulnerability.

The dataset is structured as a country–year panel.

### Dataset

[![Download CSV](https://img.shields.io/badge/Download-sovereign_ratings_dataset_(csv_file)-b284be?style=for-the-badge&logo=download)](sovereign_ratings_data.csv)

The dataset merges:

* World Bank governance indicators
* World Bank macroeconomic indicators
* IMF World Economic Outlook data
* IMF Real Effective Exchange Rate data
* Fitch sovereign ratings

Each row corresponds to a **country–year** observation.

The indicators available are summarised below.

<table border="2">
<thead>
<tr>
<th><strong>Indicator (dataset variable)</strong></th>
<th><strong>Meaning</strong></th>
<th><strong>Source</strong></th>
</tr>
</thead>
<tbody>

<tr>
<td><strong>Sovereign Rating</strong> (<code>rating</code>)</td>
<td>
Letter rating assigned by Fitch (e.g. AAA, BBB, BB+, etc.). Ratings reflect the agency’s assessment of default risk.
</td>
<td>
<a href='https://ratingshistory.info/'>Fitch Ratings</a>
</td>
</tr>

<tr>
<td><strong>Control of Corruption</strong> (<code>CC.EST</code>)</td>
<td>
Perception of the extent to which public power is exercised for private gain. Higher values indicate better governance quality.
</td>
<td>
<a href="https://data.worldbank.org/indicator/CC.EST">World Bank – Worldwide Governance Indicators</a>
</td>
</tr>

<tr>
<td><strong>Government Effectiveness</strong> (<code>GE.EST</code>)</td>
<td>
Quality of public services and policy implementation.
</td>
<td>
<a href="https://data.worldbank.org/indicator/GE.EST">World Bank – Worldwide Governance Indicators</a>
</td>
</tr>

<tr>
<td><strong>Regulatory Quality</strong> (<code>RQ.EST</code>)</td>
<td>
Ability of the government to formulate and implement sound policies.
</td>
<td>
<a href="https://data.worldbank.org/indicator/RQ.EST">World Bank – Worldwide Governance Indicators</a>
</td>
</tr>

<tr>
<td><strong>Rule of Law</strong> (<code>RL.EST</code>)</td>
<td>
Confidence in contract enforcement and property rights.
</td>
<td>
<a href="https://data.worldbank.org/indicator/RL.EST">World Bank – Worldwide Governance Indicators</a>
</td>
</tr>

<tr>
<td><strong>GDP Growth</strong> (<code>NY.GDP.MKTP.KD.ZG</code>)</td>
<td>
Annual percentage growth rate of GDP at constant prices.
</td>
<td>
<a href="https://data.worldbank.org/indicator/NY.GDP.MKTP.KD.ZG">World Bank</a>
</td>
</tr>

<tr>
<td><strong>Current Account Balance (% GDP)</strong> (<code>BN.CAB.XOKA.GD.ZS</code>)</td>
<td>
Net exports plus net income and transfers, expressed as % of GDP.
</td>
<td>
<a href="https://data.worldbank.org/indicator/BN.CAB.XOKA.GD.ZS">World Bank</a>
</td>
</tr>

<tr>
<td><strong>Trade Openness (% GDP)</strong> (<code>NE.TRD.GNFS.ZS</code>)</td>
<td>
Sum of exports and imports as percentage of GDP.
</td>
<td>
<a href="https://data.worldbank.org/indicator/NE.TRD.GNFS.ZS">World Bank</a>
</td>
</tr>

<tr>
<td><strong>Gross Government Debt (% GDP)</strong> (<code>GGXWDG_NGDP</code>)</td>
<td>
General government gross debt as percentage of GDP.
</td>
<td>
<a href="https://www.imf.org/en/Publications/WEO">IMF World Economic Outlook</a>
</td>
</tr>

<tr>
<td><strong>Structural Balance (% GDP)</strong> (<code>GGSB_NPGDP</code>)</td>
<td>
Cyclically-adjusted fiscal balance as % of GDP.
</td>
<td>
<a href="https://www.imf.org/en/publications/sprolls/world-economic-outlook-databases">IMF World Economic Outlook</a>
</td>
</tr>

<tr>
<td><strong>Inflation</strong> (<code>PCPI</code>)</td>
<td>
Annual consumer price inflation (period average).
</td>
<td>
<a href="https://www.imf.org/en/publications/sprolls/world-economic-outlook-databases">IMF World Economic Outlook</a>
</td>
</tr>

<tr>
<td><strong>Real Effective Exchange Rate</strong> (<code>REER_IX_RY2010_ACW_RCPI</code>)</td>
<td>
Index measuring international competitiveness relative to trading partners.
</td>
<td>
<a href="https://www.imf.org/en/publications/sprolls/world-economic-outlook-databases">IMF REER Database</a>
</td>
</tr>

</tbody>
</table>

