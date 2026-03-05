
# 🛍️ E-Commerce Product Recommendation System

## 📌 Objective

The objective of this project is to build a product recommendation system tailored for Indian e-commerce datasets. The system uses machine learning to recommend relevant products based on user preferences and purchase patterns. The end product includes a trained model, data preprocessing scripts, and a Streamlit-based user interface for real-time product recommendation.

---

## 🗃️ Project Structure

### 📁 `output UI images/`
Contains UI screenshots or generated images from the Streamlit-based recommendation web app. These visuals show how the recommendation system appears to users.

---

### 📦 Model File

- **`trained_model.pkl`**  
  Contains the serialized machine learning model trained on the processed e-commerce data. This model is used in the backend for generating product recommendations.

---

### 📊 Dataset Files

- **`indian_ecommerce_dataset (2).xls`**  
  The raw dataset collected for this project. It includes product information, user purchase behaviors, and possibly product metadata.

- **`cleaned_ecommerce_data (2).xls`**  
  The preprocessed and cleaned version of the original dataset, with missing values handled, unnecessary features removed, and transformed for training.

- **`train_data.xls`**  
  This file contains the data used to train the recommendation model. It’s a processed subset split from the cleaned dataset.

- **`test_data.xls`**  
  Contains the test data used for evaluating the recommendation model’s accuracy and performance.

- **`ecommerce_warehouse (1).xls`**  
  Could include auxiliary or supporting product data such as inventory details or extended product features used for enhancing the recommendation model.

---

### 🧠 Jupyter Notebooks

- **`ecom (1).ipynb`**  
  The main notebook that contains exploratory data analysis, preprocessing steps, model training, evaluation, and performance visualization.

- **`dataset generator (2).ipynb`**  
  A custom dataset generation notebook that prepares the required data format from the raw dataset and stores it into training/testing files.

---

### 🐍 Python Scripts

- **`recommend (2).py`**  
  Contains the backend logic of the recommendation engine. It loads the trained model and defines functions to fetch and display recommendations.

- **`app (3).py`**  
  A Streamlit-based web application script. It creates an interactive UI where users can input preferences and receive product recommendations in real-time.

---

## 🚀 How It Works

1. **Data Preparation:**  
   The `dataset generator.ipynb` notebook reads the raw dataset and processes it into `train_data.xls` and `test_data.xls`.

2. **Model Training:**  
   The `ecom.ipynb` notebook trains a recommendation model using machine learning algorithms on the training dataset.

3. **Model Saving:**  
   The trained model is saved as `trained_model.pkl` for future use in deployment.

4. **Recommendation Engine:**  
   `recommend.py` loads the model and defines recommendation logic, which is imported by the Streamlit app.

5. **User Interface:**  
   `app.py` creates a front-end interface using Streamlit that enables users to interact with the model and view product suggestions.
