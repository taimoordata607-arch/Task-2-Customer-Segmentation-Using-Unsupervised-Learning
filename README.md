# Customer Segmentation Using Unsupervised Learning

## 📌 Project Objective
The goal of this project is to analyze customer demographic and behavioral data to identify distinct segments using unsupervised machine learning. By clustering customers based on their spending habits and income levels, we propose tailored marketing strategies to improve engagement and business efficiency.

---

## 📊 Project Summary
This analysis was performed on a dataset of **200 entries**, integrating numerical features such as Age, Annual Income, and Spending Score with categorical data like Gender, Education, and Marital Status.

### 1. Key Exploratory Findings
* **Spending Behavior**: The 'Spending Score' (1-100) follows a bimodal distribution, showing clear peaks that indicate distinct groups of low, moderate, and high spenders.
* **Income vs. Spending**: Annual income typically ranges between **$40k and $80k**. Interestingly, there is almost no correlation (0.01) between income and spending score, proving that high earners are not always high spenders.
* **Demographic Trends**: 
    * **Age**: A weak negative correlation (-0.33) suggests younger customers generally have higher spending scores.
    * **Gender**: Females tend to have a slightly wider range and a potentially higher median spending score than males.
    * **Marital Status**: Single customers show unique spending patterns compared to married or divorced individuals.

### 2. Technical Implementation
* **Dimensionality Reduction**: Principal Component Analysis (**PCA**) was used to reduce numerical features into two dimensions for better visualization.
* **Clustering Algorithm**: **K-Means Clustering** was applied to identify **five distinct customer segments**.
* **Visualization**: The segments are visualized in 2D space, clearly separated into five color-coded clusters (Red, Blue, Green, Cyan, and Magenta).

---

## 🔍 Customer Segment Profiles & Marketing Strategies
Based on the clustering results, the following profiles and strategies were developed:

### 💎 Cluster 1: High Income, High Spenders (Premium Customers)
* **Characteristics**: High annual income and high spending scores. These are your most valuable customers.
* **Marketing Strategy**: Focus on loyalty programs, exclusive "early access" to new collections, personalized luxury offers, and high-end rewards to maintain their brand loyalty.

### 🛍️ Cluster 2: Low Income, High Spenders (Budget-Conscious Enthusiasts)
* **Characteristics**: Customers with low income but high spending scores. They may be impulse buyers or prioritize specific lifestyle categories.
* **Marketing Strategy**: Offer value-for-money products, frequent discounts, bundle deals, and flexible financing options.

### 🛡️ Cluster 3: High Income, Low Spenders (Careful Spenders / Savers)
* **Characteristics**: High income but low spending scores. They are cautious and likely prioritize saving.
* **Marketing Strategy**: Focus on building trust and demonstrating long-term value. Offer high-quality, durable products with strong guarantees and emphasize the "smart investment" aspect of purchases.

### 🌱 Cluster 4: Low Income, Low Spenders (Frugal / New Customers)
* **Characteristics**: Low income and low spending scores. Often new customers or those with limited disposable income.
* **Marketing Strategy**: Focus on essential needs and introductory low-cost offers. Use clear value propositions and nurture them with informational content to build long-term loyalty.

### ⚖️ Cluster 5: Average Income, Average Spenders (Standard Customers)
* **Characteristics**: Middle-of-the-road income and spending habits.
* **Marketing Strategy**: Use general promotions, seasonal sales, and consistent engagement to keep the brand top-of-mind.

---

## 🛠️ Tech Stack
* **Language**: Python
* **Key Libraries**:
    * `Scikit-Learn` (K-Means, PCA, Preprocessing)
    * `Pandas` & `NumPy` (Data Manipulation)
    * `Matplotlib` & `Seaborn` (Data Visualization)

---

## 🚀 How to Run
1.  **Clone the repo**: `git clone <https://github.com/taimoordata607-arch/Task-2-Customer-Segmentation-Using-Unsupervised-Learning>`
2.  **Install dependencies**: `pip install pandas scikit-learn matplotlib seaborn`
3.  **Run the script**: `python task_2_customer_segmentation_using_unsupervised_learning.py`
