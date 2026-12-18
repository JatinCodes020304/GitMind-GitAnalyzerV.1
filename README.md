# GitMind AI — GitHub Developer Intelligence Platform

GitMind AI analyzes public GitHub profiles and transforms repository activity and developer metadata into structured insights.

It provides profile analytics, repository statistics, programming-language breakdowns, contribution activity, developer comparison, and optional AI-generated developer profiles.

**Live Demo:** https://gitmindgitapp.vercel.app/

**GitHub:** https://github.com/JatinCodes020304/GitMind-GitAnalyzerV.1

## Overview

Understanding a developer's GitHub profile often requires manually exploring repositories, programming languages, contributions, and project activity.

GitMind brings these insights together in one dashboard.

It also offers an optional AI-powered analysis that interprets public developer metadata to identify likely areas of focus, project types, strengths, and possible next steps.

## Features

### 1. GitHub Profile Analytics

- Profile bio and account information.
- Followers and following.
- Account age.
- Public repository statistics.

### 2. Repository Insights

- Repository stars and forks.
- Open issues.
- Repository sizes.
- Separation of original repositories and forks.

### 3. Programming Language Analysis

Displays the primary-language distribution across original repositories.

The language breakdown is based on repository primary-language metadata, not total lines of code.

### 4. Developer Activity

- Recent public GitHub events.
- Contribution calendar and heatmap.
- GitHub REST and GraphQL integration.

The contribution heatmap requires a configured GitHub token on the backend.

### 5. Developer Comparison

Compare two public GitHub profiles side by side using their available public metadata.

### 6. AI Developer Profile

An optional AI analysis powered by Google Gemini or Groq.

It generates insights about:

- Likely development focus.
- Project types.
- Technical strengths.
- Notable projects.
- Suggested areas for improvement.

The AI feature uses public metadata and repository information. It should not be interpreted as a verified assessment of a developer's actual coding ability.

### 7. Reliability and Performance

- In-memory caching.
- Stale-data fallback.
- Circuit breaker.
- Retry handling.
- Rolling-window rate limiting.
- Case-insensitive username handling.

### 8. Shareable Dashboards

Individual dashboards and developer comparisons support shareable URLs.

Examples:

```text
/dashboard/torvalds
/compare/torvalds/gaearon
```

## Architecture

```text
              React Frontend
                 (Vercel)
                    |
                    | REST API
                    v
             Spring Boot API
                 (Render)
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
    GitHub API    AI Layer    PostgreSQL
    REST/GraphQL  Gemini/Groq  AI Reports
        |
        v
  Cache + Retry +
  Circuit Breaker +
  Rate Limiter
```

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS |
| Routing | React Router 7 |
| Data fetching | TanStack Query |
| Charts | Recharts |
| Backend | Java 21, Spring Boot 3.3 |
| Persistence | Spring Data JPA |
| Database | PostgreSQL |
| Caching | Caffeine |
| Resilience | Resilience4j |
| AI | Gemini, Groq |
| API Integration | GitHub REST and GraphQL |
| Deployment | Vercel, Render, Docker |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/github/{username}` | Profile and repository analytics |
| GET | `/api/github/{username}/contributions` | Contribution calendar |
| GET | `/api/ai/summary/{username}` | AI-generated developer profile |
| GET | `/actuator/health` | Backend health check |

## How Reliability Is Handled

GitHub API calls are subject to rate limits and network failures.

GitMind uses several techniques to improve reliability:

- **Caching:** Reduces repeated requests for the same profile.
- **Stale fallback:** Can serve previously cached information when fresh data cannot be retrieved.
- **Retries:** Handles selected transient failures.
- **Circuit breaker:** Prevents repeated calls to an unhealthy external service.
- **Rate limiting:** Restricts excessive requests from individual clients.

The backend uses a rolling-window rate limiter configured for 30 requests per 60 seconds per client.

## Local Development

### Requirements

- Java 21
- Maven
- Node.js 22
- PostgreSQL

### 1. Clone the Repository

```bash
git clone https://github.com/JatinCodes020304/GitMind-GitAnalyzerV.1.git
cd GitMind-GitAnalyzerV.1
```

### 2. Configure PostgreSQL

Create a database named:

```sql
CREATE DATABASE gitmind;
```

Configure database credentials using environment variables:

```text
SPRING_DATASOURCE_URL
SPRING_DATASOURCE_USERNAME
SPRING_DATASOURCE_PASSWORD
```

### 3. Start the Backend

```bash
cd backend
mvn spring-boot:run
```

### 4. Start the Frontend

Open another terminal:

```bash
cd app
npm ci
npm run dev
```

Open:

```text
http://localhost:3000
```

The development server proxies `/api` requests to the backend on port 8080.

## Configuration

Backend environment variables:

| Variable | Purpose |
|---|---|
| `GITHUB_TOKEN` | Enables contribution heatmap and higher GitHub API quota |
| `GEMINI_API_KEY` | Enables Gemini AI analysis |
| `GROQ_API_KEY` | Enables Groq AI analysis |
| `AI_PROVIDER` | Selects `auto`, `gemini`, or `groq` |
| `GROQ_MODEL` | Optional Groq model override |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |
| `SPRING_DATASOURCE_URL` | PostgreSQL connection |
| `SPRING_DATASOURCE_USERNAME` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | Database password |

Frontend build-time variable:

```text
VITE_API_URL
```

Never expose API keys or database credentials in frontend code or commit them to GitHub.

## Deployment

### Backend — Render

- Create a new Web Service.
- Select Docker as the runtime.
- Set the root directory to `backend`.
- Configure the required environment variables.
- Set the health-check path to `/actuator/health`.

### Frontend — Vercel

- Import the GitHub repository.
- Set the root directory to `app`.
- Configure `VITE_API_URL` with the backend URL.
- Deploy the frontend.

The application also includes Docker Compose configuration for running PostgreSQL, backend, and frontend services together.

## Testing

Backend:

```bash
cd backend
mvn test
```

Frontend:

```bash
cd app
npm run lint
npm run build
```

The backend tests cover AI caching, provider fallback, prompt validation, rate limiting, fork-aware repository totals, and GitHub API error handling.

## Limitations

- The application currently analyzes public GitHub information only.
- There is no user authentication.
- AI reports can be inaccurate and should be treated as interpretations rather than verified conclusions.
- Repository fetching is capped at 1,000.
- Language charts represent repository primary languages, not lines of code.
- Free hosting can result in cold starts.
- Rate limiting is instance-local rather than distributed.

## Future Improvements

- Source-code-level repository analysis.
- Better AI evidence attribution.
- User authentication and saved profiles.
- Distributed rate limiting.
- Persistent caching.
- Background analysis jobs.
- More detailed repository-level engineering metrics.

## License

Add a license of your choice before distributing the project under an open-source license.
