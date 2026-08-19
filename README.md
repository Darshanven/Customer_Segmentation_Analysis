\# Customer Segmentation Analysis



\## Project Overview



This project analyzes customer purchasing behavior and groups customers into meaningful segments using RFM Analysis and K-Means Clustering.



The goal is to identify high-value customers, loyal customers, inactive customers, and other behavioral groups. These insights help businesses improve marketing strategies, customer retention, and personalized offers.



\## Objectives



\* Clean and prepare customer transaction data

\* Analyze customer purchasing behavior

\* Perform RFM Analysis

\* Calculate Recency, Frequency, and Monetary values

\* Segment customers using K-Means Clustering

\* Visualize customer segments

\* Identify high-value and at-risk customers

\* Generate actionable business insights



\## Dataset



Dataset used:



`OnlineRetail.csv`



The dataset contains online retail transaction information such as:



\* Invoice Number

\* Stock Code

\* Product Description

\* Quantity

\* Invoice Date

\* Unit Price

\* Customer ID

\* Country



\## Technologies Used



\* Python

\* Jupyter Notebook

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn

\* Power BI

\* Git and GitHub



\## Project Workflow



```text

Raw Dataset

&#x20;    ↓

Data Cleaning

&#x20;    ↓

Exploratory Data Analysis

&#x20;    ↓

RFM Analysis

&#x20;    ↓

Feature Scaling

&#x20;    ↓

K-Means Clustering

&#x20;    ↓

Customer Segmentation

&#x20;    ↓

Data Visualization

&#x20;    ↓

Business Insights

```



\## RFM Analysis



RFM analysis evaluates customers using three metrics:



\### Recency



Measures how recently a customer made a purchase.



Lower recency values indicate more recent customers.



\### Frequency



Measures how often a customer makes purchases.



Higher frequency indicates stronger customer engagement.



\### Monetary



Measures the total amount spent by a customer.



Higher monetary values indicate higher customer value.



\## Customer Segmentation



K-Means Clustering is used to group customers with similar purchasing behavior.



The RFM features are standardized before clustering to ensure each feature contributes appropriately to the model.



The optimal number of clusters is selected using cluster evaluation techniques such as the Elbow Method and Silhouette Score.



\## Example Customer Segments



The final segments are interpreted based on their RFM characteristics.



| Segment              | Customer Behavior                             |

| -------------------- | --------------------------------------------- |

| High-Value Customers | Recent, frequent, and high-spending customers |

| Loyal Customers      | Frequent purchasers with consistent activity  |

| Potential Customers  | Recent customers with growth potential        |

| At-Risk Customers    | Customers with declining or older purchases   |

| Lost Customers       | Customers with long periods of inactivity     |



The exact cluster names depend on the results produced by the model.



\## Data Visualizations



The project includes visualizations such as:



\* Customer distribution

\* RFM distributions

\* Correlation heatmap

\* Elbow Method plot

\* Silhouette Score analysis

\* Customer cluster distribution

\* RFM cluster comparison

\* Recency vs Monetary analysis

\* Frequency vs Monetary analysis



\## Business Insights



The analysis helps businesses answer questions such as:



\* Who are the most valuable customers?

\* Which customers purchase frequently?

\* Which customers are at risk of becoming inactive?

\* Which customers have high spending potential?

\* Which customer groups need retention campaigns?

\* Which segments should receive personalized offers?



\## Recommended Business Strategies



\### High-Value Customers



\* Provide loyalty rewards

\* Offer exclusive products

\* Provide personalized recommendations

\* Maintain strong customer relationships



\### Loyal Customers



\* Introduce loyalty programs

\* Provide repeat-purchase offers

\* Use personalized promotions



\### Potential Customers



\* Provide introductory offers

\* Recommend relevant products

\* Encourage repeat purchases



\### At-Risk Customers



\* Send re-engagement campaigns

\* Provide limited-time discounts

\* Recommend products based on previous purchases



\### Lost Customers



\* Run win-back campaigns

\* Offer targeted discounts

\* Analyze reasons for customer inactivity



\## Project Structure



```text

Customer-Segmentation-Analysis/

│

├── Dataset/

│   └── OnlineRetail.csv

│

├── Notebook/

│   └── Customer\_Segmentation\_Analysis.ipynb

│

├── Dashboard/

│   └── Customer\_Segmentation\_Dashboard.pbix

│

├── Report/

│   └── Customer\_Segmentation\_Report.pdf

│

└── README.md

```



\## How to Run the Project



\### 1. Clone the Repository



```bash

git clone https://github.com/yourusername/Customer-Segmentation-Analysis.git

```



\### 2. Open the Project



```bash

cd Customer-Segmentation-Analysis

```



\### 3. Install Required Libraries



```bash

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

```



\### 4. Start Jupyter Notebook



```bash

jupyter notebook

```



\### 5. Open the Notebook



Open:



```text

Notebook/Customer\_Segmentation\_Analysis.ipynb

```



Run the notebook cells from top to bottom.



\## Dashboard



A customer segmentation dashboard is created to present the analysis in an interactive format.



The dashboard focuses on:



\* Total customers

\* Customer segments

\* Revenue

\* Purchase frequency

\* Customer recency

\* Segment distribution

\* Customer value analysis



\## Key Outcomes



This project demonstrates how machine learning and customer analytics can be used to:



\* Understand customer behavior

\* Identify valuable customer groups

\* Detect inactive customers

\* Improve customer retention

\* Support targeted marketing decisions

\* Build data-driven business strategies



\## Future Improvements



\* Add customer lifetime value prediction

\* Apply advanced clustering techniques

\* Build an automated customer scoring system

\* Add real-time customer segmentation

\* Develop a web-based analytics dashboard

\* Use predictive models for customer churn



\## Author



Darshan Venkatesh Daivadnya



Data Science Engineering Student



Moodlakatte Institute of Technology, Kundapura



\## License



This project is created for educational and portfolio purposes.



"# Customer_Segmentation_Analysis" 
