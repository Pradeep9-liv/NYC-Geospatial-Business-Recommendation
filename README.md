# 🗺️ Finding Underserved Areas for Tobacco Retail Dealers in NYC using Geospatial Analytics

```{=html}
<p align="center">
```
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-KMeans-F7931E?logo=scikitlearn)
![Folium](https://img.shields.io/badge/Folium-Interactive%20Maps-success)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

```{=html}
</p>
```
> **Leveraging Geospatial Analytics, Machine Learning, and Demographic
> Data to Identify Potential Business Expansion Opportunities in New
> York City.**

------------------------------------------------------------------------

# 📌 Executive Summary

Selecting the right retail location is a critical business decision.
This project demonstrates an end-to-end geospatial analytics workflow
that combines NYC business license data with demographic information to
identify ZIP codes that may have growth potential for Tobacco Retail
Dealers.

Instead of relying only on retailer counts, retailer availability is
normalized using **Retailers per 10,000 Residents**, resulting in more
meaningful comparisons across neighborhoods.

------------------------------------------------------------------------

# 🎯 Business Problem

Businesses often choose new store locations based on intuition or
limited market research.

**Goal:** Identify underserved areas in NYC where population size is
relatively high but the availability of Tobacco Retail Dealers is
comparatively low.

------------------------------------------------------------------------

# 🛠️ Technologies

-   Python
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Folium
-   Scikit-learn
-   Jupyter Notebook

------------------------------------------------------------------------

# 📂 Datasets

  Dataset                     Purpose
  --------------------------- --------------------------------------------
  NYC Issued Licenses         Business locations and license information
  SimpleMaps US ZIP Dataset   Population and population density

------------------------------------------------------------------------

# 📊 Project Statistics

  Metric                                                     Value
  --------------------------- ------------------------------------
  Active Retailers Analyzed                              **3,485**
  Boroughs Covered                                           **5**
  Clusters Created                                           **5**
  Recommendation Metric         **Retailers per 10,000 Residents**

------------------------------------------------------------------------

# 🔄 Workflow

``` text
Data Collection
      │
      ▼
Data Cleaning
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Interactive Maps
      │
      ▼
Density Heatmap
      │
      ▼
K-Means Clustering
      │
      ▼
Population Integration
      │
      ▼
Retailers per 10,000 Residents
      │
      ▼
Business Recommendations
```

------------------------------------------------------------------------

# 🧹 Data Cleaning

-   Filtered only Active Tobacco Retail Dealer licenses.
-   Removed businesses outside NYC.
-   Removed missing and invalid coordinates.
-   Retained duplicate coordinates where multiple businesses share one
    location.
-   Standardized ZIP codes before demographic data integration.

------------------------------------------------------------------------

# 📈 Exploratory Data Analysis

The project explores:

-   Retailer distribution across boroughs
-   ZIP code concentration
-   Geographic spread of retailers
-   Spatial hotspots using interactive maps

Visualizations include:

-   Borough Distribution
-   ZIP Distribution
-   Scatter Plot
-   Interactive Folium Map
-   Marker Cluster Map
-   Density Heatmap

------------------------------------------------------------------------

# 🌍 Geospatial Analytics

Interactive Folium maps and density heatmaps reveal retailer
concentration across NYC and help visualize underserved regions.

------------------------------------------------------------------------

# 🤖 Machine Learning

## K-Means Clustering

The Elbow Method identified **K = 5** as the optimal number of clusters.

K-Means grouped retailer locations into natural geographic regions,
closely reflecting NYC's borough-level spatial patterns.

------------------------------------------------------------------------

# 👥 Population-Based Analysis

Raw retailer counts can be misleading because ZIP codes have different
population sizes.

To enable fair comparison, this project introduced:

**Retailers per 10,000 Residents**

This metric identifies areas with relatively lower retailer availability
despite having sizable populations.

------------------------------------------------------------------------

# 💡 Business Recommendations

Recommended ZIP codes include:

  ZIP Code   Borough    Reason
  ---------- ---------- ------------------------------------------------
  11422      Queens     High population with low retailer density
  11429      Queens     Potential underserved market
  11427      Queens     Existing commercial activity with low coverage
  11413      Queens     Large residential population
  11224      Brooklyn   Growth opportunity

These recommendations should be validated further using zoning
regulations, foot traffic, competition, and consumer demand.

------------------------------------------------------------------------

# 💼 Skills Demonstrated

-   Data Cleaning
-   Exploratory Data Analysis
-   Geospatial Analytics
-   Interactive Mapping
-   Heatmap Visualization
-   K-Means Clustering
-   Data Integration
-   Business Intelligence
-   Data Storytelling

------------------------------------------------------------------------

# 📁 Repository Structure

``` text
NYC-Geospatial-Business-Recommendation/
│
├── data/
├── images/
├── Geospatial_Analysis_Portfolio.ipynb
├── README.md
├── requirements.txt
└── LICENSE
```

------------------------------------------------------------------------

# 🚀 Future Improvements

-   Household income analysis
-   Foot traffic integration
-   Competitor analysis
-   Public transport accessibility
-   Census tract demographics
-   Predictive site selection model

------------------------------------------------------------------------

# 🎓 Key Learnings

This project strengthened practical skills in:

-   Working with real-world datasets
-   Geospatial visualization
-   Unsupervised machine learning
-   Multi-source data integration
-   Business-focused analytics
-   Communicating insights through data storytelling

------------------------------------------------------------------------

# ⭐ Conclusion

This project demonstrates a complete end-to-end data analytics workflow
that transforms raw business license data into actionable business
insights through data cleaning, visualization, clustering, and
demographic integration.

The methodology can be adapted to many location intelligence problems,
including retail expansion, restaurant planning, pharmacy placement, and
service accessibility analysis.

------------------------------------------------------------------------

## 🙌 Acknowledgements

-   NYC Open Data
-   SimpleMaps ZIP Code Dataset

If you found this project useful, consider giving the repository a ⭐.
