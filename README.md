# 🦠 COVID-19 Data Analysis

## 📌 Objective
This project analyzes global COVID-19 data to **track infection trends, recoveries, and hotspots**.  
The goal is to provide **actionable insights** for better health policies and pandemic response strategies.

---

## 📊 Dataset
- Source: [Johns Hopkins University CSSE COVID-19 Dataset](https://github.com/CSSEGISandData/COVID-19)  
- Data includes:
  - Confirmed cases
  - Deaths
  - Global coverage (country & regional level)

---

## 🛠️ Project Workflow
1. **Data Collection**
   - Imported Johns Hopkins dataset (`time_series_covid19_confirmed_global.csv`, `time_series_covid19_deaths_global.csv`).
   - Verified data structure and dimensions.

2. **Data Preprocessing**
   - Reshaped dataset (wide → long format).
   - Handled missing values and ensured proper datetime format.
   - Calculated daily new cases & deaths.

3. **Exploratory Data Analysis (EDA)**
   - 📈 Line charts for global daily cases & deaths.
   - 🌍 Country-level 7-day rolling average.
   - 🔥 Heatmap of top 20 most affected countries.
   - 📊 Growth rate & per-capita comparisons.

4. **Feature Engineering**
   - Added per-capita case analysis using population data.

5. **Insights**
   - Identified current hotspots.
   - Compared raw vs per-capita risks.
   - Highlighted global trends.

---

## 📌 Key Results
- Multiple COVID-19 waves observed (peaks in 2021–2022).
- Global cases & deaths are **declining overall**.
- **Hotspots (latest data):**
  - Australia (~2,080/day, declining).
  - Canada (~1,234/day, slightly declining).
  - France & UK: Low but stable.
  - New Zealand: Very low, but rising.
- **Per-Capita Risk:** Australia highest (~8 per 100k), Canada moderate (~3.2 per 100k).

---

## 🖼️ Sample Visuals
| Global Trends | Heatmap |
|---------------|---------|
| ![Global Cases](results/global_cases.png) | ![Heatmap](results/heatmap.png) |

---

## 🚀 How to Run
1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/COVID19-Data-Analysis.git
   cd COVID19-Data-Analysis
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook:
   ```bash
   jupyter notebook notebooks/Covid_Analysis.ipynb
   ```

---

## 📦 Requirements
- Python 3.8+
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

Install all at once:
```bash
pip install pandas numpy matplotlib seaborn
```

---

## 📑 Report
📄 Detailed PDF report: [Covid_Analysis_Complete.pdf](results/Covid_Analysis_Complete.pdf)

---

## ✨ Author
👤 **Siva Durga Prasad Ramireddy**  
📧 [sivadurgaprasadreddy28@gmail.com](mailto:sivadurgaprasadreddy28@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/r-siva-durga-prasad-2a0b4a277)
