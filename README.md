# 🏏 IPL First Innings Score Prediction

A machine learning project that predicts the first innings score in Indian Premier League (IPL) cricket matches based on current match conditions.

## 📌 Overview

This project uses historical IPL data (Seasons 1–9, 2008–2016) to train regression models that predict the final first innings score. The model takes into account factors like the batting team, bowling team, current overs, runs scored, wickets fallen, and recent performance (last 5 overs).

## 📊 Dataset

- **Source:** IPL ball-by-ball data (`dataset/ipl.csv`)
- **Records:** 76,014 rows × 15 columns
- **Features:** Match ID, date, venue, batting/bowling teams, batsman, bowler, runs, wickets, overs, runs & wickets in last 5 overs, striker/non-striker scores, and total score.

## 🔧 Data Preprocessing

- Removed irrelevant columns (mid, venue, batsman, bowler, striker, non-striker)
- Filtered to 8 consistent IPL teams
- Removed first 5 overs data from each match
- Converted date strings to datetime objects
- Applied One-Hot Encoding for categorical team features

## 🤖 Models Used

| Model | MAE | RMSE |
|-------|-----|------|
| **Linear Regression** | 12.12 | 15.84 |
| Decision Tree Regression | 17.09 | 23.04 |
| Random Forest Regression | 13.76 | 18.17 |
| AdaBoost (Linear Regression) | 12.22 | 15.80 |

> Linear Regression was selected as the primary model due to its competitive performance and simplicity.

## 🏗️ Project Structure

```
Ipl Pred/
├── dataset/
│   └── ipl.csv
├── First Innings Score Prediction - IPL.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.x

### Setup

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd Ipl-Pred
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   ```bash
   # Windows
   .\venv\Scripts\activate

   # macOS/Linux
   source venv/bin/activate
   ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Run the notebook**
   ```bash
   jupyter notebook "First Innings Score Prediction - IPL.ipynb"
   ```

## 📦 Dependencies

- **pandas** — Data manipulation and analysis
- **numpy** — Numerical computing
- **matplotlib** — Data visualization
- **seaborn** — Statistical data visualization
- **scikit-learn** — Machine learning models and evaluation

## 🎯 Usage Example

Predict the final score given current match conditions:

```python
predict_score(
    batting_team='Mumbai Indians',
    bowling_team='Chennai Super Kings',
    overs=10.2,
    runs=68,
    wickets=3,
    runs_in_prev_5=29,
    wickets_in_prev_5=1
)
# Output: Predicted score (e.g., 147)
```

## 📝 License

This project is for educational purposes.
