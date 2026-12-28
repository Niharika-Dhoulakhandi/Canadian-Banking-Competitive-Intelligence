# Canadian Banking & Fintech Competitive Intelligence
Competitive intelligence research comparing six Canadian banking and fintech providers across ten account products, using real product data, Excel benchmarking and strategic analysis. The repo also includes two clearly labelled synthetic practice datasets.

## Research Report

[Read the full competitive intelligence research report (PDF)](Canadian%20Banking%20%26%20Fintech%20Report.pdf)

## Question

Which of 10 Canadian accounts costs the least for a light, typical and heavy customer, and how do big-bank accounts compare with digital-first providers?

## What's in this repo

| Folder | Contents | Real or synthetic |
|---|---|---|
| `01_real_data` | Workbook with 10 accounts, sources, assumptions and results | **Real**: from provider websites, Dec 2026 |
| `02_synthetic_practice` | Practice workbook for data cleaning and Excel skills | **Synthetic**: invented data |
| `03_synthetic_benchmark` | Practice benchmark workbook with fictional banks | **Synthetic**: invented data |

Only the files in `01_real_data` contain real banking figures. The two synthetic workbooks contain invented data for practising methods, and are labelled SYNTHETIC.

## Data and sources

The real data covers 10 accounts:

- **Chequing:** RBC Advantage Banking, TD Every Day Chequing, Tangerine No-Fee Daily Chequing, Wealthsimple chequing account
- **Hybrid:** EQ Bank Personal Account
- **Savings:** EQ Notice Savings, Tangerine Savings, RBC High Interest Savings, TD ePremium Savings, Scotia High Interest Savings

Fees, interest rates and ATM and e-Transfer terms come from each provider's own published pages. Each source is recorded in the `Sources` sheet with its URL and the date it was accessed (Nov 30 to Dec 10, 2026). Fees and rates change often, so figures may be out of date.

## Method

I compared each account on **net annual cost** for three assumed customer profiles:

| Profile | ATM withdrawals per month | e-Transfers per month | Average balance |
|---|---|---|---|
| Light | 1 | 2 | $1,000 |
| Typical | 2 | 8 | $5,000 |
| Heavy | 6 | 20 | $25,000 |

**Net annual cost** = annual account fee + ATM costs + e-Transfer costs + other debit fees − interest earned. A negative result means the customer earns more than they pay (a net gain).

Key assumptions:

- The profiles are assumptions, not real customers.
- ATM withdrawals are on another bank's machines, and I assumed a $3 charge from the machine's owner.
- Interest is balance × rate for 12 identical months, with no compounding and no promotions.
- Where an account reimburses ATM fees or waives its monthly fee, the benchmark applies those rules as published.

I chose these three profiles to show how the ranking of accounts changes between a low-activity and a high-activity customer. They also show the difference between digital and full-service banks, and how minimum balances, monthly fees, interest rates and ATM fees drive the gap.

## Key findings

All figures are net annual cost in CAD for the assumed profiles. A negative cost is a net gain.

1. **Wealthsimple has the lowest cost among the four chequing accounts for all three profiles.** For a typical customer it gives a net gain of $62.50, against a net cost of $227.40 at RBC Advantage. It has no monthly fee and reimburses ATM fees. RBC Advantage's $12.95 monthly fee is $155.40 a year, plus about $72 in assumed ATM charges.

2. **EQ Notice Savings has the highest net gain: $25, $125 and $625 for the light, typical and heavy profiles.** The reason is its 2.50% rate. But EQ Notice and Tangerine Savings have no ATM or e-Transfer access, so they are not like-for-like with accounts you can spend from.

3. **Traditional-bank savings accounts generate a net cost when used for frequent direct transactions.** RBC, TD and Scotia savings accounts generate estimated annual net costs of $783.50 to $816 for the typical customer under the model assumptions. Transaction costs outweigh the interest earned.

4. **The gap grows as activity grows.** Those same three savings accounts cost about $260 for a light customer and $1,722.50 to $1,997.50 for a heavy one. EQ Personal, a hybrid account, goes the other way: a net gain of $15 for a light customer and $339 for a heavy one.

5. **Minimum-balance fee waivers can significantly reduce annual banking costs.** In the typical customer scenario, TD Every Day Chequing costs $120 annually compared with $227.40 at RBC Advantage Banking, primarily because the customer qualifies for TD's monthly fee waiver.


## Strategic Recommendations

### 1. Review account pricing and fee-waiver strategies

Traditional banks should evaluate their monthly account fees, minimum-balance requirements and transaction charges to remain competitive with digital-first providers. However, any reduction in fees should consider its impact on revenue, customer retention and deposit growth.

### 2. Develop savings products with greater flexibility

Financial institutions could offer savings products that maintain competitive interest rates while providing customers with greater flexibility in accessing their funds.

### 3. Align products with different customer needs

Banks should consider customer balances, transaction frequency and banking preferences when designing and pricing account products. Offering different account options could help attract and retain customers with varying financial needs.

### 4. Strengthen competitive differentiation

Traditional banks could continue to leverage their branch networks, personalized customer service and broader financial product offerings, while improving their digital banking experience.

Digital banks and fintech providers could strengthen their competitive position through affordable banking services, attractive interest rates and reliable customer support.

### 5. Monitor the competitive landscape

Financial institutions should regularly monitor competitor pricing, interest rate changes, product innovations, customer preferences and regulatory developments to identify emerging threats and opportunities.

## Limitations

- The 10 accounts are an illustrative sample, not the whole Canadian market.
- The three customer profiles are assumptions, not real customers.
- Every month is treated the same, and promotions and conditional interest boosts are left out.
- ATM charges use an assumed $3 fee from the machine's owner.
- Fees and rates change often. The figures are from December 2026 and may be out of date.
- The synthetic workbooks contain invented data. Nothing in them is a finding about real banks.
