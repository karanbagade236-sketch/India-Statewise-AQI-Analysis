# 🌍 India State-wise AQI Analysis Using GeoPandas

## 📌 Project Overview

This project analyzes the Air Quality Index (AQI) across different Indian states using Python and geospatial data visualization techniques.

It uses GeoPandas to combine AQI data with India's geographical state boundaries and generates a choropleth map to visualize air quality levels across the country.

The project helps identify states with relatively higher and lower AQI values through geographical visualization.

## 🎯 Objectives

- Analyze AQI values across Indian states.
- Visualize state-wise air quality using a geographical map.
- Identify states with the highest and lowest AQI values.
- Process and clean geographical and tabular datasets.
- Understand geospatial data analysis using Python.

## 🛠️ Technologies Used

- **Python** – Programming language
- **GeoPandas** – Geospatial data processing and visualization
- **Pandas** – Data manipulation and analysis
- **Matplotlib** – Data visualization
- **GeoJSON** – Geographical boundary data
- **Google Colab** – Development environment

## 📂 Project Structure

```text
India-Statewise-AQI-Analysis/
│
├── aqi_geopandas_analysis.py
├── AQI_Dataset.csv
├── states_india.geojson
├── aqi_map.png
├── requirements.txt
└── README.md
```

## 📊 Dataset Information

The project uses two datasets:

### 1. AQI Dataset

File name: `AQI_Dataset.csv`

The dataset contains the following columns:

| Column | Description |
|---|---|
| Region/State/District Name | State or region name |
| AQI | Air Quality Index |
| Latitude | Geographic latitude |
| Longitude | Geographic longitude |

### 2. Geographical Dataset

File name: `states_india.geojson`

This file contains the geographical boundaries of Indian states and is used to create the state-wise AQI map.

**Note:** The AQI dataset contains illustrative values for educational and visualization purposes. These values are not verified live AQI measurements.

## ⚙️ Installation

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Alternatively:

```bash
pip install geopandas pandas matplotlib
```

## ▶️ How to Run

**Step 1:** Clone the repository.

```bash
git clone https://github.com/karanbagade236-sketch/India-Statewise-AQI-Analysis.git
```

**Step 2:** Navigate to the project folder.

```bash
cd India-Statewise-AQI-Analysis
```

**Step 3:** Install the required libraries.

```bash
pip install -r requirements.txt
```

**Step 4:** Run the Python program.

```bash
python aqi_geopandas_analysis.py
```

**Step 5:** The program displays the AQI analysis results and generates the geographical map.

## 🗺️ Project Output

The project generates a geographical choropleth map titled:

**India: State-wise Air Quality Index (AQI) Analysis**

The map uses different colours to represent AQI levels across Indian states.

- Green represents relatively lower AQI.
- Yellow represents moderate AQI.
- Red represents relatively higher AQI.
- Grey represents states with no available AQI data.

![India State-wise AQI Map]\(aqi_map.png\)

## 💡 Key Learning Outcomes

- Reading CSV files using Pandas.
- Loading GeoJSON files using GeoPandas.
- Cleaning and processing geographical data.
- Grouping and calculating average AQI values.
- Merging datasets using common state identifiers.
- Handling missing geographical data.
- Creating choropleth maps using GeoPandas and Matplotlib.
- Saving geographical visualizations as PNG images.

## 👨‍💻 Author

**Karan N B**

Computer Science and Engineering Student

## 📜 License

This project is intended for educational and learning purposes.
