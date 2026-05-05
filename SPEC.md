# Comment System Specification

## 1. Project Overview

**Project Name**: Comment System
**Project Type**: Full-stack Web Application
**Core Functionality**: A real-time comment management system allowing users to submit, view, delete, and manage comments with Supabase backend integration
**Target Users**: Website visitors who want to leave and manage comments

## 2. Technology Stack

- **Frontend**: Vue.js 3.5 with TypeScript, Vite
- **Backend**: Node.js with Express
- **Database**: Supabase (PostgreSQL)
- **Deployment**: Vercel

## 3. Supabase Configuration

- **API URL**: `https://gqyhzmwsxblnladwusgu.supabase.co/rest/v1/`
- **API Key**: `v9lJbjqqnqz3DXs4`
- **Publishable Key**: `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi`

## 4. Database Schema

### Table: `comments`

| Column      | Type        | Constraints                |
|-------------|-------------|----------------------------|
| id          | SERIAL      | PRIMARY KEY                |
| author      | VARCHAR(100)| NOT NULL                   |
| content     | TEXT        | NOT NULL                   |
| created_at  | TIMESTAMPTZ | DEFAULT NOW()              |
| updated_at  | TIMESTAMPTZ | DEFAULT NOW()              |

## 5. API Endpoints

### Comments API

| Method | Endpoint           | Description                |
|--------|--------------------|----------------------------|
| GET    | /api/comments      | Get all comments (paginated) |
| POST   | /api/comments      | Create a new comment       |
| DELETE | /api/comments/:id  | Delete a comment by ID     |
| PATCH  | /api/comments/:id  | Update a comment by ID     |

### Query Parameters

- `page` (GET): Page number (default: 1)
- `limit` (GET): Items per page (default: 10)
- `sort` (GET): Sort field (default: created_at)
- `order` (GET): Sort order (asc/desc, default: desc)

### Request/Response Formats

**POST /api/comments**
```json
{
  "author": "string (required, max 100 chars)",
  "content": "string (required, max 1000 chars)"
}
```

**Response**
```json
{
  "id": "number",
  "author": "string",
  "content": "string",
  "created_at": "ISO 8601 timestamp",
  "updated_at": "ISO 8601 timestamp"
}
```

**DELETE /api/comments/:id**
- Returns: 204 No Content on success

## 6. Frontend Components

### CommentForm.vue
- Author input field (required, max 100 characters)
- Content textarea (required, max 1000 characters)
- Submit button with loading state
- Form validation with error messages

### CommentList.vue
- Displays paginated list of comments
- Shows author, content, and formatted timestamp
- Delete button for each comment
- Loading and empty states

### CommentItem.vue
- Individual comment display
- Formatted date (relative time)
- Delete action

### Pagination.vue
- Page number buttons
- Previous/Next navigation
- Items per page selector

## 7. Functionality Requirements

### Core Features
1. **Submit Comment**: Users can submit new comments with author name and content
2. **View Comments**: Display all comments in a paginated list
3. **Delete Comment**: Remove comments by ID
4. **Update Comment**: Edit existing comment content
5. **Pagination**: Navigate through multiple pages of comments
6. **Sorting**: Sort comments by creation date (newest/oldest first)
7. **Real-time Updates**: Fetch latest comments on component mount

### Form Validation
- Author: Required, 1-100 characters
- Content: Required, 1-1000 characters
- Display inline validation errors

### Error Handling
- Network errors: Display user-friendly error messages
- API errors: Log to console, show user feedback
- Loading states: Show spinners during API calls

## 8. UI/UX Requirements

### Responsive Design
- Mobile: < 640px (single column, compact layout)
- Tablet: 640px - 1024px (comfortable spacing)
- Desktop: > 1024px (full layout with sidebar potential)

### Visual Style
- Clean, modern design
- Consistent color scheme
- Clear typography hierarchy
- Adequate whitespace

## 9. Deployment Configuration

### Vercel Setup
- Framework: Vercel with Node.js API routes
- Build Command: `npm run build`
- Output Directory: `dist`
- API Route: `/api/*` mapped to serverless functions

### Environment Variables (Vercel)
```
SUPABASE_URL=https://gqyhzmwsxblnladwusgu.supabase.co
SUPABASE_API_KEY=v9lJbjqqnqz3DXs4
SUPABASE_PUBLISHABLE_KEY=sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi
```

## 10. Project Structure

```
ping/
├── api/                    # Serverless API functions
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
└── tsconfig.json
```

## 11. Acceptance Criteria

1. ✅ User can submit a comment with author and content
2. ✅ Comments are displayed in a paginated list
3. ✅ User can delete their own comments
4. ✅ User can edit existing comments
5. ✅ Comments show formatted timestamps
6. ✅ Pagination controls work correctly
7. ✅ Sorting (newest/oldest) works correctly
8. ✅ Form validation prevents invalid submissions
9. ✅ Error messages display for failed operations
10. ✅ Application is responsive on mobile/tablet/desktop
11. ✅ Build completes successfully on Vercel
12. ✅ No console errors in production
