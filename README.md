# FinTrack

## Run with Docker

1. Install Docker Desktop.
2. Start Docker Desktop and wait for the engine to be ready.
3. From the project root, run:

```bash
docker compose up --build
```

This starts:
- MongoDB on port 27017
- Backend API on port 5000
- Frontend on port 5173

### Access
- Frontend: http://localhost:5173
- Backend: http://localhost:5000

## Deploy to Render

This copy is prepared for a single Render web service:

1. Create a new Web Service on Render.
2. Connect this folder as the repository root.
3. Use these values:
   - Build Command: npm install && npm run build
   - Start Command: npm start
4. Add these environment variables:
   - MONGO_URI: your MongoDB Atlas connection string, for example mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/fintrack?retryWrites=true&w=majority
   - JWT_SECRET: a long random secret string
   - CLIENT_URL: your Render frontend URL or https://your-app.onrender.com
   - NODE_ENV: production

### Render dashboard checklist
- Root Directory: leave blank unless you deploy from a subfolder
- Runtime: Node
- Region: choose the closest region to your users
- Plan: free or paid depending on your needs

Render will build the Vite frontend and serve it from the Express backend.
