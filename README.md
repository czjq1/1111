# Comment System Deployment Guide

## Overview

This is a full-stack comment system built with Vue.js, Node.js, and Supabase. It supports comment submission, viewing, editing, and deletion with pagination and sorting capabilities.

## Project Structure

```
ping/
├── api/                    # Serverless API functions (Vercel)
│   └── comments.ts         # Comment CRUD endpoints
├── src/                    # Vue.js frontend
│   ├── components/         # Vue components
│   │   ├── CommentForm.vue
│   │   ├── CommentList.vue
│   │   ├── CommentItem.vue
│   │   └── Pagination.vue
│   ├── services/           # API service layer
│   │   └── commentService.ts
│   ├── types/              # TypeScript interfaces
│   │   └── comment.ts
│   ├── App.vue
│   └── main.ts
├── public/
├── package.json
├── vite.config.ts
├── vercel.json
└── SPEC.md
```

## Prerequisites

- Node.js 20.19.0 or higher
- npm or yarn
- A Supabase account with database access
- Vercel CLI (for local deployment testing)

## Supabase Database Setup

1. Log in to your Supabase dashboard at https://supabase.com
2. Navigate to your project
3. Go to **SQL Editor** and run the following SQL to create the comments table:

```sql
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  author VARCHAR(100) NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row Level Security (optional)
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- Allow public read and write
CREATE POLICY "Allow public read-write" ON comments
  FOR ALL USING (true) WITH CHECK (true);
```

## Vercel Deployment

### Method 1: Deploy via Vercel Dashboard

1. Visit https://vercel.com and log in
2. Click "New Project"
3. Import your Git repository or upload the project folder
4. Configure environment variables (see below)
5. Click "Deploy"

### Method 2: Deploy via Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Navigate to project directory
cd ping

# Login to Vercel
vercel login

# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

## Environment Variables Configuration

In your Vercel project dashboard, go to **Settings → Environment Variables** and add the following variables:

| Variable Name | Value | Description |
|--------------|-------|-------------|
| `SUPABASE_URL` | `https://gqyhzmwsxblnladwusgu.supabase.co` | Supabase project URL |
| `SUPABASE_API_KEY` | `v9lJbjqqnqz3DXs4` | Supabase API key |
| `SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi` | Supabase publishable key |
| `VITE_API_URL` | `/api` | API base URL for frontend |

### Environment Variables for Local Development

Create a `.env` file in the project root (do not commit this file):

```env
SUPABASE_URL=https://gqyhzmwsxblnladwusgu.supabase.co
SUPABASE_API_KEY=v9lJbjqqnqz3DXs4
SUPABASE_PUBLISHABLE_KEY=sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi
VITE_API_URL=/api
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/comments` | Get paginated comments |
| `POST` | `/api/comments` | Create a new comment |
| `PATCH` | `/api/comments/:id` | Update a comment |
| `DELETE` | `/api/comments/:id` | Delete a comment |

### Query Parameters for GET

- `page` - Page number (default: 1)
- `limit` - Items per page (default: 10)
- `sort` - Sort field (default: created_at)
- `order` - Sort order: asc or desc (default: desc)

### Request/Response Examples

**POST /api/comments**
```json
Request:
{
  "author": "John Doe",
  "content": "This is a test comment"
}

Response:
{
  "id": 1,
  "author": "John Doe",
  "content": "This is a test comment",
  "created_at": "2026-05-04T12:00:00.000Z",
  "updated_at": "2026-05-04T12:00:00.000Z"
}
```

**GET /api/comments?page=1&limit=10**
```json
{
  "data": [...],
  "total": 50,
  "page": 1,
  "limit": 10,
  "totalPages": 5
}
```

## Local Development

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open http://localhost:5173 in your browser

Note: For local API testing, you may need to run a local backend server. The Vue frontend proxies `/api` requests to `http://localhost:3000`.

## Build for Production

```bash
npm run build
```

The build output will be in the `dist/` directory.

## Troubleshooting

### Common Issues

1. **CORS Errors**: Ensure your Supabase project allows requests from your deployment domain.

2. **API Returns 500**: Check that the Supabase environment variables are correctly set in Vercel.

3. **Build Fails**: Make sure Node.js version is 20.19.0 or higher. Check that all dependencies are installed.

4. **Comments Not Loading**: Verify the Supabase database table exists and has the correct schema.

### Logs

- Vercel Function Logs: Vercel Dashboard → Project → Functions → Select Function
- Local Development: Check terminal output

## Security Notes

- Never commit `.env` files or expose API keys in client-side code
- The Supabase API key provided is a service role key; consider using Row Level Security
- For production, use environment variables in Vercel and never hardcode credentials

## License

MIT
