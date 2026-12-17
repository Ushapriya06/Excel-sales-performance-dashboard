# 📊 Sales Performance Dashboard (Excel)

An interactive Excel dashboard that tracks the 5-day sales performance of **141 sales executives across 8 regions** against a fixed target, built with formulas, pivot tables, charts, a slicer, and a macro-enabled workbook.

![Dashboard](screenshots/dashboard.png)

---

## 🎯 Problem Statement

Sales managers need a fast way to see **who is hitting target, who is falling behind, and which regions are performing best**. Raw daily numbers in a sheet make this hard. This project turns the raw data into a one-page dashboard that answers these questions at a glance.

---

## 📁 Dataset

| Detail | Description |
|---|---|
| Records | 141 sales executives |
| Regions | Mumbai, Delhi, Nagpur, Chennai, Pune, Patna, Surat, Ranchi |
| Period | 5 days of sales (Day1 to Day5) |
| Target | 500 units per executive |

**Columns:** Emp Code, Sales Executive, Region, Day1–Day5, Total Sales, Target, Target Hit %, Away From Target %

---

## 🛠️ Tools & Techniques

- **Microsoft Excel** (macro-enabled `.xlsm`)
- **Formulas:** `SUM` for total sales, `Total Sales / Target` for Target Hit %, and `100% - Target Hit %` for Away From Target %
- **Pivot Tables (4):** total sales, target hit %, and away-from-target % by sales executive
- **Charts (3):** bar chart, pie chart, and line chart
- **Slicer:** filter the whole dashboard by **Region**
- **VBA Macro:** workbook is macro-enabled for automation

---

## 🔄 Project Workflow

1. Cleaned and organized the raw sales data
2. Calculated Total Sales, Target Hit %, and Away From Target % using formulas
3. Built pivot tables to rank executives by each metric
4. Created bar, pie, and line charts from the pivot tables
5. Added a Region slicer to make the dashboard interactive
6. Arranged everything into a single dashboard sheet

---

## 🔍 Key Insights

- **Total sales:** 38,945 units, an average of **276 units per executive**
- **Average target achievement is 55.2%**, and **no executive reached the 500 target**
- **17 executives** achieved 70% or more of target, while **13 executives** were below 40%
- **Top performers:** Jagdish Chandra (389, Surat), Rachita Anupam (385, Surat), Miny Mole (384, Chennai)
- **Lowest performers:** Omprakash O (143, Mumbai), Pankaj Shelkey (156, Ranchi), Praveen Kumar (166, Delhi)
- **Best region by total sales:** Nagpur (5,248), also the highest average per executive (291.6)
- **Weakest region:** Ranchi (4,296 total, 252.7 average per executive)
- **Day 4 was the strongest sales day** (8,323 units) and **Day 5 the weakest** (7,352 units)

---

## 💡 Recommendations

- Focus coaching and support on executives below 40% of target
- Study the practices of top performers in Surat and Chennai and share them across teams
- Investigate why sales drop on Day 5 and look for ways to sustain the end-of-period push
- Review whether a 500-unit target is realistic, since nobody reached it

---

## 📂 Repository Structure

```
Excel-sales-performance-dashboard/
├── dataset/          # Raw data (CSV)
├── excel-file/       # Final .xlsm workbook
├── screenshots/      # Dashboard images
└── README.md
```

> **Note:** GitHub's preview cannot run macros, so some dashboard elements may look incomplete online. Download the `.xlsm` file and open it in Excel (enable macros) for the full interactive experience.

---

## 🚀 How to Use

1. Download the workbook from the `excel-file` folder
2. Open it in Microsoft Excel and click **Enable Content** if prompted
3. Go to the **Dashboard** sheet and use the **Region slicer** to filter results

---

## 📬 Connect

- **GitHub:** [Ushapriya06](https://github.com/Ushapriya06)
- **Email:** ushapriya006@gmail.com
