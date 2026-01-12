# Next.js Campaign Generator API

This is a Next.js project with a streaming API endpoint for generating marketing campaigns.

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create a `.env` file (copy from `.env.example`):
```bash
cp .env.example .env
```

3. Add your OpenAI API key to `.env`:
```
OPENAI_API_KEY=your_actual_api_key_here
```

## Running the Development Server

```bash
npm run dev
```

The server will start on [http://localhost:3000](http://localhost:3000)

## API Endpoint

**POST** `/api/generate-campaign`

### Request Body

```json
{
  "brand": "Nautica",
  "season": "summer",
  "failImage": false
}
```

All fields are optional and have defaults:
- `brand`: defaults to "Nautica"
- `season`: defaults to "summer"
- `failImage`: defaults to false (set to true to test image failure handling)

### Example cURL Command

```bash
curl -X POST http://localhost:3000/api/generate-campaign \
  -H "Content-Type: application/json" \
  -d '{"brand": "Nautica", "season": "summer"}'
```

The API returns a streaming NDJSON response with status updates and the final result.
