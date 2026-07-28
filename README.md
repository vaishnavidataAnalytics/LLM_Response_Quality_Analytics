# 📊 LLM Response Quality, Latency & Failure Analytics
### **An End-to-End SQL & Power BI Analytics Solution for AI System Operations**

---

## 🔗 Connect with Me
* **LinkedIn:** [Vaishnavi Sabale / Profile Link][https://www.linkedin.com/in/vaishnavi-sabale-912a04421/]
* **Project Type:** End-to-End Data Analytics (SQL Data Engineering + Power BI Dashboard Design)
* **Domain:** AI Operations / Generative AI Performance Monitoring

---

## 📌 Executive Summary & Business Problem
Generative AI applications face critical operational challenges including high latency, API cost overruns, model execution failures, and unpredictable user satisfaction (CSAT). 

This project delivers a production-ready **LLM Operations Analytics Platform** designed to:
1. Isolate failing AI models and high retry/regeneration queries (`is_regenerated = 1`).
2. Identify slow-performing prompt categories exceeding SLAs ($>5\text{s}$).
3. Enable QA teams to perform batch-wise inspection on low CSAT responses (Score 1–2).
4. Benchmark individual response speeds against global system baselines using **SQL Window Functions**.
5. Provide C-suite and Product Leadership with an interactive, dark-themed **Power BI Executive Dashboard**.

---

## 🖼️ Power BI Executive Dashboard Preview
<img width="1163" height="640" alt="image" src="https://github.com/user-attachments/assets/04499a90-8a67-4355-be8b-bea9669a1b8c" />


---

## 🛠️ Technical Stack & Methodologies
* **Database & Query Engine:** SQL (PostgreSQL / MySQL)
* **Data Analytical Techniques:** Aggregations (`GROUP BY`, `HAVING`), Sorting & Pagination (`LIMIT` / `OFFSET`), Analytical Window Functions (`AVG() OVER()`, `DENSE_RANK() OVER()`).
* **BI & Visualization:** Power BI Desktop
* **DAX & Data Modeling:** Calculated Measures, Conditional Formatting Rules, Dynamic Filtering, SLA Threshold Flags.
* **UI/UX Design:** Dark Executive Theme (`#1F2937`), Accessible Contrast Ratios, Structured Grid Alignment.

---

## 🔍 Deep-Dive SQL Analytics Engine & Scenario Execution

### Scenario 1: Model Optimization & Failure Identification
**Business Objective:** Identify which specific AI model (GPT-4, Claude, Mistral, Llama) exhibits the highest query regeneration/retry rates and SLA breaches to optimize API routing.
* **Key SQL Techniques:** `GROUP BY model_name`, `COUNT(*)`, Aggregations.

![Model Failure Analysis Output]<img width="1181" height="406" alt="image" src="https://github.com/user-attachments/assets/dc4da9d9-32ca-4c18-adff-41919b19247a" />


---

### Scenario 2: Problematic Prompt Categories
**Business Objective:** Locate prompt domains (e.g., Coding, Math, Summarization) where users suffer poor experiences and high latency.
* **Key SQL Techniques:** Multi-metric grouping with `HAVING` filters for low CSAT ($<2.5$) and high latency ($>5\text{s}$).

![Problematic Categories Output]<img width="577" height="444" alt="image" src="https://github.com/user-attachments/assets/a791f3d1-f9b7-4509-aedd-7c6197b0c796" />


---

### Scenario 3: QA Team Batch Inspection System (Paginated Results)
**Business Objective:** Provide QA and Operations teams with a structured batch-by-batch inspection mechanism to analyze the worst-rated logs (CSAT Scores 1 or 2).
* **Key SQL Techniques:** Sorting with `ORDER BY csat_score ASC` and Pagination with `LIMIT 3 OFFSET x`.

* **Page 1 (First 3 Worst Logs - `OFFSET 0`):**
  ![QA Inspection Page 1]<img width="393" height="464" alt="image" src="https://github.com/user-attachments/assets/98c246ab-cf55-403e-a219-45b576f86fab" />


* **Page 2 (Next 3 Worst Logs - `OFFSET 3`):**
  ![QA Inspection Page 2]<img width="400" height="465" alt="image" src="https://github.com/user-attachments/assets/bca60998-6889-4f17-a167-31884e2dc7f6" />


---

### Advanced Query 1: Baseline Response Time Comparison (`AVG() OVER()`)
**Business Objective:** Benchmark every single prompt execution time against the global system average response latency, enabling System Engineers to flag anomaly slowness.
* **Key SQL Techniques:** Window Function `AVG(latency_seconds) OVER()`.

![Latency Baseline Comparison Output]<img width="590" height="362" alt="image" src="https://github.com/user-attachments/assets/2464ee15-0167-4bee-8bfb-d30367e5b39e" />


---

### Advanced Query 2: Top 2 Worst Performers Per Category (`DENSE_RANK() OVER()`)
**Business Objective:** Extract the top 2 lowest CSAT / highest response time queries within **each** prompt category so engineering teams can prioritize immediate fixes.
* **Key SQL Techniques:** `DENSE_RANK() OVER (PARTITION BY prompt_category ORDER BY csat_score ASC, latency_seconds DESC)`.

<img width="582" height="477" alt="image" src="https://github.com/user-attachments/assets/aea5fb0d-7a22-4065-859e-94fbf51d41ce" />

