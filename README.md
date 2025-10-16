
# 🎬 Movie Recommendation System

A smart **Movie Recommendation System** built using Python that suggests movies based on user preferences and similarity metrics.

## 🚀 Features

* Recommends movies similar to the one selected by the user
* Uses **cosine similarity** and **content-based filtering**
* Simple and interactive **Streamlit web interface**
* Supports **real-time movie search and recommendations**

## 🧠 Tech Stack

* **Python** 🐍
* **Pandas**, **NumPy** for data processing
* **Scikit-learn** for similarity calculation
* **Streamlit** for the user interface

## 📂 Dataset

The system is trained using a movie metadata dataset (e.g., TMDB or Kaggle Movie Dataset).
Make sure your dataset includes:

* Title
* Genre
* Overview
* Keywords
* Cast & Crew

## 💡 How to Run

1. Clone this repository

   ```bash
   git clone https://github.com/yourusername/movie-recommendation.git
   ```
2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit app

   ```bash
   streamlit run app.py
   ```

## 📸 Example Output

Input: `Inception`
Output:

* Interstellar
* The Prestige
* Shutter Island
* Memento

## 🏁 Future Enhancements

* Add collaborative filtering
* Include IMDb ratings and poster images
* Improve UI design

