# 📊 Marketing Campaign — End-to-End Data Mining Project

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Developed%20in-Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Typst](https://img.shields.io/badge/Report-Typst-239DAD?style=for-the-badge&logo=typst&logoColor=white)
![Timeline](https://img.shields.io/badge/Timeline-Oct%2013%20--%20Dec%2023%2C%202026-2ea44f?style=for-the-badge)
![Reports](https://img.shields.io/badge/Reports-Arabic%20%26%20English%20PDF-8957e5?style=for-the-badge)

> **University of Misurata — Faculty of Information Technology**  
> **Course:** Data Mining  
> **Student:** Maoyed Atim Aqila Aljaidi (`09231196`)  
> **Supervised by:** Dr. Abu Bakr Al-Bayoudi  

---

> [!NOTE]
> **Development Workflow & Commit History Notice:**  
> All iterative code development, experiments, and weekly lecture updates were executed directly inside **Google Colab** between **October 13, 2026** and **December 23, 2026**, rather than via incremental GitHub commits. This repository serves as the final structured archive hosting both notebook versions and the final report PDFs (Arabic & English). The authentic weekly progression is documented via the **Google Colab Revision History** screenshot in the [Revision History](#revision-history) section below.

---

## 🎯 Project Overview & Business Objectives

This project transforms raw customer records (`marketing_campaign.csv` — **2,215** cleaned customer profiles) into actionable marketing intelligence through a complete Data Mining pipeline covering clustering, classification, neural networks, class imbalance handling, and association rule mining:

1. **Customer Segmentation (Clustering):** Group customers into distinct behavioral segments based on `Income` and `Total_Spending` using K-Means++ and scientifically validate the optimal cluster count (`K=5`) via Chapter 7 validity metrics.
2. **Predictive Modeling & Targeting (Classification):** Train and compare Decision Trees (`Hunt's Flow`, `ID3`, `C4.5`) and Artificial Neural Networks (`ANN`) to classify customer segments, while addressing severe class imbalance in campaign `Response` prediction.
3. **Market Basket & Cross-Selling (Association Analysis):** Apply the `Apriori` algorithm (Chapter 6) to uncover high-confidence product bundles and demographic purchasing patterns.

---

## 🗂️ Repository Structure & Project Versions

This repository preserves **two notebook files** alongside the final academic report available in **both Arabic and English**:

```text
marketing-campaign-ml-analysis-data-mining/
├── marketing_campaign.csv                  # Original dataset (2,240 raw / 2,215 cleaned records)
├── Marketing_Campaign_Report.pdf           # Final academic report — Arabic version (compiled with Typst)
├── Marketing_Campaign_Report_EN.pdf        # Final academic report — English version (compiled with Typst)
├── marketing_campaign_pro_explained.ipynb  # Final refined & explained Google Colab notebook
├── untitled1.ipynb                         # Earlier / working notebook version
└── README.md                               # Full project documentation                              # Full project documentation
```

> **📄 Available Report Editions:**
> - **English Edition:** [`Marketing_Campaign_Report_EN.pdf`](./Marketing_Campaign_Report_EN.pdf) — Complete English translation mirroring the Arabic report (recommended for international reviewers & portfolio browsing).
> - **Arabic Edition:** [`Marketing_Campaign_Report.pdf`](./Marketing_Campaign_Report.pdf) — Original Arabic academic submission.

| Aspect | Earlier Draft (`V1`) | Final Submission (`V2` / Arabic & English PDFs) |
| :--- | :--- | :--- |
| **Clustering Validation** | Applied K-Means (`K=5`) based on visual segmentation | Added **Chapter 7 Cluster Validity** (`Elbow SSE` & `Silhouette Coefficient`) with mathematical vs. business trade-off justification |
| **Association Rules** | Not yet integrated | Added **Chapter 6 Apriori Analysis** (`max_len=3`, filtered misleading majority classes) uncovering 8 high-lift marketing rules |
| **Report Framing** | Technical draft documenting lecture progress | Formal academic report with clear **Business Objectives**, **6 Actionable Recommendations**, and executive polish in Typst |
| **Structure & Accuracy** | Preliminary findings & draft labels | Verified mathematical consistency across all figures, tables, and conclusions |

---

## 📅 Project Timeline & Methodology (Oct 13 – Dec 23, 2026)

Every phase was built progressively week-by-week alongside course lectures:

| Date (2026) | Phase | Techniques & Key Results |
| :--- | :--- | :--- |
| **Oct 13** | **EDA & Data Cleaning** | Removed missing `Income` values & outliers (`Income > 200k`, `Age > 100`); engineered `Age` (mean `46.1`) & `Total_Spending` (mean `$607.3`) across 2,215 records. |
| **Oct 20** | **Customer Clustering** | Standardized features (`StandardScaler`) and segmented customers into **5 clusters (`K=5`)** using `K-Means++` (from Economy `C2` to VIP `C1`). |
| **Oct 27 – Nov 3** | **Decision Trees** | Compared 3 trees (`max_depth=4`): **ID3 (Entropy)** led with **91.42%** accuracy, vs. **Hunt's Flow** & **C4.5 (Pruned)** at **89.84%**. |
| **Nov 10 – Nov 17** | **Feature Engineering & CV** | Added `Spending_Ratio` & `Financial_Index` boosting accuracy by ~4% (**ID3 → 95.26%**, **Hunt's/C4.5 → 94.36%**); applied `Education` binarization & **5-Fold CV** (`90.38% ± 1.72%`). |
| **Nov 30 – Dec 2** | **Neural Networks (ANN)** | Benchmarked 1-, 2-, and 3-layer `MLPClassifier` architectures; 1-Layer `(32,)` & 2-Layer `(64, 32)` achieved **99.55%** test accuracy (**99.68%** CV) via smooth non-linear boundaries. |
| **Dec 8** | **Imbalanced Data & ROC** | Handled skewed campaign `Response` (376 No vs. 67 Yes in test set) via training-only **Oversampling**: `True Positives` jumped **9 → 36**, `Recall` **0.13 → 0.54**, `F1` **0.23 → 0.32**, `AUC` **0.66 → 0.68**. |
| **Dec 15** | **Association Rules (Ch. 6)** | Discretized & binarized features; applied `Apriori` (`max_len=3`). Top rules: `High_Income + Response_Yes → Meat` (`Conf: 100%, Lift: 2.00`) & `Fish + High_Income → Meat` (`Sup: 26.2%, Conf: 98.5%, Lift: 1.97`). |
| **Dec 19 – Dec 20** | **Cluster Validity (Ch. 7)** | Revisited Oct 20 clustering after Chapter 7 lectures; validated `K=5` via **Elbow SSE** (`~560`) and **Silhouette Coefficient** (`~0.405`), proving it balances cohesion with marketing utility. |
| **Dec 23** | **Final Polish & Archiving** | Finalized notebook revisions, pinned final versions, and compiled both Arabic & English Typst reports for GitHub submission. |

---

## 💡 Key Takeaways & What I Learned

Working through this dataset end-to-end across a full semester provided practical lessons beyond textbook theory:

- **Mathematical Optimum ≠ Business Optimum:** In Cluster Validity (Chapter 7), `K=2` achieved the highest Silhouette score (`0.59`), yet dividing customers into just two broad groups offers little marketing value. Choosing `K=5` at the Elbow point provided actionable granularity while maintaining solid cohesion (`0.405`).
- **Accuracy Can Be Deeply Misleading:** On the imbalanced `Response` target, an **86% accuracy** model sounded strong on paper but missed **58 out of 67** actual buyers (`Recall = 13%`). Applying `Oversampling` strictly to the training split (avoiding *data leakage*) quadrupled true buyer detection (`9 → 36`) — proving that marketing models must optimize for **Recall, F1, and ROC-AUC**.
- **Why Feature Engineering & ANNs Outperformed Axis-Aligned Trees:** K-Means creates diagonal Voronoi boundaries in 2D space. Raw Decision Trees only split orthogonally (plateauing at ~91%), combining ratio/index features helped them approximate diagonal splits (`95.26%`), and ANNs naturally formed smooth oblique boundaries reaching `99.55%`.
- **More Complexity Isn't Always Better:** Expanding the ANN from 2 hidden layers to 3 layers `(128, 64, 32)` slightly reduced accuracy (`99.55% → 99.10%`), demonstrating the importance of matching model capacity to dataset complexity.
- **Filtering Trivial Rules in Apriori:** Raw association mining on real datasets easily gets flooded by dominant negative labels (like `Response_No`). Restricting rule length (`max_len=3`) and pruning trivial items was essential to surface genuinely profitable cross-selling bundles.

---

<a id="revision-history"></a>
## 🕒 Google Colab Revision History

Since all weekly coding milestones were executed in Google Colab, the screenshot below documents the chronological revision history from **October 13** through **December 23, 2026**:

<img width="1344" height="756" alt="Google Colab Revision History (Oct 13 - Dec 23, 2026)" src="https://github.com/user-attachments/assets/2ed15920-9c8b-4ee1-852f-d97b5bf6378e" />

---

## 🛠️ Tech Stack

- **Data Processing & Analysis:** `Python`, `Pandas`, `NumPy`
- **Machine Learning & Mining:** `Scikit-Learn`, `mlxtend` (Apriori & Association Rules)
- **Visualization:** `Matplotlib`, `Seaborn`
- **Environment & Reporting:** `Google Colab`, `Typst`

---

## 📬 Contact

**Maoyed Aljaidi** — Faculty of Information Technology, University of Misurata  
GitHub: [@maoyed](https://github.com/maoyed)
