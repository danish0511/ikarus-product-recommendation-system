# Ikarus – Product Recommendation System

Ikarus is a full-stack product recommendation platform that uses AI and machine learning to help users discover products they'll love. The system analyzes product descriptions using embeddings, provides insights into pricing and brand trends, and ties everything together with a clean, responsive frontend.

I built this to understand how real e-commerce sites handle recommendations—everything from processing raw data to training ML models to serving results through a REST API.

---

## What Makes It Cool

- **Smart search** – Finds products based on meaning, not just keyword matching
- **Data insights** – See price distributions, popular brands, and category breakdowns
- **Image handling** – Built-in proxy so product images load without CORS headaches
- **Single-page app** – React frontend bundled with the FastAPI backend for easy deployment
- **Ready for production** – One-click deploy to Render (or any platform that supports Python)

---

## How Everything's Organized

```text
ikarus-recommendation-app/
├─ backend/
│  ├─ app.py                # FastAPI entrypoint
│  ├─ data/
│  │  ├─ products.csv       # Raw dataset
│  │  └─ products_clean.csv # Preprocessed dataset
│  ├─ models/
│  │  └─ recommender.py     # Content-based recommendation engine
│  ├─ utils/
│  │  └─ config.py          # Settings (paths, embedding model, etc.)
│  └─ requirements.txt      # Python dependencies
├─ frontend/                # React/Vite frontend
└─ README.md
```

## Tech Stack Breakdown

This project touches on several areas I wanted to explore: machine learning, NLP, computer vision, generative AI, and modern web development. Here's what I used and why:

---

### Backend

**FastAPI** – I went with FastAPI because it's ridiculously fast and has built-in async support. Plus, the automatic API docs at `/docs` are a lifesaver during development.

**Uvicorn** – Standard ASGI server for running FastAPI in production. Nothing fancy, just works.

**Pandas & NumPy** – Essential for data wrangling. I use these to clean the product dataset, handle missing values, and generate analytics.

**Scikit-learn** – Handles the ML side of things—mainly for cosine similarity calculations and any clustering I might add later.

---

### NLP (Natural Language Processing)

**Hugging Face Transformers** – Specifically SentenceTransformers with the `all-MiniLM-L6-v2` model. This generates embeddings from product descriptions, which lets me compare products semantically rather than just matching exact words.

**spaCy** (optional) – For more advanced text preprocessing if needed—stuff like lemmatization and entity extraction. Haven't fully integrated it yet but it's on the roadmap.

**Why embeddings?**  
Think of them as a way to convert text into numbers that capture meaning. When someone searches for "comfortable running shoes," the embedding can match that with products described as "athletic footwear with cushioned soles"—even though the exact words don't match.

---

### Computer Vision

**CNN / Vision Transformers** – I'm experimenting with ViT and ResNet for image-based features. The idea is to extract visual embeddings from product images so recommendations can consider both text descriptions and visual similarity.

This helps when product descriptions are sparse or when users care more about how something looks than what the description says.

---

### Generative AI

**Lightweight models (GPT-2, DistilGPT, or API calls)** – Used to generate product descriptions when the original data is lacking. For example, if a product only has a title, I can use a small language model to create a more detailed, engaging description.

This makes the dataset richer and improves the quality of recommendations since the embedding model has more text to work with.

---

### Vector Search

**FAISS** – Facebook's library for efficient similarity search. Once I have embeddings for all products, FAISS lets me quickly find the most similar ones to a user's query.

Without something like FAISS, searching through thousands of high-dimensional vectors would be painfully slow. This makes real-time recommendations actually feasible.

---

### Frontend

**React + Vite** – I picked Vite over Create React App because it's way faster during development. Hot module replacement is nearly instant.

**TailwindCSS** (optional) – For styling without writing a ton of custom CSS. I'm not a designer, so utility classes help me prototype quickly.

**Axios / Fetch** – Standard stuff for calling the backend API. I'm using Axios but honestly either works fine.

**How it works:**  
User types something like "wireless headphones under $50" → frontend sends that to `/api/recommend` → backend returns matching products → frontend displays them nicely with images and prices.

---

### Analytics & Visualization

**Matplotlib / Seaborn** – For generating static visualizations during EDA. Helped me understand the dataset before building the recommendation engine.

**Pandas Profiling** – Generates a full exploratory data analysis report with one line of code. Super useful for spotting data quality issues.

**Recharts / Chart.js** – For interactive charts in the frontend. Users can see stuff like price distributions and popular categories without leaving the app.

---

### Deployment

**Render** – I went with Render because it's simple and free for small projects. The nice thing is I can serve both the backend and frontend from the same service, so there's no need to manage multiple deployments or deal with CORS between domains.

---

##  Running This Locally

Here's how to get everything up and running on your machine:

---

### 1. Clone the repository

```bash
git clone https://github.com/danish0511/ikarus-product-recommendation-system.git
cd ikarus-product-recommendation-system
```

### 2. Setup and run the Backend (FastAPI)

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate   # Windows
# source .venv/bin/activate   # Linux/Mac

pip install -r requirements.txt
```

Run the backend:

```bash
uvicorn backend.app:app --reload --port 8000
```

### 3. Setup and run the Frontend (React + Vite)

```bash
cd ../frontend
npm install
npm run dev
```

### 4. Using the Application

Open your browser and go to http://127.0.0.1:5173

Type in what you're looking for—something like "red running shoes" or "gaming laptop under 1000"

The frontend sends your query to the backend at `/api/recommend`, which returns personalized product matches

Want to see analytics? Check out `/api/analytics` or use the analytics tab in the frontend to explore price trends, top brands, and category distributions

---