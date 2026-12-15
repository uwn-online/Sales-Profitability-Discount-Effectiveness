# Key DAX Measures

Selected DAX measures supporting sales performance, profitability, discount effectiveness, financial reconciliation and operational cost analysis.

## 1. Gross Sales

```dax
Gross Sales =
SUM('Sales'[Gross Sales (EUR)])
```

---

## 2. Total Discounts

```dax
Total Discounts =
SUM('Sales'[Discount Amount (EUR)])
```

---

## 3. Net Sales

```dax
Net Sales =
[Gross Sales] - [Total Discounts] - [Total Refunds]
```

---

## 4. Total Selling Costs

```dax
Total Selling Costs =
    [Fulfilment Costs]
    + [Payment Fees]
    + [Return Handling Costs]
    + [Allocated Campaign Spend]
```

---

## 5. Total Costs

```dax
Total Costs =
[Net COGS] + [Total Selling Costs]
```

---

## 6. Contribution Profit

```dax
Contribution Profit =
[Net Sales] - [Total Costs]
```

---

## 7. Contribution Margin %

```dax
Contribution Margin % =
DIVIDE(
    [Contribution Profit],
    [Net Sales]
)
```

---

## 8. Effective Discount Rate %

```dax
Effective Discount Rate % =
DIVIDE(
    [Total Discounts],
    [Gross Sales]
)
```

---

## 9. Return Rate %

```dax
Return Rate % =
DIVIDE(
    [Returned Units],
    [Total Units Sold]
)
```

---

## 10. Average Order Value

```dax
Average Order Value =
DIVIDE(
    [Net Sales],
    [Total Orders]
)
```

---

## 11. Contribution Profit per Order

```dax
Contribution Profit per Order =
DIVIDE(
    [Contribution Profit],
    [Total Orders]
)
```

---

## 12. Payment Fee Ratio %

```dax
Payment Fee Ratio % =
DIVIDE(
    [Payment Fees],
    [Net Sales]
)
```

---

## 13. Campaign Net Sales Reference

```dax
Campaign Net Sales Reference =
VAR AllTradingSales =
    CALCULATE(
        [Net Sales],
        REMOVEFILTERS('Campaign')
    )
VAR SalesShare =
    DIVIDE(
        [Net Sales],
        AllTradingSales
    )
RETURN
    IF(
        NOT ISBLANK(SalesShare),
        FORMAT(SalesShare, "0.0%") 
            & " of all trading sales"
    )
```

---

[Back to Project README](../README.md)
