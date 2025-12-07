# **Project Deliverable – Classification, Clustering & Pattern Mining**

### *MSCS 634 – Data Mining & Machine Learning*

This project applies several core data mining techniques to the **Online Retail II** dataset, including classification, clustering, hyperparameter tuning, and association rule mining. The goal was to explore how different models behave on transactional retail data and to extract meaningful business insights that could support real-world decision-making.

---

## ## **1. Classification Models**

Two classification models were developed:

* **Decision Tree Classifier**
* **k-Nearest Neighbors (k-NN)**

A binary label was created to identify **high-value transactions** (TotalPrice > 100). After initial testing, hyperparameter tuning was applied to the Decision Tree using **GridSearchCV**, which significantly improved its performance.

**Key insights:**

* The tuned Decision Tree provided clearer separation between high-value and low-value purchases.
* Scaling the numeric features improved k-NN performance, confirming that distance-based models benefit from normalization.
* The confusion matrix and ROC curve helped identify where misclassifications were happening, especially borderline cases near the cutoff value.

**Evaluation outcomes included:**

* Accuracy
* F1-score
* Confusion matrix visualization
* ROC curve and AUC

These metrics helped identify how well the model generalized to unseen transactions.

---

## **2. Clustering Analysis**

A **K-Means clustering** model (k = 3) was developed using scaled `Quantity` and `Price` features.

**Cluster patterns observed:**

* One cluster grouped low-quantity, low-price purchases (simple or routine transactions).
* Another cluster captured high-quantity or high-price transactions (bulk or premium orders).
* A middle cluster represented moderately priced, mid-quantity purchases.

**Why this matters:**

* Retailers can segment customers into behavioral groups.
* Helps identify which customer segments contribute most to revenue.
* Supports marketing decisions such as tailored promotions and product recommendations.

Clustering provided an unsupervised view of shopping patterns and revealed natural groupings in the data without any labels.

---

## **3. Association Rule Mining**

Using the **Apriori** algorithm, frequent itemsets and association rules were extracted from the invoice–item matrix.

**Insights from association rules:**

* Certain items commonly appeared together within the same transaction.
* High-confidence rules pointed to reliable cross-selling opportunities.
* Lift values helped identify product combinations that occurred more often than expected by chance.

**Real-world applications:**

* Recommender systems
* Product bundling strategies
* Inventory placement optimization (placing complementary items closer together)

Rules with strong support and confidence highlight stable purchasing relationships that retailers can leverage.

---

## **4. Practical Relevance of Findings**

This project reflects real analytics tasks performed in retail and e-commerce environments:

### **Identifying high-value customers**

Helps focus retention and targeted marketing on customers who bring in most revenue.

###  **Understanding customer segments**

Clustering reveals natural customer types — which is essential for personalization and market strategy.

### **Using purchasing patterns for recommendations**

Association rules are the foundation of “Customers also bought…” systems.

Together, these techniques provide a holistic view of customer behavior, from individual purchase value to group patterns and item-to-item relationships.

---

## **5. Challenges Encountered & How They Were Solved**

### **Challenge 1: Dataset contained nested ZIP files**

* The Online Retail II dataset was packaged as `online_retail_II.csv.zip`, but inside it was a nested ZIP.
* Initial attempts to extract it failed because the CSV was not directly visible.

**Solution:**
Used Python’s `zipfile` module to search inside the zip file, detect CSV names, and read them directly without relying on folder extraction.

---

### **Challenge 2: Column names differed between dataset versions**

Some versions use `UnitPrice` instead of `Price`.

**Solution:**
Added automatic renaming logic:

```python
if "Price" not in df.columns and "UnitPrice" in df.columns:
    df.rename(columns={"UnitPrice": "Price"}, inplace=True)
```

---

### **Challenge 3: Highly skewed transaction values**

Retail transactions varied dramatically, which affected classification boundaries.

**Solution:**
Created the “HighValue” label using a threshold and used tree-based models that handle skewed data effectively.

---

### **Challenge 4: Large item catalog for association rules**

Running Apriori on the full dataset can be slow.

**Solution:**
Applied a reasonable **support threshold** and formed a sparse invoice–item matrix to reduce computation time.

---

## **6. Final Takeaways**

This deliverable combined three essential machine learning approaches:

* **Classification** → understanding and predicting purchase value
* **Clustering** → discovering customer behavior groups
* **Association rules** → identifying item relationships and cross-selling opportunities

Together, these approaches provided a comprehensive view of transactional behavior and demonstrated how machine learning supports real-world retail decision-making.
