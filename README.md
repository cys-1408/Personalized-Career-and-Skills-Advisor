Career Advisor - Fullstack MVP

How to run:
1. Backend:
   cd backend
   python -m venv venv
   source venv/bin/activate  # or venv\Scripts\activate on Windows
   pip install -r requirements.txt
   copy .env.example to .env and set credentials
   uvicorn app.main:app --reload --port 8000

2. Frontend:
   cd frontend
   npm install
   npm run dev

Docker:
  docker-compose up --build

Notes:
- Replace ai_client.generate_text and embed_text with Vertex AI calls for production.
- Configure GOOGLE_APPLICATION_CREDENTIALS in backend/.env to enable Google Cloud services.
