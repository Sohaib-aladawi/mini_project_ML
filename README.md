<img width="100%" alt="Crime Data Analysis" src="https://capsule-render.vercel.app/api?type=waving&color=0:0c4a6e,50:0891b2,100:f59e0b&height=200&section=header&text=Crime%20Data%20Analysis&fontSize=46&fontColor=ffffff&fontAlignY=35&desc=Predicting%20outcomes%20%C2%B7%20Mapping%20hotspots&descSize=18&descAlignY=55&animation=fadeIn" />

<div align="center">

<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img alt="pandas" src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
<img alt="folium" src="https://img.shields.io/badge/folium-77B829?style=for-the-badge&logo=leaflet&logoColor=white" />

<p><i>Exploring San Francisco crime data, predicting outcomes and finding hotspots with machine learning.</i></p>

</div>

## 📖 About

A machine learning study on San Francisco crime data: clean the data, explore it, **predict crime outcomes**, and **find crime hotspots** on a map.

## 🔬 Pipeline

```mermaid
flowchart LR
    A[📄 Crime dataset] --> B[🧹 Cleaning]
    B --> C[📊 Exploration<br/>pandas + seaborn]
    C --> D[🌲 Random Forest<br/>GridSearchCV]
    C --> E[📍 HDBSCAN<br/>hotspot clusters]
    D --> F[⭐ Feature importance]
    E --> G[🗺️ folium map]
```

## ✨ What's inside

| Step | Method |
| :-- | :-- |
| 🧹 Data cleaning and exploration | pandas · seaborn |
| 🌲 Outcome prediction | Random Forest classifier, tuned with GridSearchCV |
| ⭐ What drives the prediction | feature importance |
| 📍 Hotspot detection | HDBSCAN clustering on location, scored with the silhouette score |
| 🗺️ Hotspot map | folium |

## 📂 Files

| File | What it is |
| :-- | :-- |
| 📓 `crimePrediction.ipynb` | the full notebook |
| 📄 `Title_ Crime Data Analysis and Prediction.pdf` | the written report |
| 🗃️ `Crime_Dataset.csv` | the dataset |

## 🛠️ Tech stack

<p align="center">
  <img alt="Python and scikit-learn" src="https://skillicons.dev/icons?i=py,sklearn" />
  <img alt="pandas" height="48" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" />
  <img alt="Jupyter" height="48" src="https://raw.githubusercontent.com/devicons/devicon/master/icons/jupyter/jupyter-original.svg" />
</p>

## 🚀 Run it

```bash
pip install pandas scikit-learn scikit-learn-intelex hdbscan seaborn matplotlib folium jupyter
jupyter notebook crimePrediction.ipynb
```

## 👤 Author

<table>
  <tr>
    <td><img src="https://github.com/Sohaib-aladawi.png" width="80" alt="Sohaib Al-Adawi" /></td>
    <td>
      <b>Sohaib Al-Adawi</b><br />
      Full-stack web developer · Oman 🇴🇲<br />
      <a href="https://github.com/Sohaib-aladawi">GitHub</a> · <a href="https://linkedin.com/in/sohaib-aladawi">LinkedIn</a>
    </td>
  </tr>
</table>

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:f59e0b,50:0891b2,100:0c4a6e&height=100&section=footer" />
