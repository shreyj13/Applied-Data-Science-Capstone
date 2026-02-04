# 🚀 SpaceX Falcon 9 First Stage Landing Prediction

## 📋 Project Overview

This project predicts whether the SpaceX Falcon 9 first stage will successfully land after launch, enabling accurate cost estimation for space launches. SpaceX advertises Falcon 9 rocket launches at **$62 million**, while competitors charge upward of **$165 million**—much of the savings comes from SpaceX's ability to reuse the first stage.

By predicting landing success, we can:
- Estimate the cost of a launch
- Help competing companies make informed bidding decisions
- Identify key factors influencing landing success

---

## 🎯 Business Problem

**Key Questions:**
1. How do variables such as payload mass, launch site, number of flights, and orbits affect first stage landing success?
2. Does the rate of successful landings increase over time?
3. What is the best machine learning algorithm for binary classification in this case?

---

## 🛠️ Technologies Used

### **Languages & Libraries**
- **Python 3.8+**: Core programming language
- **Pandas & NumPy**: Data manipulation and analysis
- **Scikit-learn**: Machine learning models and evaluation
- **Matplotlib & Seaborn**: Data visualization
- **BeautifulSoup**: Web scraping
- **Requests**: API data collection

### **Visualization & Analytics**
- **Plotly Dash**: Interactive web dashboard
- **Folium**: Geospatial mapping and location analysis
- **SQL (SQLite)**: Database queries and exploratory analysis

### **Tools**
- Jupyter Notebook
- Git & GitHub

---

## 📊 Dataset

### **Data Sources**
1. **SpaceX REST API**: Historical launch data
2. **Wikipedia Web Scraping**: Supplementary launch information

### **Key Features**
- Flight Number
- Launch Date & Time
- Booster Version
- Payload Mass (kg)
- Orbit Type
- Launch Site
- Landing Outcome
- Grid Fins, Reused Status, Legs
- Coordinates (Longitude, Latitude)

### **Target Variable**
Binary classification of landing success:
- **1**: Successful landing (True RTLS, True ASDS, True Ocean)
- **0**: Failed landing (False RTLS, False ASDS, False Ocean)

---

## 🔬 Methodology

### **1. Data Collection**
- Collected data from SpaceX REST API
- Scraped additional data from Wikipedia
- Combined datasets for comprehensive analysis

### **2. Data Wrangling**
- Filtered and cleaned raw data
- Handled missing values
- Created binary classification labels
- Applied One-Hot Encoding for categorical variables

### **3. Exploratory Data Analysis (EDA)**
- **Visualization**: Created scatter plots, bar charts, and time series
- **SQL Analysis**: Executed 10+ queries to uncover patterns
- Key insights on launch sites, payload mass, orbit types, and temporal trends

### **4. Interactive Visual Analytics**
- **Folium Maps**: Geospatial analysis of launch sites
  - Marker clustering for success/failure visualization
  - Distance calculations to infrastructure (railways, highways, coastlines)
- **Plotly Dash Dashboard**: Interactive charts for stakeholder exploration

### **5. Predictive Modeling**
Trained and evaluated three classification models:
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree Classifier

**Model Development Process:**
1. Data standardization using StandardScaler
2. Train-test split (80-20)
3. Hyperparameter tuning with GridSearchCV
4. Model evaluation using accuracy, confusion matrix, and classification metrics

---

## 📈 Key Findings

### **Launch Site Performance**
- **KSC LC-39A**: Highest success rate at **76.9%** (10 successful, 3 failed)
- **CCAFS SLC 40**: Approximately 50% of all launches
- **VAFB SLC 4E**: Higher success rates compared to other sites

### **Payload Mass Insights**
- Optimal range: **2000-5500 kg** shows highest success rate
- Payloads **>7000 kg** are mostly successful
- KSC LC-39A: **100% success** for payloads <5500 kg

### **Orbit Type Success Rates**
- **100% Success**: ES-L1, GEO, HEO, SSO
- **0% Success**: SO (Sun-synchronous orbit)
- **50-85% Success**: GTO, ISS, LEO, MEO, PO

### **Temporal Trends**
- Early launches (pre-2013): All failed
- Success rate increased **60%** from 2013-2017
- Latest launches: All successful
- Clear improvement with experience and technology advancement

### **Geographical Insights**
- All launch sites near the **Equator** (leverages Earth's rotational velocity: 1670 km/h)
- All sites close to **coastlines** (minimizes debris risk to populated areas)
- KSC LC-39A proximity analysis:
  - 15.23 km to railway
  - 20.28 km to highway
  - 14.99 km to coastline
  - 16.32 km to Titusville (nearest city)

---

## 🤖 Machine Learning Results

### **Model Performance**

| Model | Test Accuracy | Full Dataset Accuracy |
|-------|--------------|----------------------|
| Logistic Regression | Similar* | Good |
| SVM | Similar* | Good |
| **Decision Tree** | Similar* | **Best** ✅ |

*Test set showed similar scores due to small sample size (18 samples)

### **Best Model: Decision Tree Classifier**
- ✅ Highest accuracy on full dataset
- ✅ Better generalization
- ✅ Interpretable feature importance

### **Key Challenge**
- **False Positives**: Models tend to over-predict successful landings
- Identified through confusion matrix analysis

---

## 💡 Conclusions

1. **Decision Tree** is the optimal algorithm for this prediction task
2. Lower payload mass (2000-5500 kg) correlates with higher success rates
3. Launch site location matters: proximity to equator and coast are strategic advantages
4. Success rate improves significantly over time (learning curve effect)
5. **KSC LC-39A** is the most reliable launch site
6. Specific orbit types (ES-L1, GEO, HEO, SSO) have perfect success records




## 🎓 Learning Outcomes

This project demonstrates proficiency in:
- ✅ RESTful API integration and web scraping
- ✅ Data wrangling and preprocessing
- ✅ Exploratory data analysis (EDA) with SQL and Python
- ✅ Interactive data visualization (Plotly, Folium)
- ✅ Machine learning classification techniques
- ✅ Model evaluation and hyperparameter tuning
- ✅ Geospatial data analysis
- ✅ Business problem solving with data science

---

## 📝 Future Improvements

- [ ] Implement deep learning models (Neural Networks)
- [ ] Add real-time prediction API
- [ ] Incorporate weather data as additional features
- [ ] Expand dataset with recent launches (2018-2026)
- [ ] Deploy dashboard as web application
- [ ] Add SHAP values for model explainability

---

## 👤 Author

**Shreyas Jain**

- GitHub: [@shreyj13](https://github.com/shreyj13)
- Project Date: January 8, 2026

---

## 📄 License

This project is part of the IBM Data Science Professional Certificate capstone project.

---

## 🙏 Acknowledgments

- **SpaceX** for providing public API and launch data
- **IBM** for the Applied Data Science Capstone course structure
- **Coursera** for the learning platform

---

## 📞 Contact

For questions or collaboration opportunities, feel free to reach out or open an issue in this repository.

---

**⭐ If you found this project helpful, please consider giving it a star!**
