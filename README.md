# Actor Recommendation System
A comprehensive recommendation system that suggests top actors to users based on their movie preferences using the MovieLens dataset and advanced collaborative filtering techniques.

# Project Overview
This project implements an intelligent actor recommendation system by extending the MovieLens dataset with actor information scraped from movie databases. The system constructs user-actor rating matrices and applies recommendation algorithms to suggest actors that align with users' movie preferences.

# Objectives
- Build a recommendation system for suggesting actors based on user movie preferences
- Extend the MovieLens dataset with comprehensive actor information
- Generate user-actor ratings from user-movie ratings
- Implement and evaluate recommendation algorithms
- Achieve high performance using ranking-based metrics (Precision@k, Recall@k, NDCG@k)

# Features

- **Web Scraping**: Automated data collection of top actors for each movie
- **Data Processing**: Intelligent user-actor rating matrix construction
- **Recommendation Engine**: Advanced collaborative/content-based filtering
- **Performance Evaluation**: Comprehensive metrics analysis
- **Scalable Architecture**: Efficient handling of large datasets

## Project Structure

```
actor-recommendation-system/
├── data/
│   ├── actor_movies_set1.csv          # Movie-actor relationships
│   ├── ass4.py                        # Core processing script
│   ├── links_set1.csv                 # Movie links data
│   ├── movies_set1.csv                # MovieLens movies dataset
│   ├── ratings_set1.csv               # User movie ratings
│   ├── top_15_actors_for_*.csv        # Top actors datasets
│   ├── top_actors_list.csv            # Comprehensive actors list
│   ├── top_actors_with_rat*.csv       # Actor ratings data
│   └── user_actor_ratings*.csv        # User-actor rating matrices
├── notebooks/
│   └── recommendations*.ipynb         # Jupyter notebooks for analysis
├── scripts/
│   ├── scrapping.ipynb                # Web scraping implementation
│   ├── user_actor.ipynb               # User-actor processing
│   └── temp.txt                       # Temporary processing files
├── outputs/
│   ├── test.csv                       # Test results
│   └── updated_movies_wi*.csv         # Updated movie datasets
└── README.md                          # Project documentation
```

# Installation & Setup

### Prerequisites
- Python 3.8+
- Jupyter Notebook
- Required Python packages (see requirements below)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd actor-recommendation-system
   ```

2. **Install dependencies**
   ```bash
   pip install pandas numpy scikit-learn beautifulsoup4 requests matplotlib seaborn
   pip install jupyter notebook
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

## Implementation Tasks

### Task 1: Data Collection & Web Scraping
- **File**: `scrapping.ipynb`
- **Objective**: Extract top actors for each movie in the MovieLens dataset
- **Methods**: BeautifulSoup, web scraping techniques, API requests
- **Output**: Movie-actor relationship dataset

### Task 2: User-Actor Rating Matrix Construction
- **File**: `user_actor.ipynb`
- **Objective**: Build user-actor ratings from user-movie ratings
- **Process**: Calculate average ratings per actor for each user
- **Output**: Normalized user-actor rating matrices

### Task 3: Recommendation Algorithm Selection
- **Implementation**: Advanced collaborative filtering
- **Justification**: Optimal for sparse user-actor matrices
- **Features**: Handles cold start problems, scalable implementation

### Task 4: Recommendation System Implementation
- **Core File**: `ass4.py`, `recommendations*.ipynb`
- **Functionality**: Generate ranked actor recommendations for any user
- **Input**: User ID
- **Output**: Top-k ranked actor recommendations

### Task 5: Evaluation & Analysis
- **Metrics**: 
  - Precision@k: Relevance proportion in top-k recommendations
  - Recall@k: Coverage of relevant actors in top-k
  - NDCG@k: Quality ranking assessment
- **Analysis**: Performance comparison, runtime evaluation
