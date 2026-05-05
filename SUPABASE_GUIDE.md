# Supabase 连接配置指南

## 📦 项目中已配置的 Supabase 文件

### 1. Vercel API 路由 (`api/comments.ts`)
后端 API，使用 Supabase REST API

### 2. Supabase 客户端 (`src/services/supabaseClient.ts`)
前端直接连接 Supabase 的客户端

### 3. 环境变量配置 (`.env.example`)
包含所有必要的环境变量

## 🔧 Supabase 配置步骤

### 第一步：在 Supabase 中创建数据表

登录 [Supabase Dashboard](https://supabase.com)，然后在 SQL Editor 中运行以下代码：

```sql
-- 创建评论表
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  author VARCHAR(100) NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 启用行级安全策略
ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

-- 创建公共读写策略
CREATE POLICY "Allow public read-write" ON comments
  FOR ALL USING (true) WITH CHECK (true);

-- 创建索引提升查询性能
CREATE INDEX idx_comments_created_at ON comments(created_at DESC);
```

### 第二步：配置环境变量

在 Vercel 项目中配置以下环境变量：

| 变量名 | 值 |
|--------|-----|
| `SUPABASE_URL` | `https://gqyhzmwsxblnladwusgu.supabase.co` |
| `SUPABASE_API_KEY` | `v9lJbjqqnqz3DXs4` |
| `SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi` |
| `VITE_API_URL` | `/api` |

### 第三步：本地开发环境

创建 `.env` 文件：

```env
SUPABASE_URL=https://gqyhzmwsxblnladwusgu.supabase.co
SUPABASE_API_KEY=v9lJbjqqnqz3DXs4
SUPABASE_PUBLISHABLE_KEY=sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi
VITE_API_URL=/api
```

## 🔌 两种连接方式

### 方式一：通过 Vercel API（推荐用于生产）

前端调用 `/api/comments`，Vercel API 转发到 Supabase：

```typescript
// API 端点
GET    /api/comments      - 获取评论列表
POST   /api/comments      - 创建评论
PATCH  /api/comments/:id  - 更新评论
DELETE /api/comments/:id  - 删除评论
```

### 方式二：前端直接连接 Supabase（用于测试）

使用 `src/services/supabaseClient.ts` 直接连接：

```typescript
import { commentService } from './services/supabaseClient';

// 获取评论
const result = await commentService.getComments(1, 10, 'created_at', 'desc');

// 创建评论
const newComment = await commentService.createComment('张三', '评论内容');

// 更新评论
await commentService.updateComment(1, '新内容');

// 删除评论
await commentService.deleteComment(1);
```

## 📡 API 测试

### 测试获取评论
```bash
curl "https://gqyhzmwsxblnladwusgu.supabase.co/rest/v1/comments?select=*&order=created_at.desc&limit=10"
```

### 测试创建评论
```bash
curl -X POST "https://gqyhzmwsxblnladwusgu.supabase.co/rest/v1/comments" \
  -H "apikey: v9lJbjqqnqz3DXs4" \
  -H "Authorization: Bearer v9lJbjqqnqz3DXs4" \
  -H "Content-Type: application/json" \
  -d '{"author":"测试用户","content":"这是一条测试评论"}'
```

### 测试删除评论
```bash
curl -X DELETE "https://gqyhzmwsxblnladwusgu.supabase.co/rest/v1/comments?id=eq.1" \
  -H "apikey: v9lJbjqqnqz3DXs4" \
  -H "Authorization: Bearer v9lJbjqqnqz3DXs4"
```

## 🛡️ 安全注意事项

1. **API Key 保护**：不要将 `SUPABASE_API_KEY` 暴露在前端代码中
2. **Row Level Security**：确保数据库启用了 RLS 策略
3. **环境变量**：生产环境务必使用 Vercel 环境变量，不要提交 `.env` 文件

## 📝 当前的 Supabase 配置

- **URL**: `https://gqyhzmwsxblnladwusgu.supabase.co`
- **API Key**: `v9lJbjqqnqz3DXs4`
- **Publishable Key**: `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi`
