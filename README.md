# Reddit Sentiment Analysis Project

What's being built:

![alt text](assets/reddit-project.png)

# Reddit Sentiment Analysis Pipeline

A real-time, event-driven pipeline that streams live Reddit posts, scores their sentiment, and serves the results on a live dashboard — built as a set of independent microservices orchestrated with Docker Compose.

## How it works

```
Reddit API (PRAW) → RabbitMQ → Consumer → Model Server (VADER) → MongoDB → FastAPI → Streamlit Dashboard
```

1. **`reddit-producer`** streams live submissions from a target subreddit via PRAW and publishes each post to a RabbitMQ queue. Includes a `MockRedditFetcher` simulation mode for testing without hitting Reddit's API.
2. **`reddit-consumer`** consumes queued posts, sends the title and body text to the model server for inference, and persists the enriched post (with sentiment labels) to MongoDB.
3. **`model-server`** is a FastAPI service wrapping VADER sentiment analysis, exposing a `/get-inference` endpoint and Prometheus metrics (`/metrics`) for request count, error count, and latency.
4. **`api`** is a FastAPI backend that queries MongoDB and serves aggregated sentiment data to the frontend, also instrumented with Prometheus metrics.
5. **`streamlit-app`** is the live dashboard that visualizes sentiment trends over time.

All services are containerized and wired together with `docker-compose.yml`, including RabbitMQ (with management UI), MongoDB, and Mongo Express for DB inspection.

## Tech Stack

- **Streaming:** RabbitMQ, PRAW (Reddit API wrapper)
- **Backend:** FastAPI, Pydantic, Uvicorn
- **ML:** VADER Sentiment Analysis
- **Storage:** MongoDB
- **Observability:** Prometheus metrics (request counts, latency, error rates)
- **Frontend:** Streamlit
- **Infra:** Docker, Docker Compose

## Running it

```bash
git clone https://github.com/Nirbhay-Ghagre/Reddit-Sentiment-Analysis.git
cd Reddit-Sentiment-Analysis
# add your Reddit API credentials + RabbitMQ config to a .env file
docker-compose up --build
```

Then visit:
- Dashboard: `http://localhost:8501`
- API: `http://localhost:8000`
- RabbitMQ management: `http://localhost:15672`
- Mongo Express: `http://localhost:8081`

## Suggested "About" section (GitHub sidebar)

> Real-time Reddit sentiment analysis pipeline built with a producer-consumer architecture (RabbitMQ), FastAPI microservices, VADER sentiment scoring, MongoDB, and a live Streamlit dashboard — fully containerized with Docker Compose.

**Topics:** `python` `fastapi` `rabbitmq` `mongodb` `docker` `streamlit` `sentiment-analysis` `microservices` `praw` `prometheus`
