# Australia Wildfire Dashboard & Analysis

## Project Description
This project combines **data analysis** and an **interactive dashboard** to explore historical wildfire data across Australia. Using Python, Dash, and Plotly, it provides insights into wildfire trends by **region** and **year**, enabling users to analyze wildfire intensity and patterns over time. 

The project is suitable for **researchers, students, and policymakers** interested in understanding wildfire behavior, visualizing data trends, and supporting disaster management decisions.

---

## Project Features

### Data Analysis
- **Exploratory analysis** of wildfire data including trends over time, monthly and yearly statistics.
- **Aggregation by region and month** to calculate average estimated fire areas and pixel counts for vegetation fires.
- Insights into wildfire patterns across different Australian regions.

### Interactive Dashboard
- **Select Region**: Filter wildfire data by Australian regions (NSW, NT, QL, SA, TA, VI, WA).
- **Select Year**: Focus on a specific year for detailed exploration.
- **Visualizations**:
  - **Pie chart**: Monthly Average Estimated Fire Area.
  - **Bar chart**: Monthly Average Count of Pixels for Presumed Vegetation Fires.
- **Dynamic Updates**: Graphs update automatically based on user selections.

---

## Dataset
- Source: [IBM Skills Network Historical Wildfires Dataset](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DV0101EN-SkillsNetwork/Data%20Files/Historical_Wildfires.csv)
- Includes:
  - `Date` of wildfire events
  - `Region` in Australia
  - `Estimated_fire_area`
  - `Count` of pixels representing presumed vegetation fires

---

## Technologies Used
- Python 3.x
- Pandas (data analysis)
- Dash (interactive dashboard)
- Plotly (visualizations)
- Jupyter Notebook (optional for exploratory analysis)

---

## Installation & Running the App

1. **Clone the repository**
```bash
git clone https://github.com/TheBoss7660/Wild-fire-analysis.git


2.Navigate to folder
 cd Wild-fire-analysis

3. Install dependencies
pipinstall -r requirements.txt

4. Run the Dashboard
python dash_wildfire.py






---

### ✅ Notes:
1. This README now **reflects both analysis + interactive dashboard**, which looks more **academic and portfolio-ready**.  
2. You can add **screenshots of your graphs** under the Features section to make it more engaging.  
3. Make sure to also include a **requirements.txt** with:

```txt
dash
pandas
plotly


