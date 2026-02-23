# AI-PR-Reviewer
AI PR Reviewer is an automated Pull Request review service that analyzes code changes and posts intelligent inline comments directly on Bitbucket Pull Requests.
It listens to webhook events, processes PR diffs using AI, prevents duplicate comments, and stores review metadata in PostgreSQL for scalable and production-ready usage.

---

## ✨ Features

- ✅ Inline PR comments (not activity comments)
- ✅ Duplicate comment prevention
- ✅ Commit-based re-review logic
- ✅ PostgreSQL-backed persistence
- ✅ Structured AI JSON review output
- ✅ Webhook-based automation
- 🔜 Multi-repo support
- 🔜 GitHub support
- 🔜 Merge blocking on critical issues
- 🔜 Metrics dashboard

---

## 🏗 Architecture Overview

Bitbucket Webhook  
↓  
Express Server (`/webhook`)  
↓  
Fetch PR Diff  
↓  
AI Review Engine  
↓  
Deduplication via Database  
↓  
Post Inline Comments  
↓  
Store Metadata & Logs  

---

## 📦 Tech Stack

- Node.js
- Express
- PostgreSQL
- Docker (recommended)
- Bitbucket REST API
- OpenAI API (or local LLM)

---

# 🛠 Installation Guide

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ai-pr-reviewer.git
cd ai-pr-reviewer

2️⃣ Install Dependencies
npm install 

3️⃣ Setup PostgreSQL (Recommended: Docker) 
Run PostgreSQL using Docker: docker run --name ai-pr-postgres \ -e POSTGRES_USER=postgres \ -e POSTGRES_PASSWORD=StrongPass123 \ -e POSTGRES_DB=ai_pr_reviewer \ -p 5432:5432 \ -v pgdata:/var/lib/postgresql/data \ -d postgres

4️⃣ Create Required Tables

Connect to PostgreSQL: docker exec -it ai-pr-postgres psql -U postgres Switch database: \c ai_pr_reviewer;
Create tables: 
CREATE TABLE pull_requests ( id SERIAL PRIMARY KEY, workspace VARCHAR(255) NOT NULL, repo_slug VARCHAR(255) NOT NULL, pr_id INTEGER NOT NULL, last_commit_hash VARCHAR(255), reviewed_at TIMESTAMP DEFAULT NOW(), UNIQUE (workspace, repo_slug, pr_id) ); 

CREATE TABLE review_comments ( id SERIAL PRIMARY KEY, workspace VARCHAR(255) NOT NULL, repo_slug VARCHAR(255) NOT NULL, pr_id INTEGER NOT NULL, file_path TEXT NOT NULL, line_number INTEGER NOT NULL, comment_hash TEXT NOT NULL, created_at TIMESTAMP DEFAULT NOW() );

CREATE TABLE ai_usage_logs ( id SERIAL PRIMARY KEY, workspace VARCHAR(255), repo_slug VARCHAR(255), pr_id INTEGER, tokens_used INTEGER, model VARCHAR(100), created_at TIMESTAMP DEFAULT NOW() ); Exit: \q 

⚙️ Environment Configuration
Create a .env file in the project root: 
PORT=3000 
# Bitbucket Credentials 
BITBUCKET_USERNAME=your-email@example.com 
BITBUCKET_API_TOKEN=your-bitbucket-api-token

# AI Provider OPENAI_API_KEY=your-openai-api-key 

# Database Configuration DB_USER=postgres DB_PASSWORD=StrongPass123 DB_HOST=127.0.0.1 DB_PORT=5432 DB_NAME=ai_pr_reviewer
Running the Server Run inside Linux or WSL: node src/server.js Expected output: Database connected AI PR Reviewer running on port 3000

