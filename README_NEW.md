# 🌍 AI-Based Travel Recommendation System

An intelligent travel planning system that provides personalized recommendations for restaurants, attractions, and points of interest in any city. The system analyzes user preferences (budget, cuisine, activity interests) and suggests places to visit, eat, and explore, with route optimization and real-time weather/traffic adaptation.

---

## 🎯 Project Overview

This AI-based travel recommendation system helps tourists plan personalized trips by:

- **Recommending Restaurants** - Based on cuisine preferences, budget, and meal times
- **Recommending Attractions** - Using deep learning (RBM) for personalized suggestions
- **Recommending Hotels** - Using collaborative filtering (Matrix Factorization)
- **Route Optimization** - Finding the most efficient travel paths
- **Real-time Adaptation** - Weather and traffic APIs for enhanced planning
- **Points of Interest** - Extended recommendations for exploration

---

## 🚀 Quick Start

### 1. Install Dependencies
```bash
cd /Users/pranavmittal/Downloads/Intelligent-Travel-Recommendation-System
source venv/bin/activate
source setup_java11.sh  # For hotel recommendations
```

### 2. Run Complete Travel Planner
```bash
python3 main_app.py
```

### 3. Or Run Individual Components

**Attractions:**
```bash
python3 run_attractions_sample.py
```

**Hotels:**
```bash
python3 run_hotels_sample.py
# OR
./run_hotels.sh
```

---

## 📋 Features

### ✅ Core Recommendations

1. **Attraction Recommendations**
   - Deep Learning (RBM) based
   - Time-of-day suggestions (Morning/Evening)
   - Budget and location filtering
   - 97+ locations available

2. **Hotel Recommendations**
   - Matrix Factorization (ALS)
   - Amenity-based matching
   - 21 cities with 1,200+ hotels

3. **Restaurant Recommendations**
   - Hybrid approach (K-Means + KNN)
   - Meal-specific (Breakfast/Lunch/Dinner)
   - Cuisine-based filtering
   - Works with or without Yelp dataset

### 🆕 New Features

4. **Route Optimization**
   - Efficient path planning between locations
   - Distance and time calculations
   - Geographic clustering
   - Multi-day route planning

5. **Weather Integration**
   - Real-time weather forecasts
   - Weather-based activity suggestions
   - OpenWeatherMap API (free tier available)

6. **Traffic Integration**
   - Route time estimation
   - Traffic-aware routing
   - OSRM (free) or Google Maps API

7. **Unified Travel Planner**
   - Complete day-by-day itinerary
   - Combines all recommendations
   - Budget optimization
   - Weather-adaptive planning

---

## 🏗️ System Architecture

```
User Input
    ↓
Travel Planner (main_app.py)
    ↓
    ├──→ Attraction Recommender (RBM)
    ├──→ Hotel Recommender (Matrix Factorization)
    ├──→ Restaurant Recommender (Hybrid)
    ├──→ Route Optimizer
    ├──→ Weather API
    └──→ Traffic API
    ↓
Complete Travel Plan
```

---

## 📁 Project Structure

```
Intelligent-Travel-Recommendation-System/
├── main_app.py                    # 🆕 Unified main application
├── travel_planner.py              # 🆕 Complete travel plan generator
├── route_optimizer.py             # 🆕 Route optimization module
├── weather_api.py                 # 🆕 Weather API integration
├── traffic_api.py                 # 🆕 Traffic API integration
├── restaurant_recommender.py      # 🆕 Restaurant recommendations
├── config.py                      # 🆕 Configuration and settings
│
├── attractions_recc.py            # Attraction recommendations (RBM)
├── hotel_recc.py                  # Hotel recommendations (ALS)
├── rbm.py                         # RBM model implementation
├── utils.py                       # Utility functions
│
├── run_attractions_sample.py      # Run attractions (sample)
├── run_hotels_sample.py           # Run hotels (sample)
├── run_hotels.sh                  # Quick hotel script
│
├── get_att_recc.ipynb             # Attractions notebook
├── final_hotel_recc.ipynb         # Hotels notebook
│
├── etl/                           # Processed data
├── mf_models/                     # Hotel models
├── recommendations/               # Attraction models
│
└── api_keys.env.example           # 🆕 API keys template
```

---

## 🔧 Configuration

### API Keys (Optional)

For enhanced features, add API keys:

1. **Copy the example file:**
   ```bash
   cp api_keys.env.example .env
   ```

2. **Add your API keys to `.env`:**
   ```env
   OPENWEATHER_API_KEY=your_key_here
   GOOGLE_MAPS_API_KEY=your_key_here  # Optional
   ```

3. **Get API Keys:**
   - **OpenWeatherMap**: https://openweathermap.org/api (Free tier available)
   - **Google Maps**: https://console.cloud.google.com/ (Optional - OSRM used by default)

**Note:** The system works without API keys using fallback/mock data.

---

## 💻 Usage Examples

### Example 1: Complete Travel Plan
```bash
python3 main_app.py
# Follow prompts to create personalized plan
```

### Example 2: Attractions Only
```bash
python3 run_attractions_sample.py
```

### Example 3: Hotels Only
```bash
source setup_java11.sh
python3 run_hotels_sample.py
```

### Example 4: Python API
```python
from travel_planner import TravelPlanner
from datetime import date

planner = TravelPlanner()
plan = planner.create_travel_plan(
    user_name="John Doe",
    destination="vancouver",
    start_date=date(2025, 11, 15),
    end_date=date(2025, 11, 18),
    budget={'total': 1500, 'hotel': 600, 'attractions': 400, 'food': 500},
    preferences={
        'attraction_categories': {'outdoor_activities': 5.0, 'tours_&_sightseeing': 4.0},
        'hotel_amenities': ['WiFi', 'Parking', 'Pool'],
        'cuisine_preferences': ['Italian', 'Asian']
    }
)
planner.display_plan(plan)
```

---

## 🎨 Key Technologies

- **Deep Learning**: TensorFlow, RBM for attractions
- **Machine Learning**: Scikit-learn, K-Means, KNN
- **Big Data**: PySpark, Matrix Factorization (ALS)
- **APIs**: OpenWeatherMap, OSRM, Google Maps
- **Optimization**: Route optimization algorithms
- **Data Processing**: Pandas, NumPy

---

## 📊 Data Sources

- **Attractions**: TripAdvisor (scraped)
- **Hotels**: TripAdvisor (scraped)
- **Restaurants**: Yelp dataset (optional) or generated from existing data
- **Weather**: OpenWeatherMap API
- **Traffic**: OSRM (free) or Google Maps API

---

## 🔄 Workflow

1. **User Input** → Preferences, budget, destination, dates
2. **Weather Check** → Get forecast for trip dates
3. **Recommendations** → Generate hotels, attractions, restaurants
4. **Route Optimization** → Optimize daily routes
5. **Plan Generation** → Create day-by-day itinerary
6. **Output** → Complete travel plan with all details

---

## 📝 Requirements

- Python 3.12
- Java 17 (for PySpark/hotels)
- All dependencies in `requirements.txt`
- Optional: API keys for weather/traffic

---

## 🚧 Roadmap

- [x] Unified main application
- [x] Route optimization module
- [x] Weather API integration
- [x] Traffic API integration
- [x] Restaurant recommender (with fallback)
- [ ] Interactive web interface
- [ ] Map visualization
- [ ] Mobile app
- [ ] Real-time updates

---

## 📚 Documentation

- `PROJECT_ENHANCEMENT_PLAN.md` - Detailed enhancement plan
- `CITIES_GUIDE.md` - Available cities for hotels
- `LOCATION_GUIDE.md` - Available locations for attractions
- `RUNNING_GUIDE.md` - How to run the system
- `FEATURES_OVERVIEW.md` - Complete features list

---

## 🎓 Algorithms Used

1. **RBM (Restricted Boltzmann Machine)** - Attractions
2. **Matrix Factorization (ALS)** - Hotels
3. **Hybrid (K-Means + KNN)** - Restaurants
4. **Nearest Neighbor** - Route optimization
5. **Geographic Clustering** - Location grouping

---

**Built with ❤️ for intelligent travel planning**

