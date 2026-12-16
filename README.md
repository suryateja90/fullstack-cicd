# fullstack-cicd

Minimal Angular + FastAPI monorepo for learning CI/CD with GitHub Actions.

## Run locally

Frontend:
    cd frontend
    npm ci
    npx ng test --watch=false
    npm run build
    npm start                 # http://localhost:4200

Backend:
    cd backend
    python -m venv .venv
    .venv\Scripts\activate    # Windows  (source .venv/bin/activate on Mac/Linux)
    pip install -r requirements.txt
    pytest
    uvicorn main:app --reload # http://localhost:8000/health

## Pipeline
.github/workflows/ci-cd.yml runs on every push / PR to main:
- frontend job: npm ci -> test -> build
- backend job:  pip install -> pytest
