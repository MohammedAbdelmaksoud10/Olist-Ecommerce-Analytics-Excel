# Olist E-Commerce Analytics (Excel)

An end-to-end Excel analysis of the Olist Brazilian e-commerce dataset, covering sales performance, product and review quality, and customer and seller behavior. Built with Power Query, Power Pivot, and PivotTables, and presented through three interactive dashboards.

📹 **Video walkthrough:** _coming soon_

---

## Dashboards

### Sales Dashboard
![Sales Dashboard](Images/Sales_Dashboard.png)

### Products & Reviews Dashboard
![Products & Reviews Dashboard](Images/Products_Reviews_Dashboard.png)

### Customers & Sellers Dashboard
![Customers & Sellers Dashboard](Images/Customers_Sellers_Dashboard.png)

---

## Approach

The project doesn't target one business question. It explores the dataset from three angles and connects them into one story:

1. **Sales:** How did revenue and order volume evolve, and what drives them?
2. **Products & Reviews:** Which categories lead, and what makes customers unhappy?
3. **Customers & Sellers:** Who buys, how do they pay, and where is the marketplace concentrated?

## Key Insights

**Sales**
- Total revenue is **R$15.84M** across **99,441 orders**, with an average order value of **R$159.32**.
- Monthly revenue grew from about R$137K (Jan 2017) to a peak of about **R$1.18M in Nov 2017**, then stayed around R$1.0M to R$1.16M per month through Aug 2018.
- **89.1%** of orders were delivered on time.
- Top categories by revenue: **health_beauty** (R$1.44M), **watches_gifts** (R$1.31M), and **bed_bath_table** (R$1.24M). `bed_bath_table` also leads in items sold.

**Products & Reviews**
- The catalog has **72 categories** and **32,951 unique products** (112,650 items sold). The average review score is **4.09**, and **14.7%** of reviews are negative.
- **Delivery performance drives satisfaction:** on-time orders average **4.29**, delayed orders **2.57**, and undelivered orders **1.75**.
- The most common review issues are "Not Received" (3,105) and "Late Delivery" (2,094), followed by quality and missing-item complaints.

**Customers & Sellers**
- **96,096** unique customers with a repeat rate of only **3.1%**, so retention is a clear opportunity.
- **Credit card** is the dominant payment method (about 77% of orders), followed by boleto (about 20%).
- **São Paulo** holds about 42% of customers and about 60% of sellers; São Paulo, Rio de Janeiro, and Minas Gerais together account for about two thirds of customers.
- About **77%** of reviews are positive.

## Repository Structure

```
├── README.md
├── Raw Data/          # Original Olist datasets
├── Project/           # Final Excel workbook (Final_model.xlsx)
├── Documentation/     # Project documentation (English & Arabic)
├── Presentation/      # Slides (English & Arabic)
└── Images/            # Dashboard screenshots
```

## Files

| Item | English | Arabic |
|------|---------|--------|
| Documentation | [PDF](Documentation/Documentation_EN.pdf) | [PDF](Documentation/Documentation_AR.pdf) |
| Presentation | [PPTX](Presentation/Presentation_EN.pptx) | [PPTX](Presentation/Presentation_AR.pptx) |

The workbook is in [`Project/`](Project/). Because it uses Power Pivot and slicers, open it in desktop Excel (Windows).

## Tools

Excel · Power Query · Power Pivot · PivotTables · Slicers

## Data Source

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle, licensed under CC BY-NC-SA 4.0. Used here for educational and portfolio purposes.

## Author

**Mohammed Abdelmaksoud**
[GitHub](https://github.com/MohammedAbdelmaksoud10) · [LinkedIn](ضع-رابطك-هنا)
