# 🎵 Song Recommendation System Based on User Mood

A song recommendation system that uses **Content-Based Filtering** to recommend songs based on the mood a user enters through a web form.

## 📋 Main Features

- ✅ **Content-Based Filtering**: Uses cosine similarity to calculate how similar songs are
- ✅ **Simple Input Form**: Only 2 inputs, Mood and Energy Level
- ✅ **Double Filter**: Filters by the user's mood and energy
- ✅ **Responsive Design**: Responsive layout across devices
- ✅ **Real-time Statistics**: Displays dataset statistics in real time
- ✅ **Beautiful UI**: Modern design with gradients and animations
- ✅ **No Duplicate Songs**: The system ensures every song in the recommendations is unique

## 🛠️ Technologies Used

### Backend

- **Flask**: Python web framework
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Scikit-learn**: Machine learning (Cosine Similarity, LabelEncoder, StandardScaler)

### Frontend

- **HTML5**: Web page structure
- **CSS3**: Styling with gradients and animations
- **JavaScript**: Interactions and AJAX requests

## 📊 Dataset

The `music_sentiment_dataset.csv` dataset contains song information with these features:

- **User_ID**: User ID
- **User_Text**: User input text
- **Sentiment_Label**: Sentiment label (Happy, Sad, Relaxed, Motivated)
- **Recommended_Song_ID**: ID of the recommended song
- **Song_Name**: Song name
- **Artist**: Artist name
- **Genre**: Music genre (Pop, Rock, Classical, Hip-Hop, etc.)
- **Tempo (BPM)**: Song speed in Beats Per Minute
- **Mood**: Song mood (Joyful, Melancholic, Soothing, Energetic, etc.)
- **Energy**: Energy level (High, Medium, Low)
- **Danceability**: Danceability level (High, Medium, Low)

## 🚀 How to Run

### 1. Install Dependencies

```powershell
pip install -r requirements.txt
```

### 2. Run the Application

```powershell
python app.py
```

### 3. Open a Browser

Open a browser and go to:

```
http://127.0.0.1:5000
```

## 📖 How to Use

1. **Choose a Mood**: Select your current mood (Happy, Sad, Relaxed, or Motivated)
2. **Choose an Energy Level**: Select the energy level you want (High, Medium, Low)
3. **Click "Dapatkan Rekomendasi" (Get Recommendations)**: The system displays 10 songs that match your mood and energy

## 🎯 Content-Based Filtering Methodology

### 1. Data Preprocessing

- Uses the entire dataset (1000+ entries) for varied recommendations
- Encodes categorical features (Genre, Mood, Energy, Danceability) with LabelEncoder
- Normalizes tempo with StandardScaler

### 2. Feature Engineering

- Builds a feature matrix from the encoded features:
  - Genre_Encoded
  - Mood_Encoded
  - Energy_Encoded
  - Danceability_Encoded
  - Tempo_Normalized

### 3. Similarity Calculation

- Calculates the **Cosine Similarity** between all songs based on the feature matrix
- Produces a similarity matrix for finding similar songs

### 4. Recommendation Process

- Filter songs by the Sentiment_Label that matches the user's mood
- Apply an additional filter by the selected energy level
- Remove duplicates based on the Song_Name + Artist combination
- Shuffle the results to add variety
- Calculate similarity scores with a random factor for varied results
- Sort songs by the highest similarity score
- Return 10 unique song recommendations

## 📐 Cosine Similarity Formula

```
similarity = (A · B) / (||A|| × ||B||)
```

Where:

- A and B are the feature vectors of two songs
- A · B is the dot product of the two vectors
- ||A|| and ||B|| are the magnitudes (lengths) of the vectors

## 🌟 System Strengths

1. **Accurate**: Uses multiple features for the similarity calculation
2. **Simple**: Only 2 inputs are required (Mood & Energy)
3. **Fast**: Uses a pre-computed similarity matrix
4. **User-Friendly**: Interface that is very easy to use
5. **No Duplicates**: Ensures every recommended song is unique
6. **Varied Results**: Uses a random factor so results vary on each request
7. **Scalable**: Easy to extend with more features or data

## 📁 Project Structure

```
project/
│
├── app.py                      # Flask application (backend)
├── music_sentiment_dataset.csv # Song dataset
├── requirements.txt            # Python dependencies
├── README.md                   # Documentation
│
├── templates/
│   └── index.html             # HTML template
│
└── static/
    ├── style.css              # CSS styling
    └── script.js              # JavaScript frontend logic
```

## 🔧 API Endpoints

### 1. GET `/`

Displays the main page with the input form

### 2. POST `/recommend`

Gets song recommendations

**Request Body:**

```json
{
  "mood": "Happy",
  "energy": "High"
}
```

**Response:**

```json
{
  "message": "Found 10 recommendations for you!",
  "recommendations": [
    {
      "song_id": "S2",
      "song_name": "Happy",
      "artist": "Pharrell Williams",
      "genre": "Pop",
      "tempo": 160,
      "mood": "Joyful",
      "energy": "High",
      "danceability": "High",
      "sentiment": "Happy"
    }
  ]
}
```

### 3. GET `/stats`

Gets dataset statistics

**Response:**

```json
{
  "total_songs": 1000,
  "genres": {
    "Pop": 150,
    "Rock": 120,
    "Hip-Hop": 100,
    "Classical": 90,
    "Funk": 80,
    "Ambient": 70
  },
  "moods": {
    "Joyful": 200,
    "Melancholic": 180,
    "Emotional": 150,
    "Energetic": 170,
    "Soothing": 140,
    "Calm": 90,
    "Powerful": 70
  },
  "energy_levels": { "High": 400, "Low": 350, "Medium": 250 }
}
```

## 🎓 Use Case

This system is suitable for:

- 📱 Music streaming applications
- 🎧 Playlist generator
- 💡 Music therapy applications
- 🎵 Personal music assistant
- 📊 Music analytics platform

## 👨‍💻 Developer

Built for the **Recommender Systems (Sistem Pemberi Rekomendasi)** course assignment, Semester 7 (2025)

## 📝 License

[MIT License](LICENSE). Copyright (c) 2026 Rifki Aditya Hariyanto. Keep this copyright notice when you copy or reuse the code. The license covers the source code only, not third-party data.

## 🙏 Acknowledgments

- Dataset: Music Sentiment Dataset
- Method: Content-Based Filtering with Cosine Similarity
- Framework: Flask, Scikit-learn

---

**Enjoy trying it out! 🎵✨**
