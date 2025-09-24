# 📊 Frameworks Assignment - CORD-19 Data Explorer

This project explores the **CORD-19 metadata.csv dataset** using Python (Pandas, Matplotlib, Seaborn) and builds a simple **Streamlit app** for interactive visualization.

---

## 🚀 Features
- Load and clean the dataset
- Explore missing values, dates, and abstracts
- Visualize:
  - Publications by year
  - Top journals
- Simple interactive Streamlit app with filters and charts

---

## 📂 Project Structure
Frameworks_Assignment/
│── app.py # Streamlit app
│── analysis.ipynb # Jupyter Notebook (or analysis.py script)
│── metadata.csv # Dataset file
│── requirements.txt # Dependencies
│── README.md # Project documentation

---

## ⚙️ Setup & Run
1. Clone this repo:

git clone https://github.com/BrieMaugham/PYTHON8.git
cd PYTHON8
Install requirements:

pip install -r requirements.txt
Run the analysis:

jupyter notebook analysis.ipynb
(or python analysis.py)

Launch the Streamlit app:
streamlit run app.py
📈 Example Outputs
Publications per year (bar chart)

Top journals (bar chart)

Data sample view in Streamlit

📝 Reflection
Working with this dataset provided experience in:

Cleaning real-world messy data

Visualizing publication trends

Deploying a lightweight interactive app with Streamlit

👩🏽‍💻 Created for the Frameworks Assignment.

✅ After saving these files, open **Anaconda Prompt / Terminal** inside your project folder and test the app with:

streamlit run app.py
