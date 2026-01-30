# Attacking Player Clustering in the Premier League

*Data collected: January 2026*

This project uses unsupervised learning to cluster Premier League attackers into different groups (determined by both playstyle and production), using per-90 attacking production and behavioral metrics. The goal is to move beyond traditional position labels and enable more meaningful, role aware comparisons between players. 

---

## Objective

Traditional positions (e.g., winger, striker, attacking midfielder) often fail to capture how attackers actually play. This project aims to group attacking players by **how they contribute on the pitch**, and to use those role-based groupings to analyze relative market valuation. 

---

## Data

* Premier League attacking players
* Per-90 attacking statistics (goals, shots, assists, crosses, offsides, fouls drawn, etc.) and minutes_pct (% of total team minutes for which a given player is on the pitch)
* Transfer market values for valuation comparison

---

## Method

* Players with low minutes/minutes_pct were excluded due to small sample size for stats
* Normalized per-90 attacking metrics and minutes 
* Applied PCA to reduce noise from correlated features and help interpretability
* Used KMeans clustering to identify distinct attacking profiles
* Selected the number of clusters using the elbow method
* Analyzed players **within clusters** using z-scores

2D PCA is used strictly for visualization and interpretation, not for clustering itself.

---

## Results

The model identifies several distinct attacking profiles, including:

* Elite primary scorers - Cluster 6
* Shot-first finishers - Cluster 1
* Advanced creators / connector forwards - Cluster 0
* Assist-first playmakers - Cluster - 3
* Wide, cross-heavy creators - Cluster 2
* Vertical runners - Cluster 5
* Low usage / rotational attackers - Cluster 4

These profiles capture functional roles that often cut across traditional position labels.

---

## Relative Valuation

Within each cluster, player transfer values are analyzed using z-scores to identify players who appear relatively **over or under valued compared to others with similar attacking profiles**.

Because valuation is assessed relative to cluster peers, elite players at the top of a given cluster may appear “overvalued” by design, reflecting their premium market status rather than a negative assessment of quality.

Additionally, some players who are "undervalued" tend to be a bit older. This means that even though their current form suggests they should be valued higher, their actual valuations are held back by their age and lack potentail for future growth. A similar trend can be seen with younger "overvalued" players. 

---

## Visualization

The figure below shows a 2D PCA projection of attacking players:

* **PC1:** Direct Goal Threat (shooting and scoring)
* **PC2:** Attacking Involvement & Playmaking

This visualization helps illustrate how different attacking roles separate along scoring vs. creative dimensions.

![PCA projection of attacking player clusters](images/2dPCA.png)


---

## Data Sources

* Player match and per-90 attacking statistics were sourced from publicly available data on **FBref (Soccer-Reference)**
* Transfer market values sourced from **Transfermarkt**

Data was programmatically collected and processed for educational and analytical purposes. Player names were standardized across sources to enable consistent joins.

---

## Tools

Python, pandas, NumPy, scikit-learn, matplotlib
