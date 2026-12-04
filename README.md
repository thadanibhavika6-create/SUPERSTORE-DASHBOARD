<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=250&section=header&text=SUPERSTORE%20SALES%20DASHBOARD&fontSize=44&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=Interactive%20Power%20BI%20Report&descSize=22&descAlignY=60" alt="Superstore Sales Dashboard"/>

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-922B74?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-E669B9?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

<br/>

</div>

---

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

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Key%20Insights&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Key Insights"/>
</div>

- 🌍 **West** is the most profitable region (**66K**), followed by **East** (50K), **South** (38K) and **Central** (25K).
- 🛒 **Furniture** leads in sales, then **Office Supplies**, with **Technology** in third place.
- 🏷️ The average discount is about **16%**, a useful number to watch against profit.
- 💡 **Idea to explore next:** compare profit **margin** (not just profit) by region and category to see where discounts hurt most.

---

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

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Dashboard%20Pages&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dashboard Pages"/>
</div>

The report contains **3 pages**:

| # | Page | Description |
| :---: | --- | --- |
| 1 | 🏠 **Home page** | Landing page of the report with an image and buttons |
| 2 | 📈 **Sales Dashboard** | KPI cards, Category and Region slicers, and two bar charts |
| 3 | 🧾 **Order Details** | Order-level table: Category, Sub Category, Customer Name, Order Number, Shipping Date, Sales, Profit, Quantity |

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Screenshots&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Screenshots"/>
</div>

> 📸 Add your screenshots in the `screenshots` folder and update the file names below.

| Home Page | Sales Dashboard | Order Details |
| :---: | :---: | :---: |
| ![Home](screenshots/home.png) | ![Dashboard](screenshots/dashboard.png) | ![Orders](screenshots/orders.png) |

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Dataset&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Dataset"/>
</div>

| Detail | Info |
| --- | --- |
| **Source** | Sample – Superstore dataset |
| **Fields used** | Sales, Profit, Quantity, Discount, Category, Sub Category, Region, Customer Name, Order Number, Shipping Date, Ship Mode |

> 🔎 The Sales Dashboard page has a filter on **Ship Mode** (*Second Class* and *Standard Class*), so the numbers shown reflect those two shipping modes.

---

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

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Interactivity&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Interactivity"/>
</div>

- ✅ **Slicers** for Category and Region to filter the dashboard
- ✅ **Cross-filtering** between visuals (click a bar to highlight related data)
- ✅ **Page tabs** to switch between *Home page*, *Sales Dashboard* and *Order Details*
- ✅ **Date hierarchy** (Year → Quarter → Month → Day) in the order table

---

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

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=Tools%20and%20Skills&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="Tools and Skills"/>
</div>

- **Microsoft Power BI Desktop**
- **DAX** (measures and aggregations)
- **Data modelling and data cleaning**
- **Dashboard design and storytelling**
- **Interactive visuals** (slicers, cross-filtering)

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:280948,55:7C0E6A,100:EE9BCF&height=110&section=header&text=What%20I%20Learned&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=42" alt="What I Learned"/>
</div>

- 🧮 Writing **DAX measures** for totals and averages
- 🎨 Designing a dashboard with a **consistent theme** and clear layout
- 🔗 Using **slicers and cross-filtering** to make reports interactive
- 📖 Presenting numbers as a **story**, not just a table

---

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
