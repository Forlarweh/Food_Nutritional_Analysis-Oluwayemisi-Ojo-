# Nutritional Data Analysis Dashboard

Interactive Power BI dashboard analyzing 200+ food items across 8 nutritional metrics to support data-driven dietary decisions and nutritional insights.

![Dashboard Preview](/Nutritional%20Overview.png)

---

## 🎯 Project Overview

This project represents a comprehensive end-to-end data analysis solution built in Microsoft Power BI. The dashboard enables users to explore nutritional information across multiple dimensions, compare foods, and make informed dietary choices through interactive visualizations and AI-powered insights.

### Business Context

Understanding nutritional composition is crucial for:
- **Health-conscious consumers** making dietary decisions
- **Nutritionists and dietitians** counseling clients
- **Food industry professionals** analyzing product portfolios
- **Researchers** studying nutritional patterns
- **Fitness enthusiasts** tracking macronutrient intake

### Project Goals

1. Analyze nutritional patterns across 200+ food items
2. Visualize complex nutritional relationships in an intuitive way
3. Enable interactive exploration through drill-down and filtering
4. Identify actionable insights about caloric density and macro distribution
5. Demonstrate advanced Power BI capabilities for portfolio purposes



## ✨ Key Features

### Interactive Capabilities
- ✅ **Multi-level drill-down** - Explore from category groups → categories → individual foods
- ✅ **Drill-through functionality** - Right-click any food for detailed analysis
- ✅ **Dynamic filtering** - 4 interactive slicers with cross-filtering
- ✅ **AI-powered insights** - Decomposition tree suggests exploration paths
- ✅ **Mobile-responsive** - Optimized layouts for phone and tablet viewing

### Analytical Features
- 📊 **Statistical analysis** - Correlations, trends, and distributions
- 🎯 **Health scoring** - Custom algorithm rating nutritional value
- 📈 **Comparative analysis** - Food vs category averages
- 🔍 **Pattern detection** - Macro composition across categories
- 💡 **Smart narratives** - Auto-generated insights




## 📄 Dashboard Pages

### Page 1: Dashboard (Overview & Analysis)
![Dashboard Preview](/Nutritional%20Overview.png)

**Purpose:** Comprehensive view combining high-level metrics with detailed analysis

**Components:**
- **KPI Cards (4)**: Total Foods, Average Calories, Average Protein, Total Categories
- **Drill-down Bar Chart**: Calories by category with 3-level hierarchy
- **Donut Chart**: Food distribution across categories
**Slicer Panel (Left 20%):**
- Category Group selector (tile style)
- Category dropdown
- Calorie Level filter (Low/Medium/High)
- Protein Level filter (Low/Medium/High)
- Reset button
  
**Dynamic Visuals (Right 80%):**
- Filtered food count card
- Top 15 foods bar chart (updates with selections)
- Detailed nutrition table (conditional formatting)
- Expandable matrix (click + to drill into hierarchy)



---

### Page 2: Detailed Food Nutritional Analysis

![Detailed Nutritional Analysis](/Food%20Nutritional%20Analysis.png)


**Purpose:** Deep-dive analysis with custom filtering capabilities

**Components:**
- **100% Stacked Bar**: Macronutrient breakdown (Protein/Carbs/Fat %)
- **AI Decomposition Tree**: Interactive exploration of calorie contributors
- **Summary Table**: Color-coded nutrition matrix by category
- **Scatter Plot**: Protein vs Calories relationship with trend line showing correlation


**Key Insights Visible:**
- Identifies highest/lowest calorie categories
- Reveals protein-calorie correlation 
- Shows macro distribution patterns
- Enables hierarchical exploration



### Page 3: Food Details (Drill-Through)
![Drill Through Page](/Drill%20Through%20Page.png)

**Purpose:** Comprehensive individual food analysis

**How to Access:**
- Right-click any food name in any visual
- Select "Drill through" → "Food Details"
- Automatic back button to return

**Components:**
- **Metric Cards (4)**: Calories, Protein, Carbs, Fat (color-coded)
- **Macro Gauges (3)**: 
  - Protein % of calories (target: 30%)
  - Carbs % of calories (target: 50%)
  - Fat % of calories (target: 30%)
- **Comparison Card**: Shows difference vs category average
- **Health Rating**: Star rating based on nutritional value
- **Nutrition Table**: Complete breakdown with all metrics



---



## 💡 Key Insights
### 1. Caloric Analysis
- **Range**: 44 - 1,460 Kcal calories per serving 
- **Average**: 161 calories per serving
- **Distribution**: Positively skewed (more low-calorie foods)
- **Highest Category**: Baked Products (avg 600+ calories)
- **Lowest Category**: Apple Juice (avg 46 calories)

### 2. Protein Patterns
- **23% of foods** are "high protein" (>10g per serving)
- **Strong correlation** with calories (r = 0.78)
- **Best sources**: Meats, nuts, legumes
- **Apple products**: Range from 0.1g to 2.81g protein

### 3. Macronutrient Distribution
- **Most foods are carb-dominant** (50-70% of calories from carbs)
- **Protein percentage**: Average 12% of total calories
- **Fat percentage**: Average 28% of total calories
- **Balanced foods** (30/40/30 ratio): Only 8% of dataset

### 4. Processing Impact
- **Dried fruits**: 3-4x more calorie-dense than fresh versions
- **Baked apple products**: 2.2x higher calories than raw apples
- **Raw foods**: Average 40% fewer calories than processed equivalents
- **Vitamin C loss**: Baking retains only ~82% of vitamin C


### 5. Health Score Analysis
- **Top performers**: Foods with high protein, vitamin C, iron, low fat
- **Bottom performers**: High-fat, high-calorie, low-nutrient foods
- **Sweet spot**: Raw fruits with <100 cal, high micronutrients

---

## 🛠️ Technologies Used

### Primary Tools
- **Microsoft Power BI Desktop** - Dashboard development
- **Power Query (M)** - ETL and data transformation
- **DAX (Data Analysis Expressions)** - Calculations and measures
- **Power BI Service** - Cloud hosting and sharing

### Skills Applied
- Data Modeling & Relationships
- Data Visualization & Storytelling
- Statistical Analysis
- Business Intelligence
- ETL Processes

---

### Common Use Cases

**Use Case 1: Find High-Protein, Low-Calorie Foods**
1. Go to "Filter & Explore"
2. Select "High" in Protein Level slicer
3. Select "Low" in Calorie Level slicer
4. View filtered results in table

**Use Case 2: Compare Food to Category Average**
1. Find the food in any chart
2. Right-click → Drill through → Food Details
3. See comparison card showing difference
4. View gauges for macro percentages

**Use Case 3: Identify Healthiest Category**
1. Go to Dashboard page
2. Look at summary table
3. Sort by clicking column header
4. Top category = highest average health score

**Use Case 4: Analyze Macro Patterns**
1. View 100% Stacked Bar on Dashboard
2. Compare colored sections across categories
3. Identify protein-rich vs carb-rich categories

---



---


## 🔮 Future Enhancements

### Planned Features

**Phase 1: Data Expansion**
-  Add more food categories (meats, dairy, grains)
- Include fiber, sugar, sodium, cholesterol
- Add serving size variations
- Integrate recipe combinations

**Phase 2: Advanced Analytics**
- Machine learning predictions (recommend foods based on goals)
- Clustering analysis (group similar foods)
- What-if analysis (meal planning scenarios)
- Nutritional gap analysis

**Phase 3: Interactive Features**
- Meal builder (combine foods, see total nutrition)
- Goal tracking (daily calorie/macro targets)
- Favorites/bookmarking system
-  Export custom reports


## 👤 Contact

**Oluwayemisi M. Ojo**

- 📧 Email: oluwayemisi.m.ojo@gmail.com
- 💼 LinkedIn: [https://www.linkedin.com/in/oluwayemisi-ojo-31864b35b/]
- 🐙 GitHub: [github.com/forlarweh]
- 🌐 Portfolio: 
- 📍 Location: Ibadan, Oyo State, Nigeria

**Available for:**
- Full-time Data Analyst roles
- Power BI consulting projects
- Freelance dashboard development
- Data visualization projects

NB: While this is a portfolio project, suggestions and feedback are welcome!

*Last Updated: January, 2026*

</div>