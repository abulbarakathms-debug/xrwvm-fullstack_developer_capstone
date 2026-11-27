# Best Cars Dealership — Full Stack Developer Capstone

**Repository name:** xrwvm-fullstack_developer_capstone  
**Project name:** Best Cars Dealership (Cars Dealership Full Stack Application)

A national car dealership web application that lets users browse dealerships across the US, filter them by state, read customer reviews with sentiment analysis, and post their own reviews after signing in.

## Architecture

| Component | Technology | Purpose |
|---|---|---|
| Web app | Django | Authentication, car makes/models (SQLite), proxy to backend services |
| Frontend | React | Login, Register, Dealers, Dealer details, Post review pages |
| Dealer & review API | Node.js / Express + MongoDB | `/fetchDealers`, `/fetchDealers/:state`, `/fetchDealer/:id`, `/fetchReviews/dealer/:id`, `/insert_review` |
| Sentiment analyzer | Flask + NLTK VADER | `/analyze/<text>` returns positive / neutral / negative |
| CI/CD | GitHub Actions | Lints Python (flake8) and JavaScript (JSHint) |
| Deployment | Docker, Kubernetes, IBM Code Engine | Containerised deployment of each service |

## Running locally

```bash
# Dealer & review service
cd server/database
docker build . -t nodeapp && docker-compose up

# Sentiment analyzer
cd server/djangoapp/microservices
docker build . -t us.icr.io/${SN_ICR_NAMESPACE}/senti_analyzer

# Frontend
cd server/frontend && npm install && npm run build

# Django
cd server
pip install -r requirements.txt
python manage.py makemigrations && python manage.py migrate
python manage.py runserver
```
