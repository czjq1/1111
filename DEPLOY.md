# Vercel 部署指南

## 部署步骤

### 1. 推送代码到 GitHub
```bash
cd ping
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/你的用户名/ping.git
git push -u origin main
```

### 2. 在 Vercel 导入项目
1. 访问 https://vercel.com 并登录
2. 点击 "New Project"
3. 选择 "Import Git Repository"
4. 选择您刚推送的 GitHub 仓库
5. 点击 "Import"

### 3. 配置环境变量
在 Vercel 项目设置中，添加以下环境变量：

| Name | Value |
|------|-------|
| `VITE_SUPABASE_URL` | `https://gqyhzmwsxblnladwusgu.supabase.co` |
| `VITE_SUPABASE_ANON_KEY` | `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi` |

### 4. 部署设置
- **Framework Preset**: Vite
- **Root Directory**: ./
- **Build Command**: npm run build
- **Output Directory**: dist

### 5. 点击 Deploy

## ⚠️ 重要提醒

**API Key 问题**：
- `sb_publishable_kgRBzg2Ge_Hx17dwI4LDXA_-G3yHhqi` 可能是您项目特有的 key
- 标准 Supabase anon key 应该是 JWT 格式，以 `eyJ...` 开头
- 如果部署后数据库连接失败，请从 Supabase Dashboard 获取正确的 anon key：
  1. 登录 https://supabase.com
  2. 进入项目 → Settings → API
  3. 复制 `anon public` 密钥

**数据库表**：
确保已在 Supabase 中创建 `comments` 表：

```sql
CREATE TABLE comments (
  id SERIAL PRIMARY KEY,
  author VARCHAR(100) NOT NULL,
  content TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

ALTER TABLE comments ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow public read-write" ON comments
  FOR ALL USING (true) WITH CHECK (true);
```

## 常见问题

### 1. 页面空白
- 检查浏览器控制台错误
- 确认环境变量配置正确
- 确认构建成功（查看 Vercel Build Logs）

### 2. 数据不显示
- 检查 Supabase API Key 是否正确
- 确认 comments 表已创建
- 检查浏览器 Network 标签查看 API 请求

### 3. 部署失败
- 查看 Vercel Build Logs
- 确认 package.json 的 build 命令正确
- 检查 node 版本（需要 >= 20.19.0）
