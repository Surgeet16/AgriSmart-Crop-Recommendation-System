# AgriSmart-Crop-Recommendation-System
AgriSmart - Crop Recommendation System
AgriSmart is an intelligent, ML-powered web application designed to help farmers make informed decisions by recommending the most suitable crops to grow based on soil conditions and real-time environmental data.

By analyzing key agricultural parameters, the system provides data-driven recommendations to maximize yield and promote sustainable farming practices. A research paper based on this project was presented at the AI-HCCST conference.

✨ Key Features
Data-Driven Recommendations: Suggests optimal crops by analyzing soil nutrient values (Nitrogen, Phosphorus, Potassium), pH, and local climate conditions.

Real-Time Climate Data: Integrates with the Open-Weather API to fetch live temperature and humidity data for the user's location, ensuring highly accurate and relevant predictions.

Machine Learning Core: Utilizes a trained Random Forest Classifier to predict the most suitable crop with high accuracy based on the input parameters.

User-Friendly Web Interface: A clean and simple web interface built with Flask allows users to easily input their data and receive an instant crop recommendation.

🛠️ Tech Stack & Libraries
Category

Technology/Library

Backend

Python, Flask

Machine Learning

Scikit-learn, Pandas, NumPy

API Integration

Open-Weather API

Frontend

HTML, CSS

Development

Jupyter Notebook, Git, GitHub

⚙️ Setup and Installation
Follow these steps to run the project on your local machine.

Prerequisites
Python 3.x

A web browser

1. Clone the Repository
git clone https://github.com/Surgeet16/AgriSmart-Crop-Recommendation-System.git
cd AgriSmart-Crop-Recommendation-System

2. Create a Virtual Environment
It's highly recommended to use a virtual environment to manage project dependencies.

# Create the virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

3. Install Dependencies
Install all the required Python libraries using the requirements.txt file.

pip install -r requirements.txt

(Note: If a requirements.txt file does not exist, you will need to create one by running pip freeze > requirements.txt after installing the necessary libraries manually: pip install flask pandas scikit-learn numpy requests)

4. Run the Flask Application
Start the web server by running the app.py file.

python app.py

5. View the Application
Open your web browser and navigate to http://127.0.0.1:5000. You should now see the application's home page, ready to accept input and provide crop recommendations.
