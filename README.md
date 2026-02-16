🌾 Crop Yield Prediction System : 
A Machine Learning based web application that predicts crop yield based on environmental and agricultural factors such as rainfall, pesticides usage, temperature, crop type, and area.
This project uses a trained Decision Tree Regression model and provides predictions through a Flask web interface.

🚀 Features
Predict crop yield instantly
User-friendly web interface
Machine Learning based prediction
Data preprocessing using trained pipeline
Fast and accurate results

🧠 Machine Learning Model
Model Used:
Decision Tree Regressor
Preprocessing:
Data transformation using saved preprocessor
Handling categorical and numerical features
Saved files:
dtr.pkl → trained ML model
preprocessor.pkl → preprocessing pipeline

🛠️ Technologies Used
Python
Flask
Scikit-learn
NumPy
Pandas
HTML / CSS

📂 Project Structure
crop-yield-prediction-system/
│
├── static/                  # CSS, images
├── templates/               # HTML files
│    └── index.html
│
├── app.py                   # Flask application
├── crop.ipynb              # Model training notebook
├── dtr.pkl                 # Trained model
├── preprocessor.pkl       # Preprocessing pipeline
├── yield_df.csv           # Dataset
│
└── README.md

⚙️ Installation
1. Clone the repository
git clone https://github.com/rawataarushi/crop-yield-prediction-system.git

cd crop-yield-prediction-system

2. Install dependencies
pip install flask numpy pandas scikit-learn

3. Run the application
python app.py

4. Open in browser
http://127.0.0.1:5000/


📊 Input Parameters
User needs to enter:
Year
Average Rainfall (mm/year)
Pesticides used (tonnes)
Average Temperature
Area
Crop Item
🎯 Output
Predicted Crop Yield
💡 Future Improvements
Deploy on cloud (AWS / Render)
Add more ML models

Improve accuracy

Add visualization dashboard
