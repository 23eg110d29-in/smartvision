# Smart Vision Analyzer

A complete MERN stack application that allows users to upload images and uses the Google Gemini AI Vision API to analyze them automatically, extracting objects, categorizing, and generating detailed descriptions and tags.

## Tech Stack
- **Frontend**: React.js, Vite, Tailwind CSS, Axios
- **Backend**: Node.js, Express.js, Multer
- **Database**: MongoDB Compass, Mongoose
- **AI Vision**: Google Gemini API (`@google/generative-ai`)

## Features
- **Upload**: Drag and drop an image to automatically analyze it with AI.
- **AI Analysis**: Extracts a title, detailed description, detected objects, category, and tags.
- **Dashboard**: View all analyzed images in a responsive grid.
- **Manage**: View detailed analysis, update tags/categories, and delete analyses.

## Prerequisites
- Node.js (v18+)
- MongoDB (Running locally on default port 27017, typically via MongoDB Compass)

## Setup Instructions

1. **Clone or Extract the Application**
   Make sure you are in the project root directory (`ai application`).

2. **Environment Configuration**
   The `.env` file should be placed inside the `backend` directory with the following variables:
   ```env
   PORT=5000
   MONGO_URL=mongodb+srv://<your_mongo_url>
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   *(Note: For this setup, we have already copied `.env` into the `backend` folder).*

3. **Install Backend Dependencies & Run**
   Open a terminal and navigate to the backend folder:
   ```bash
   cd backend
   npm install
   npm run dev 
   # (Or `node server.js` to run normally)
   ```

4. **Install Frontend Dependencies & Run**
   Open a second terminal and navigate to the frontend folder:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

5. **Open the Application**
   Navigate to `http://localhost:5173` in your browser. The backend runs on `http://localhost:5000`.

## Architecture
- `backend/models`: Defines the Mongoose Schema for the Image Analysis.
- `backend/controllers`: Handles API logic (CRUD operations).
- `backend/routes`: Defines Express routes.
- `backend/utils`: Handles integration with the Google Gemini API.
- `backend/uploads`: Stores the uploaded images locally.
- `frontend/src/components`: Reusable UI components built with Tailwind CSS.

## API Endpoints
- `POST /api/analysis`: Upload image & Analyze
- `GET /api/analysis`: Get all analyses
- `GET /api/analysis/:id`: Get a single analysis
- `PUT /api/analysis/:id`: Update an analysis
- `DELETE /api/analysis/:id`: Delete an analysis
