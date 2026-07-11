# 🚀 AI Content Generator

An AI-powered content generation application built with **Python**, **Google Gemini AI**, and the **X (Twitter) API**. The project analyzes high-performing tweets, performs sentiment analysis, and generates engaging AI-powered content based on user prompts.

---

## 📖 Overview

AI Content Generator combines **Generative AI** with **social media analytics** to assist users in creating engaging content. The application retrieves tweets using the X (Twitter) API, analyzes engagement and sentiment using Google Gemini, and generates optimized content tailored to user prompts.

---

## ✨ Features

- 🤖 AI-powered content generation using Google Gemini
- 🐦 Tweet extraction using the X (Twitter) API
- 📊 Sentiment analysis of tweets
- 📈 Engagement-based tweet ranking
- ✍️ AI-generated tweet creation
- ⚡ Flask REST API for content generation
- 🧩 Modular Python architecture

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Python |
| AI Model | Google Gemini API |
| Social Media API | X (Twitter) API |
| Backend | Flask |
| Libraries | Tweepy, Pandas, Flask-CORS |
| Version Control | Git |
| Repository | GitHub |

---

## 📂 Project Structure

```text
AI-CONTENT-GENERATOR/
│
├── api.py                     # Flask REST API
├── create_tweet.py            # AI Tweet Generation
├── get-tweets.py              # Fetch tweets using X API
├── sentiment-analysis.py      # Analyze tweet sentiment
├── run_prompt.py              # Gemini AI integration
├── extracted_tweets.json      # Extracted tweets
├── analyzed_tweets.json       # Sentiment analysis output
├── app_response.json          # Generated responses
├── .gitignore
├── LICENCE
└── README.md
```

---

# ⚙️ Setup Instructions

## 1. Create a Virtual Environment

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 2. Install Required Packages

```bash
pip install flask
pip install flask-cors
pip install pandas
pip install tweepy
pip install google-genai
```

or

```bash
pip install -r requirements.txt
```

---

## 3. Configure Environment Variables

Create a `.env` file in the project root.

```env
API_KEY=your_gemini_api_key
API_SECRET=your_api_secret
ACCESS_TOKEN=your_access_token
ACCESS_TOKEN_SECRET=your_access_token_secret
BEARER_TOKEN=your_bearer_token
```

> **Important:** Never upload your `.env` file or API keys to GitHub.

---

# ▶️ Running the Project

### Fetch Tweets

```bash
python get-tweets.py
```

Downloads tweets from X (Twitter) using the configured API credentials.

---

### Analyze Tweet Sentiment

```bash
python sentiment-analysis.py
```

Uses Google Gemini AI to analyze tweet sentiment and engagement.

---

### Generate AI Content

```bash
python create_tweet.py
```

Generates AI-powered tweet content based on analyzed tweets.

---

### Run Flask API

```bash
python api.py
```

The application starts a Flask server.

Open your browser:

```
http://127.0.0.1:5000
```

Generate AI content using:

```
http://127.0.0.1:5000/generate?prompt=Your Prompt Here
```

---

# 📊 Workflow

```text
User Prompt
      │
      ▼
Flask API
      │
      ▼
Google Gemini AI
      │
      ▼
Content Generation
      │
      ▼
Generated Response
```

For tweet analysis:

```text
Twitter API
      │
      ▼
Fetch Tweets
      │
      ▼
Sentiment Analysis
      │
      ▼
Top Performing Tweets
      │
      ▼
Gemini AI
      │
      ▼
AI Generated Content
```

---

## 📸 Screenshots

Add screenshots of your application here.

Example:

- Home Page
- API Response
- Generated Content
- Sentiment Analysis Output

---

## 🎯 Use Cases

- AI Content Writing
- Tweet Generation
- Social Media Content Creation
- Prompt Engineering
- AI-assisted Marketing
- Sentiment Analysis
- Content Optimization

---

## 🚀 Future Enhancements

- Streamlit Web Interface
- User Authentication
- Multiple AI Model Support
- Export Generated Content
- Analytics Dashboard
- Multi-language Content Generation
- Cloud Deployment

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Yasaswi Sri**

GitHub: **https://github.com/yasaswisri**
