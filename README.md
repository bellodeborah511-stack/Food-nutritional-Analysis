# FOOD NUTRITION DATA ANALYSIS

<img width="1200" height="966" alt="food image" src="https://github.com/user-attachments/assets/d4d73306-862d-4cbd-92cc-c8ef77cf4356" />

### An Exploratory Analysis of Food Nutritional Values Using Microsoft Excel and Power BI

**Data Analysis | Data Cleaning | PivotTables | Data Visualization | Dashboard Development**

---

## 1. PROJECT INTRODUCTION

Food nutrition data provides useful information about the nutritional composition of different food items. Understanding the variation in nutritional values can help identify foods with higher or lower levels of specific nutrients and reveal differences between food categories.

This project focuses on analysing a Food Nutrition Dataset containing 205 food records. The aim was to explore the nutritional composition of different food items by examining their calorie, protein, carbohydrate, fat and iron values.

The project involved data preparation, cleaning, analysis and visualization using Microsoft Excel and Microsoft Power BI. Excel was used to organize the dataset, perform PivotTable analysis, calculate nutritional summaries and create charts. Power BI was used to develop a visual dashboard for presenting the analytical findings.

Through this project, I transformed raw food nutrition data into meaningful insights by answering five analytical questions and presenting the results through dashboards.

## 2. PROJECT OVERVIEW

The Food Nutrition Data Analysis project examines nutritional values across 205 food records to identify patterns, compare food items and determine differences in nutritional composition.

The analysis focused on five major nutritional variables:

- Calories
- Protein
- Carbohydrates
- Fat
- Iron

The project was completed in two major stages:

**Microsoft Excel:** Data preparation, cleaning, PivotTable analysis, calculations, charts and dashboard development.

**Microsoft Power BI:** Dashboard creation, KPI presentation, data visualization and interactive filtering.

The final output included an Excel workbook containing the cleaned dataset, analytical worksheets, interpretations, executive summary and dashboard, alongside a Power BI report.

## 3. PROJECT OBJECTIVES

The objectives of this project were to:

1. Identify food items with the highest and lowest calorie values.
2. Determine food items with the highest and lowest protein values.
3. Identify food categories with the highest average carbohydrate content.
4. Determine food items with the highest and lowest fat values.
5. Identify food items with the highest iron content.
6. Calculate overall average nutritional values across the dataset.
7. Present the findings using charts, KPI indicators and dashboards.
8. Develop practical data analysis and visualization skills.

## 4. PROJECT QUESTIONS

The analysis was guided by the following five questions:

**Question 1:** Which food items have the highest and lowest calorie values?

**Question 2:** Which food items contain the highest and lowest protein values?

**Question 3:** Which food categories have the highest average carbohydrate content?

**Question 4:** Which food items contain the highest and lowest fat values?

**Question 5:** Which food items have the highest iron content?

These questions determined the calculations, PivotTable configurations and visualizations used throughout the project.

## 5. DATASET DESCRIPTION

The dataset contains 205 food records and eight columns describing food items and their nutritional composition.

| Column | Description |
|---|---|
| food_name | Name of the food item |
| category | Food category |
| calories | Calorie content |
| protein | Protein content |
| carbs | Carbohydrate content |
| fat | Fat content |
| iron | Iron content |
| vitamin_c | Vitamin C content |

The food_name and category columns were used to identify and group food records, while the nutritional columns provided the numerical values required for analysis.

Although the dataset contained eight columns, the main analytical focus was on calories, protein, carbohydrates, fat and iron.

## 6. TOOLS AND TECHNOLOGIES

### Microsoft Excel

Excel was used for data preparation, analysis and visualization.

The activities performed included:

- Data inspection and cleaning.
- Organizing the cleaned dataset into a structured Excel table.
- Creating PivotTables.
- Applying Maximum, Minimum and Average calculations.
- Sorting and comparing nutritional values.
- Creating analytical charts.
- Developing an Excel dashboard.
- Organizing KPI and dashboard data.
- Preparing interpretations and an executive summary.

### Microsoft Power BI

Power BI was used to create a visual report of the food nutrition analysis.

The activities included:

- Working with the food nutrition dataset.
- Creating KPI card visuals.
- Developing clustered bar charts.
- Adding a slicer for interactive filtering.
- Organizing dashboard text elements.
- Presenting nutritional information in a visual reporting format.

## 7. DATA CLEANING AND PREPARATION

The dataset was first inspected to understand its structure, columns and nutritional fields.

Data preparation was carried out before the main analysis to ensure that the dataset was organized and suitable for calculations.

The process involved:

1. Reviewing the original dataset.
2. Identifying the relevant columns required for analysis.
3. Inspecting the nutritional fields and food categories.
4. Preparing the cleaned dataset in Excel.
5. Organizing the cleaned records into a structured Excel table named `Food_Nutrition_Dataset`.
6. Making the prepared data available for PivotTable analysis and visualization.

The cleaned dataset was stored in the `FOOD NUTRITION CLEANED DATASET` worksheet.

The prepared data contained 205 food records and eight columns.

## 8. DATA ANALYSIS AND METHODOLOGY

Microsoft Excel PivotTables were used to summarize and analyse the nutritional data.

The analysis involved selecting the appropriate fields, applying summary calculations and sorting the results to identify important findings.

### PivotTable Methodology

| Project Question | Rows Field | Values Field | Summary Calculation |
|---|---|---|---|
| Calorie analysis | food_name | calories | Maximum and Minimum |
| Protein analysis | food_name | protein | Maximum and Minimum |
| Carbohydrate analysis | category | carbs | Average |
| Fat analysis | food_name | fat | Maximum and Minimum |
| Iron analysis | food_name | iron | Maximum |

### Analysis Process

**1. PivotTable Creation**

The cleaned dataset was selected as the source for the PivotTables.

**2. Field Selection**

The food_name field was used to compare individual food items, while category was used to group foods for carbohydrate analysis.

**3. Value Field Settings**

The nutritional fields were added to the Values section.

The summary calculations were adjusted according to each question:

- Maximum: To identify the highest nutritional values.
- Minimum: To identify the lowest nutritional values.
- Average: To calculate average carbohydrate content across food categories.

**4. Sorting and Comparison**

The summarized results were sorted and compared to identify the highest and lowest values and the food categories with the highest average carbohydrate content.

**5. Visualization**

The PivotTable results were used to create charts for easier comparison and presentation.

## 9. ANALYSIS, RESULTS AND INTERPRETATION

### QUESTION 1: CALORIE ANALYSIS

**Which food items have the highest and lowest calorie values?**

**Methodology:**

A PivotTable was created using food_name in the Rows section and calories in the Values section. Maximum and Minimum calculations were applied to identify the highest and lowest calorie values.

**Top Food Items with the Highest Calories**

| Food Item | Calories |
|---|---:|
| Garlic bread, frozen | 1,460 |
| Fast foods, breadstick, soft, prepared with garlic and parmesan cheese | 1,430 |
| PIZZA HUT, breadstick, parmesan garlic | 1,430 |
| Mango, dried, sweetened | 1,340 |
| Blueberries, dried, sweetened | 1,330 |
| Muffins, blueberry, toaster-type | 1,310 |
| Bread, potato | 1,120 |
| Pears, dried, sulfured, uncooked | 1,100 |
| Croissants, apple | 1,060 |
| Toppings, strawberry | 1,060 |

**Lowest Calorie Food Items**

| Food Item | Calories |
|---|---:|
| Tomatoes, red, ripe, canned, packed in tomato juice | 16 |
| Soup, tomato | 19 |
| Tomatoes, raw | 20 |
| Tomato juice cocktail | 22 |
| Grape juice drink, light | 23 |
| Strawberry juice, 100% | 23 |
| Pepper, banana, raw | 27 |
| Peppers, banana, raw | 27 |
| Tomatoes, grape, raw | 27 |
| Onions, green, raw | 32 |

**Key Finding:**

Garlic bread, frozen recorded the highest calorie value of 1,460, while tomatoes, red, ripe, canned, packed in tomato juice recorded the lowest value of 16.

**Interpretation:**

The results show considerable variation in calorie content across the food records. Some food items recorded substantially higher calorie values than others.

### QUESTION 2: PROTEIN ANALYSIS

**Which food items contain the highest and lowest protein values?**

**Methodology:**

A PivotTable was created using food_name in the Rows section and protein in the Values section. Maximum and Minimum calculations were applied to identify the highest and lowest protein values.

**Top Food Items with the Highest Protein Values**

| Food Item | Protein |
|---|---:|
| HORMEL ALWAYS TENDER, Pork Loin Filets, Lemon Garlic-Flavored | 17.80 |
| Orange chicken | 14.46 |
| Sun-dried tomatoes | 14.11 |
| Bread, potato | 12.50 |
| Fast foods, breadstick, soft, prepared with garlic and parmesan cheese | 12.20 |
| PIZZA HUT, breadstick, parmesan garlic | 12.20 |
| Pork with chili and tomatoes | 11.64 |
| Shrimp in garlic sauce, Puerto Rican style | 11.56 |
| Garlic bread, with melted cheese, from fast food / restaurant | 11.41 |
| Roll, garlic | 10.84 |

**Lowest Protein Values**

Several food items recorded a protein value of 0.00, including:

- Beverages, carbonated, grape soda.
- Beverages, carbonated, orange.
- Beverages, grape drink, canned.
- Beverages, grape juice drink, canned.
- Beverages, V8 SPLASH Juice Drinks, Mango Peach.
- Blueberry syrup.
- Strawberry drink syrup.

**Key Finding:**

HORMEL ALWAYS TENDER, Pork Loin Filets, Lemon Garlic-Flavored recorded the highest protein value of 17.80, while the lowest recorded value was 0.00.

**Interpretation:**

The results indicate that protein content varies across the food records. Some items recorded relatively high protein values, while others had no recorded protein content in the dataset.

### QUESTION 3: CARBOHYDRATE ANALYSIS

**Which food categories have the highest average carbohydrate content?**

**Methodology:**

A PivotTable was created with category in the Rows section and carbs in the Values section.

The Value Field Settings were changed from Sum to Average to calculate the average carbohydrate content for each category.

The results were sorted in descending order to identify the categories with the highest average carbohydrate values.

**Top Food Categories by Average Carbohydrate Content**

| Food Category | Average Carbohydrates |
|---|---:|
| Dried fruits | 70.51 |
| Jams, syrups, toppings | 67.44 |
| Tortilla, corn, other chips | 60.82 |
| Snacks | 58.40 |
| Potato chips | 55.02 |
| Rolls and buns | 51.92 |
| Sweets | 46.25 |
| Baked Products | 42.82 |
| Yeast breads | 42.41 |
| Restaurant Foods | 41.00 |

**Key Finding:**

Dried fruits recorded the highest average carbohydrate content of 70.51, followed by Jams, syrups, toppings with 67.44.

**Interpretation:**

The results show that average carbohydrate content differs across food categories. Dried fruits recorded the highest average value among the categories in the dataset.

### QUESTION 4: FAT ANALYSIS

**Which food items contain the highest and lowest fat values?**

**Methodology:**

A PivotTable was created using food_name in the Rows section and fat in the Values section.

Maximum and Minimum calculations were applied to identify the food items with the highest and lowest fat values.

**Top Food Items with the Highest Fat Values**

| Food Item | Fat |
|---|---:|
| Garlic sauce | 74.02 |
| Onion dip, regular | 35.77 |
| Bacon and tomato dressing | 35.00 |
| Potato sticks, flavored | 34.06 |
| Potato chips, NFS | 33.98 |
| Potato chips, plain | 33.98 |
| Banana chips | 33.60 |
| Snacks, banana chips | 33.60 |
| Sweet potato chips | 32.19 |
| Potato chips, unsalted | 30.30 |

**Lowest Fat Values**

Several food items recorded a fat value of 0.00, including:

- Beverages, carbonated, grape soda.
- Beverages, carbonated, orange.
- Beverages, grape drink, canned.
- Beverages, grape juice drink, canned.
- Beverages, OCEAN SPRAY, Cran Grape.
- Beverages, V8 SPLASH Juice Drinks, Mango Peach.
- Blueberry syrup.
- Marmalade, orange.

**Key Finding:**

Garlic sauce recorded the highest fat value of 74.02, while the lowest recorded value was 0.00.

**Interpretation:**

The analysis revealed considerable differences in fat content across the food records. Garlic sauce had the highest recorded value, while several other items recorded zero fat.

### QUESTION 5: IRON ANALYSIS

**Which food items have the highest iron content?**

**Methodology:**

A PivotTable was created using food_name in the Rows section and iron in the Values section.

The Maximum calculation was selected to identify the food items with the highest iron content.

**Top Food Items with the Highest Iron Values**

| Food Item | Iron |
|---|---:|
| Sun-dried tomatoes | 9.09 |
| PIZZA HUT, breadstick, parmesan garlic | 4.65 |
| Fast foods, breadstick, soft, prepared with garlic and parmesan cheese | 4.65 |
| Onion flavored rings | 3.72 |
| Roll, garlic | 3.71 |
| Bread, sweet potato, toasted | 3.45 |
| Bread, onion, toasted | 3.41 |
| Bread, sweet potato | 3.14 |
| Bread, onion | 3.11 |
| Garlic bread, from frozen | 3.05 |

**Key Finding:**

Sun-dried tomatoes recorded the highest iron value of 9.09 among the food records.

**Interpretation:**

The analysis identified sun-dried tomatoes as the food item with the highest recorded iron content in the dataset.

## 10. EXCEL DASHBOARD DEVELOPMENT

After completing the analytical calculations, Microsoft Excel was used to create charts and organize the findings into a dashboard.

The workbook was structured into separate worksheets to make the analysis organized and easy to follow.

### Excel Workbook Structure

| Worksheet | Purpose |
|---|---|
| PROJECT QUESTIONS | Contains the five analytical questions |
| FOOD NUTRITION CLEANED DATASET | Contains the prepared dataset |
| ANALYSIS | Contains PivotTables and analytical charts |
| INTERPRETATION | Explains the results of the five questions |
| EXECUTIVE SUMMARY | Presents the project purpose, findings and recommendations |
| DASHBOARD | Presents the visual summary of the analysis |
| KPI DATA | Contains the key performance indicators |
| DASHBOARD DATA | Organizes summarized data used for dashboard visuals |

### Excel Charts

Eight charts were created on the ANALYSIS worksheet to support the five analytical questions.

The charts covered:

1. Highest calorie values.
2. Lowest calorie values.
3. Highest protein values.
4. Lowest protein values.
5. Highest average carbohydrate categories.
6. Highest fat values.
7. Lowest fat values.
8. Highest iron values.

### Excel Dashboard

A separate DASHBOARD worksheet was developed to bring the major findings together.

The dashboard contained eight charts covering the calorie, protein, carbohydrate, fat and iron analyses.

The dashboard was designed to make the findings easier to compare and understand.

The KPI DATA and DASHBOARD DATA worksheets were also used to organize the numerical summaries and chart information.

## 11. POWER BI DASHBOARD DEVELOPMENT

Microsoft Power BI was used to develop a dashboard for presenting the food nutrition analysis in a visual reporting format.

The report included several visual elements designed to communicate the nutritional information clearly.

### KPI Cards

Card visuals were used to display key numerical indicators from the dataset.

These cards provide a quick overview of important nutritional measures.

### Clustered Bar Charts

Clustered bar charts were used to compare nutritional values across food items and categories.

These charts support the visual presentation of the analysis and make differences between records easier to identify.

### Slicer

A slicer was included to provide interactive filtering within the report.

This allows users to explore the available information using the selected filter field.

### Text Elements

Text elements were included to organize the report and support the presentation of the dashboard.

### Dashboard Purpose

The Power BI dashboard provides a visual reporting environment for exploring and communicating the results of the food nutrition analysis.

It complements the Excel workbook by presenting key indicators and comparisons through dashboard visuals.

## 12. KEY PERFORMANCE INDICATORS

The following indicators were calculated from the 205 food records in the Excel workbook.

| KPI | Result |
|---|---:|
| Total Food Records | 205 |
| Average Calories | 243.79 |
| Average Protein | 2.85 |
| Average Carbohydrates | 25.57 |
| Average Fat | 6.02 |
| Average Iron | 0.85 |

These indicators provide an overall summary of the nutritional values in the dataset.

They were organized in the KPI DATA worksheet and used to support the project's summary reporting.

## 13. KEY INSIGHTS

The analysis produced the following major findings:

- Garlic bread, frozen recorded the highest calorie value of 1,460.
- Tomatoes, red, ripe, canned, packed in tomato juice recorded the lowest calorie value of 16.
- HORMEL ALWAYS TENDER, Pork Loin Filets, Lemon Garlic-Flavored recorded the highest protein value of 17.80.
- Several food items recorded a minimum protein value of 0.00.
- Dried fruits recorded the highest average carbohydrate content of 70.51.
- Garlic sauce recorded the highest fat value of 74.02.
- Several food items recorded a minimum fat value of 0.00.
- Sun-dried tomatoes recorded the highest iron value of 9.09.

Overall, the findings demonstrate that nutritional values vary across the food items and categories included in the dataset.

## 14. RECOMMENDATIONS

Based on the analysis, the following recommendations are suggested:

1. Nutritional information should be considered when comparing different food items.
2. Food categories should be examined individually to understand variations in their nutritional composition.
3. Further analysis can be conducted to explore relationships between calories, protein, carbohydrates, fat and iron.
4. Nutritional datasets should be reviewed and updated to support reliable analysis.
5. Interactive dashboards can be used to make nutritional information easier to explore and communicate.

## 15. CONCLUSION

The Food Nutrition Data Analysis project demonstrates the application of Microsoft Excel and Microsoft Power BI in transforming raw data into meaningful analytical insights.

Using a dataset of 205 food records, the project examined calorie, protein, carbohydrate, fat and iron values through five analytical questions.

Excel PivotTables were used to calculate maximum, minimum and average nutritional values, while charts and dashboards were developed to present the findings.

Power BI was used to create a visual reporting dashboard containing KPI cards, clustered bar charts, text elements and an interactive slicer.

The project provided practical experience in data preparation, PivotTable analysis, numerical comparison, data visualization, dashboard development and analytical interpretation.

It also demonstrated the importance of using appropriate analytical methods and visual tools to communicate findings effectively.

## 16. SKILLS DEMONSTRATED

Through this project, I developed and applied the following skills:

- Data inspection and preparation
- Data cleaning
- Microsoft Excel
- PivotTable creation and configuration
- Maximum, Minimum and Average calculations
- Data sorting and comparison
- Data analysis and interpretation
- Excel chart creation
- Excel dashboard development
- Microsoft Power BI
- KPI development and visualization
- Clustered bar chart development
- Interactive dashboard development
- Analytical reporting
- Data visualization


**FOOD NUTRITION DATA ANALYSIS PROJECT**

*Turning raw data into meaningful insights.*

**Tools Used:** Microsoft Excel | Microsoft Power BI

**Project Focus:** Data Analysis and Visualization

