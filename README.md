<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=250&section=header&text=SUPERSTORE%20SALES%20DASHBOARD&fontSize=44&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Interactive%20Power%20BI%20Report&descSize=22&descAlignY=60" alt="Superstore Sales Dashboard"/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-922B74?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-E669B9?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

<br/>

</div>

---

## 📑 Table of Contents

1. 📖 [Overview](#overview)
2. ✨ [Project Highlights](#project-highlights)
3. ❓ [Problem Statement](#problem-statement)
4. 📊 [Key Metrics](#key-metrics)
5. 🔍 [Key Insights](#key-insights)
6. 💡 [Business Recommendations](#business-recommendations)
7. 🧩 [Dashboard Layout](#dashboard-layout)
8. 🖼️ [Visual by Visual Explanation](#visual-by-visual-explanation)
9. 📄 [Dashboard Pages](#dashboard-pages)
10. 🚶 [Page by Page Walkthrough](#page-by-page-walkthrough)
11. 📸 [Screenshots](#screenshots)
12. 🗂️ [Dataset](#dataset)
13. 📚 [Data Dictionary](#data-dictionary)
14. 🧹 [Data Cleaning Checklist](#data-cleaning-checklist)
15. 🔄 [Project Workflow](#project-workflow)
16. 🧮 [DAX Measures](#dax-measures)
17. 🪜 [Step by Step Build Guide](#step-by-step-build-guide)
18. 🖱️ [Interactivity](#interactivity)
19. 🎨 [Design and Theme](#design-and-theme)
20. 🚀 [How to Open This Project](#how-to-open-this-project)
21. 🛠️ [Tools and Skills](#tools-and-skills)
22. 🎓 [What I Learned](#what-i-learned)
23. 🔮 [Future Improvements](#future-improvements)
24. ⚠️ [Limitations](#limitations)
25. 🙋 [FAQ](#faq)
26. 🤝 [Contributing and Feedback](#contributing-and-feedback)
27. 🙏 [Acknowledgements](#acknowledgements)
28. 👩‍💻 [Author](#author)

---

<a id="overview"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Overview&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Overview"/>
</div>

An interactive **Sales Dashboard built in Microsoft Power BI** on the popular **Superstore** sample dataset, designed with a bold **dark purple and pink theme**.

### 🎯 Objective

Give a business user a **single, clean view** of sales performance, so they can quickly spot what is selling, where profit is coming from, and how discounts affect the numbers, without digging through raw rows.

### ❓ Questions this dashboard answers

- 💰 How much **revenue** and **profit** are we generating?
- 🛒 Which **product categories** sell the most?
- 🌍 Which **regions** are the most (and least) profitable?
- 🏷️ How do **discounts** and **quantity sold** look overall?
- 📦 What do the individual **orders** look like?

---

<a id="project-highlights"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Project%20Highlights&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Project Highlights"/>
</div>

| ✨ Highlight | Details |
| --- | --- |
| 🎨 **Custom theme** | Dark purple background, magenta waves and pink visuals, so the report looks different from default Power BI |
| 📊 **4 KPI cards** | Sale, Profit, Quantity and Discount visible at the very first glance |
| 🎛️ **2 slicers** | Filter the whole page by Category and Region |
| 🔗 **Cross-filtering** | Click any bar and the other visuals respond |
| 🧾 **Order-level drill** | A separate page with a full order table for detailed checking |
| 🧭 **Easy navigation** | Home page with buttons and page tabs at the bottom |

---

<a id="problem-statement"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Problem%20Statement&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Problem Statement"/>
</div>

A retail business collects thousands of order rows, but rows alone do not tell a story. Managers need quick answers:

1. **Are we making money?** (Total Sale vs Total Profit)
2. **What is driving sales?** (Category performance)
3. **Where is profit strongest or weakest?** (Region performance)
4. **Are we giving too many discounts?** (Average Discount)
5. **Can I check a specific order?** (Order Details page)

This dashboard turns raw Superstore data into **one interactive report** that answers all five questions in a few clicks.

---

<a id="key-metrics"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Key%20Metrics&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Metrics"/>
</div>

<table align="center">
  <tr>
    <td align="center" width="25%"><h3>💰<br/>TOTAL SALE</h3><h2>1.50M</h2></td>
    <td align="center" width="25%"><h3>💹<br/>TOTAL PROFIT</h3><h2>178.57K</h2></td>
    <td align="center" width="25%"><h3>📦<br/>TOTAL QUANTITY</h3><h2>25K</h2></td>
    <td align="center" width="25%"><h3>🏷️<br/>AVERAGE OF DISCOUNT</h3><h2>0.16</h2></td>
  </tr>
</table>

| KPI | What it means |
| --- | --- |
| **Total Sale** | Sum of all sales value in the current filter |
| **Total Profit** | Sum of profit after costs |
| **Total Quantity** | Total units sold |
| **Average of Discount** | Mean discount rate applied (0.16 means about 16%) |

---

<a id="key-insights"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Key%20Insights&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Insights"/>
</div>

- 🌍 **West** is the most profitable region (**66K**), followed by **East** (50K), **South** (38K) and **Central** (25K).
- 🛒 **Furniture** leads in sales, then **Office Supplies**, with **Technology** in third place.
- 🏷️ The average discount is about **16%**, a useful number to watch against profit.
- 💡 **Idea to explore next:** compare profit **margin** (not just profit) by region and category to see where discounts hurt most.

---

<a id="business-recommendations"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Business%20Recommendations&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Business Recommendations"/>
</div>

> 💡 These are suggestions based on the numbers in this dashboard. Always confirm with more analysis before acting.

| # | Observation | Suggested action |
| :---: | --- | --- |
| 1 | **West** earns the highest profit (66K) | Study what works in West (products, customers, pricing) and try to repeat it elsewhere |
| 2 | **Central** earns the lowest profit (25K) | Check discounts, product mix and shipping cost in Central to find the reason |
| 3 | **Furniture** leads in sales | Keep stock strong, but check profit per sale, because high sales do not always mean high profit |
| 4 | **Technology** is third in sales | Look for growth chances such as bundles or promotions |
| 5 | Average discount is about **16%** | Test whether lower discounts can keep sales steady and improve profit |

---

<a id="dashboard-layout"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Dashboard%20Layout&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Layout"/>
</div>

| Area | Visual | What it shows |
| --- | --- | --- |
| 🔝 **Top row** | 4 KPI cards | Total Sale, Total Profit, Total Quantity, Average of Discount |
| ⬅️ **Left, top** | **Category** slicer (tiles) | Select all, Office Supplies, Furniture, Technology |
| ⬅️ **Left, bottom** | **Region** slicer (list) | Central, East, South, West |
| ⏺️ **Center** | Bar chart | **Sum of Sale by Category** |
| ➡️ **Right** | Bar chart | **Sum of Profit by Region** |

---

<a id="visual-by-visual-explanation"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Visual%20by%20Visual%20Explanation&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Visual by Visual Explanation"/>
</div>

### 1️⃣ KPI Cards (Top Row)
Four cards that show the overall health of the business. They change when you use a slicer, so you can see numbers for one category or one region.

### 2️⃣ Category Slicer (Left, Top)
Tile-style buttons: **Select all, Office Supplies, Furniture, Technology**. Click a tile to filter the full page by that category.

### 3️⃣ Region Slicer (Left, Bottom)
A list with **Central, East, South, West**. Pick one or more regions to focus on.

### 4️⃣ Sum of Sale by Category (Center)
A bar chart comparing sales across the three categories. Best for answering "what sells the most?"

### 5️⃣ Sum of Profit by Region (Right)
A bar chart comparing profit across regions. Best for answering "where do we earn the most?"

### 💡 Tip for viewers
Click a bar in one chart and watch the other visuals update. Click the same bar again to clear the filter.

---

<a id="dashboard-pages"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Dashboard%20Pages&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Pages"/>
</div>

The report contains **3 pages**:

### 🏠 1. Home Page

Landing page of the report with an image and buttons.

<img width="556" height="335" alt="image" src="https://github.com/user-attachments/assets/db4030f8-f641-4655-982c-d227ccdeee31" />


### 📈 2. Sales Dashboard

KPI cards, Category and Region slicers, and two bar charts.

<img width="590" height="334" alt="image" src="https://github.com/user-attachments/assets/8ab53f14-c93b-4830-9ef5-db8417691420" />


### 🧾 3. Order Details

Order-level table: Category, Sub Category, Customer Name, Order Number, Shipping Date, Sales, Profit, Quantity.


<img width="591" height="335" alt="image" src="https://github.com/user-attachments/assets/51d1cc57-f658-4745-9922-5d72ca0fc9a0" />

---

<a id="page-by-page-walkthrough"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Page%20by%20Page%20Walkthrough&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Page by Page Walkthrough"/>
</div>

<details>
<summary><b>🏠 Page 1: Home Page</b></summary>

<br/>

The landing page of the report. It has a clean image and buttons that take you to the other pages. Think of it as the cover page of a book.

</details>

<details>
<summary><b>📈 Page 2: Sales Dashboard</b></summary>

<br/>

The main page. It has the 4 KPI cards, the Category and Region slicers, and two bar charts. Use the slicers to filter and the charts to compare.

</details>

<details>
<summary><b>🧾 Page 3: Order Details</b></summary>

<br/>

A table with order-level data: Category, Sub Category, Customer Name, Order Number, Shipping Date, Sales, Profit and Quantity. Use it when you want to check one specific order or customer.

</details>

---

<a id="screenshots"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Screenshots&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Screenshots"/>
</div>

> 📸 Add your screenshots in the `screenshots` folder and update the file names below.

| Home Page | Sales Dashboard | Order Details |
| :---: | :---: | :---: |
| ![Home](screenshots/home.png) | ![Dashboard](screenshots/dashboard.png) | ![Orders](screenshots/orders.png) |

---

<a id="dataset"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Dataset&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dataset"/>
</div>

| Detail | Info |
| --- | --- |
| **Source** | Sample – Superstore dataset |
| **Fields used** | Sales, Profit, Quantity, Discount, Category, Sub Category, Region, Customer Name, Order Number, Shipping Date, Ship Mode |

> 🔎 The Sales Dashboard page has a filter on **Ship Mode** (*Second Class* and *Standard Class*), so the numbers shown reflect those two shipping modes.

---

<a id="data-dictionary"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Data%20Dictionary&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Data Dictionary"/>
</div>

| Field | Meaning |
| --- | --- |
| **Sales** | Money earned from the order |
| **Profit** | Money left after costs (can be negative for loss-making orders) |
| **Quantity** | Number of units sold in the order |
| **Discount** | Discount applied on the order (0.16 means about 16%) |
| **Category** | Main product group: Furniture, Office Supplies or Technology |
| **Sub Category** | Smaller product group inside a category |
| **Region** | Sales region: Central, East, South or West |
| **Customer Name** | Name of the customer who placed the order |
| **Order Number** | Unique ID of the order |
| **Shipping Date** | Date on which the order was shipped |
| **Ship Mode** | Shipping method, such as Second Class or Standard Class |

---

<a id="data-cleaning-checklist"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Data%20Cleaning%20Checklist&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Data Cleaning Checklist"/>
</div>

- [x] Check that **column names** are clear and consistent
- [x] Set correct **data types** (numbers for Sales, Profit, Quantity, Discount; date for Shipping Date)
- [x] Check for **blank or null** values
- [x] Remove **duplicate** rows if any
- [x] Keep only the **fields needed** for the dashboard
- [x] Make sure **Category and Region** values have no spelling differences

---

<a id="project-workflow"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Project%20Workflow&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Project Workflow"/>
</div>

```
📥 Load data  ➜  🧹 Clean & shape (Power Query)  ➜  🧩 Model  ➜  🧮 DAX measures  ➜  🎨 Design visuals  ➜  🔗 Add interactivity
```

1. **Load** the Superstore data into Power BI Desktop
2. **Clean** it in Power Query (data types, headers, nulls)
3. **Model** the table and prepare fields
4. **Create measures** with DAX for Sales, Profit, Quantity and Discount
5. **Design** the pages with the dark purple and pink theme
6. **Add slicers** and cross-filtering for interaction

---

<a id="dax-measures"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=DAX%20Measures&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="DAX Measures"/>
</div>

> 🧮 Sample measures for this type of dashboard. Change the table and column names to match your own data model.

```DAX
Total Sale = SUM ( Superstore[Sales] )

Total Profit = SUM ( Superstore[Profit] )

Total Quantity = SUM ( Superstore[Quantity] )

Average of Discount = AVERAGE ( Superstore[Discount] )

Profit Margin % = DIVIDE ( [Total Profit], [Total Sale] )
```

| Measure | Why it is used |
| --- | --- |
| `SUM` | Adds up values for totals (Sale, Profit, Quantity) |
| `AVERAGE` | Finds the mean discount |
| `DIVIDE` | Safe division that avoids divide-by-zero errors |

---

<a id="step-by-step-build-guide"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Step%20by%20Step%20Build%20Guide&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Step by Step Build Guide"/>
</div>

**Step 1: Get data**
Open Power BI Desktop, click **Home → Get data**, and load the Superstore file.

**Step 2: Clean data**
Open **Transform data** (Power Query). Fix data types, remove blanks and keep only needed columns. Click **Close & Apply**.

**Step 3: Create measures**
In the **Data** pane, click **New measure** and write the DAX for Sale, Profit, Quantity and Discount.

**Step 4: Add KPI cards**
Insert four **Card** visuals and drop one measure into each.

**Step 5: Add slicers**
Insert two **Slicer** visuals: one with Category (tile style) and one with Region (list style).

**Step 6: Add charts**
Insert a **Bar chart** with Category and Sale, and another with Region and Profit.

**Step 7: Add the Order Details page**
Create a new page, insert a **Table** visual and add the order fields.

**Step 8: Apply the theme**
Set the dark purple background, add the wave image, and use pink colors for slicers and bars.

**Step 9: Add navigation**
Add buttons on the Home page and link them to the other pages.

**Step 10: Test**
Click every slicer and chart to confirm that all visuals filter correctly.

---

<a id="interactivity"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Interactivity&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Interactivity"/>
</div>

- ✅ **Slicers** for Category and Region to filter the dashboard
- ✅ **Cross-filtering** between visuals (click a bar to highlight related data)
- ✅ **Page tabs** to switch between *Home page*, *Sales Dashboard* and *Order Details*
- ✅ **Date hierarchy** (Year → Quarter → Month → Day) in the order table

---

<a id="design-and-theme"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Design%20and%20Theme&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Design and Theme"/>
</div>

Dark purple background with flowing magenta waves, translucent KPI cards with outlined value boxes, pink tiles for the slicer and soft pink bars in the charts.

| Swatch | Color | Used for | Hex (approx.) |
| :---: | --- | --- | --- |
| ![](https://img.shields.io/badge/%20%20%20%20%20-280948?style=flat-square) | Deep Purple | Background | `#280948` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-7C0E6A?style=flat-square) | Magenta Glow | Wave accents | `#7C0E6A` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-EE9BCF?style=flat-square) | Pink | Category slicer tiles | `#EE9BCF` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-F3B4DC?style=flat-square) | Light Pink | Top bar (West) | `#F3B4DC` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-E669B9?style=flat-square) | Hot Pink | Chart bars | `#E669B9` |
| ![](https://img.shields.io/badge/%20%20%20%20%20-922B74?style=flat-square) | Plum | Chart bars | `#922B74` |

---

<a id="how-to-open-this-project"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=How%20to%20Open%20This%20Project&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="How to Open This Project"/>
</div>

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Install **Power BI Desktop** (free, Windows only)
3. Double-click **`project_1_power_Bi.pbix`** to open it
4. Use the **page tabs** at the bottom to switch between the pages 🎉

```
📦 your-repo-name
 ┣ 📄 project_1_power_Bi.pbix     # Power BI report file
 ┣ 📂 screenshots                 # Dashboard screenshots
 ┗ 📄 README.md                   # Project documentation
```

---

<a id="tools-and-skills"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Tools%20and%20Skills&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Tools and Skills"/>
</div>

- **Microsoft Power BI Desktop**
- **DAX** (measures and aggregations)
- **Data modelling and data cleaning**
- **Dashboard design and storytelling**
- **Interactive visuals** (slicers, cross-filtering)

---

<a id="what-i-learned"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=What%20I%20Learned&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="What I Learned"/>
</div>

- 🧮 Writing **DAX measures** for totals and averages
- 🎨 Designing a dashboard with a **consistent theme** and clear layout
- 🔗 Using **slicers and cross-filtering** to make reports interactive
- 📖 Presenting numbers as a **story**, not just a table

---

<a id="future-improvements"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Future%20Improvements&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Future Improvements"/>
</div>

- [ ] Add a **Year / Month trend line** for sales and profit
- [ ] Add **Top 10 customers** and **Top 10 sub-categories** visuals
- [ ] Add a **profit margin %** KPI
- [ ] Add a **map visual** by state or region
- [ ] Remove the Ship Mode filter or add a Ship Mode slicer for full data view
- [ ] Publish to **Power BI Service** and share a live link

---

<a id="limitations"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Limitations&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Limitations"/>
</div>

- ⚠️ The Sales Dashboard page is filtered to **Second Class** and **Standard Class** shipping only, so it does not show all orders
- ⚠️ No **time trend** visual yet, so you cannot see growth month by month
- ⚠️ Only **Region** and **Category** are available as slicers
- ⚠️ Uses a **sample dataset**, so results are for practice and not real business decisions

---

<a id="faq"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=FAQ&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="FAQ"/>
</div>

<details>
<summary><b>Do I need Power BI Pro to open this?</b></summary>

<br/>

No. The free **Power BI Desktop** is enough to open the `.pbix` file.

</details>

<details>
<summary><b>Can I open it on Mac?</b></summary>

<br/>

Power BI Desktop works only on Windows. On Mac you can use a Windows virtual machine or the Power BI web service.

</details>

<details>
<summary><b>Why do my numbers look different from the README?</b></summary>

<br/>

The dashboard has a Ship Mode filter. If it is changed or removed, the totals will change.

</details>

<details>
<summary><b>Can I use this as a template for my own project?</b></summary>

<br/>

Yes, you can learn from the layout and ideas. Please give credit by linking back to this repository.

</details>

---

<a id="contributing-and-feedback"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Contributing%20and%20Feedback&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Contributing and Feedback"/>
</div>

Suggestions are welcome! 🙌

1. **Fork** this repository
2. Create a branch: `git checkout -b feature/my-idea`
3. Make your changes and commit them
4. Open a **Pull Request**

You can also open an **Issue** if you find a mistake or have an idea.

---

<a id="acknowledgements"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Acknowledgements&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Acknowledgements"/>
</div>

- 🛒 **Superstore** sample dataset, widely used for learning data analysis
- 📊 **Microsoft Power BI** for the tools and learning resources
- 🎨 **Capsule Render** and **Shields.io** for the README banners and badges

---

<a id="author"></a>
<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Author&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Author"/>
</div>

<p align="center"><b>Bhavika Thadani</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  &nbsp;&nbsp;
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2800&pause=1000&color=F3B4DC&center=true&vCenter=true&width=600&height=40&lines=Let%27s+connect+and+talk+data+%F0%9F%93%8A;If+you+like+this+project%2C+give+it+a+star+%E2%AD%90;Thanks+for+visiting+%F0%9F%99%8F" alt="Live line"/>
</p>

<p align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:EE9BCF,55:7C0E6A,100:280948&height=120&section=footer" alt="footer" width="100%"/>
</p>
