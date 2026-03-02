🛒 Instacart Market Basket Analysis: "Fill that Cart!"

📝 Project Overview
This project focuses on performing a comprehensive Data Preprocessing and Exploratory Data Analysis (EDA) on Instacart's open dataset. Instacart is a grocery delivery platform where users can order groceries via an app, similar to Uber Eats or DoorDash.

The goal was to clean, transform, and analyze over 4.5 million rows of transaction data to uncover patterns in consumer behavior, such as peak ordering hours, reorder rates, and popular product categories.

🛠️ Tech Stack
Language: Python 3.x

Libraries: Pandas, Matplotlib

Tools: Jupyter Notebook

📂 Dataset Architecture
The analysis integrates five distinct datasets:

instacart_orders.csv: Detailed order logs (ID, User, Day/Hour, Days since prior order).

products.csv: Catalog of unique products.

order_products.csv: Item-level details for each order (Cart add order, Reorder status).

aisles.csv: Store aisle categories.

departments.csv: High-level product departments.

🚀 Key Data Challenges & Solutions
During the Preprocessing phase, several critical issues were addressed:

1. Data Cleaning & Integrity
Handling Large Scale Data: Optimized the loading process by identifying ; as the correct delimiter.

Duplicate Removal: Identified and removed 15 full duplicate rows in the orders table. Interestingly, no duplicates were found in the item-level table because a single order ID can legitimately contain multiple products.

2. Missing Value Imputation
Product Names: Found 1,258 missing product names. Through cross-referencing aisle_id (100) and department_id (21), I discovered these were linked to a "Missing/Unknown" category. I filled these with the string "Unknown" to maintain data integrity for the analysis.

Logistics Insights: Analyzed null values in days_since_prior_order and concluded they represent first-time customers (no prior order history).

3. Exploratory Insights
Night Owls: Discovered that very few people place orders on Wednesday early mornings (2 AM), identifying a clear "low-traffic" window for logistics planning.

Cart Dynamics: Analyzed the add_to_cart_order to understand which products are "priority" items for shoppers.

📊 Visualizations (Preview)
The project includes visualizations that answer:

How long do people wait before placing another order?

<img width="589" height="455" alt="image" src="https://github.com/user-attachments/assets/52d28510-ec59-41c1-aec8-10d5991a953e" />


Orders by the hour on Wednesdays and Saturdays.

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/6cfc18e0-d61b-49fc-8072-9589688607f1" />


HoTop 20 most repurchased products.

<img width="589" height="621" alt="image" src="https://github.com/user-attachments/assets/659057d1-3504-42e8-a8bb-cd309a55cb02" />




📈 Key Insights & Conclusions

1. Consumer Behavior & Peak Hours
The data reveals a clear "Goldilocks Zone" for grocery shopping. Orders start to surge at 9:00 AM and peak between 10:00 AM and 4:00 PM.

Business Impact: For a logistics team, this means staffing and delivery fleet capacity must be at 100% during this 6-hour window to avoid delivery delays.

2. The "First-Timer" Segment
I identified that the missing values in days_since_prior_order were not data errors, but New Customers (Order #1).

Data Insight: Approximately 6% of the dataset represents first-time users.

Business Strategy: This is a huge opportunity for "Retention Marketing." Instacart should target these specific user_ids with a discount for their second order to build loyalty.

3. Inventory & Catalog Integrity
During the cleaning process, I discovered that Aisle 100 and Department 21 were "black holes" for data (labeled as "Missing" or "Unknown").

Technical Conclusion: While small in percentage, these 1,258 products lack proper categorization.

Action Plan: I recommend a "Catalog Audit" to re-classify these items, as they currently cannot be targeted in specific aisle-based promotions.

4. Reorder Dynamics (Market Basket)
By analyzing add_to_cart_order, we can see which products are "Mindshare Leaders."

Observation: Products added to the cart first have a higher reorder rate.

E-commerce Tip: Staples like milk, eggs, and bananas are usually the first items added. Placing these on the app's home screen speeds up the "checkout" process and increases conversion rates.
