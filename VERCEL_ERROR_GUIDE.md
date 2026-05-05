# Vercel NOT_FOUND Error - Complete Guide

## 1. The Fix (What I Did)

### Files Modified:

| File | Change |
|------|--------|
| `vite.config.ts` | Changed `base: './'` → `base: '/'` |
| `vercel.json` | Simplified to use Vite framework preset |
| `public/_redirects` | Added SPA routing fallback: `/* /index.html 200` |

### How to Verify:

1. Push the changes to GitHub
2. Redeploy on Vercel
3. Visit your deployment URL

---

## 2. Root Cause Analysis

### What Was Wrong:

**Problem 1: `base: './'` in vite.config.ts**
- **What it was doing**: Using relative paths for assets
- **What it needed to do**: Use absolute paths (`/`) for Vercel hosting
- **Why it broke**: When Vercel served the site, it couldn't find assets like `/assets/index.js` because they were referenced as `./assets/index.js`

**Problem 2: Complex routing config**
- **What it was doing**: Trying to manually configure routes
- **What it needed to do**: Let Vercel's Vite preset handle it
- **Why it broke**: The complex config conflicted with Vercel's automatic SPA handling

**Problem 3: Missing `_redirects`**
- **What it was doing**: Letting Vercel 404 on direct URL visits
- **What it needed to do**: Fallback all routes to index.html
- **Why it broke**: SPA apps have client-side routing - the server doesn't know about `/about`, `/dashboard`, etc.

### What Conditions Triggered It:

- Visiting any URL that wasn't exactly `/`
- Trying to load assets on initial page load
- Refreshing the page on any route

### Misconceptions:

❌ "`./` is safer for relative paths" - No, Vercel expects absolute paths
❌ "I need complex vercel.json routes" - No, Vite preset handles it
❌ "Server should know about all client routes" - No, that's not how SPA works

---

## 3. Concept Teaching

### Why This Error Exists:

Vercel (and most static hosts) are designed to serve **files that exist on disk**. When you visit `/about`, Vercel looks for:
- `about.html`
- `about/index.html`

If neither exists, it returns 404.

### The SPA Mental Model:

```
┌─────────────────────────────────────────────────────────┐
│                      BROWSER                              │
│  ┌───────────────────────────────────────────────────┐  │
│  │  URL: /about                                       │  │
│  │  └─> Vue Router takes over (client-side routing)   │  │
│  │      └─> Shows About component without server      │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ↑
                          │
┌─────────────────────────────────────────────────────────┐
│                    VERCEL SERVER                         │
│  Gets request for /about                                 │
│  Doesn't find about.html                                 │
│  BUT... _redirects says: serve index.html instead!       │
│  └─> Serves index.html with 200 OK                       │
└─────────────────────────────────────────────────────────┘
```

### How This Fits Into Framework Design:

- **Vue/React/Svelte** = SPA (Single-Page Application)
- **One HTML file** = index.html
- **JavaScript** = handles all routing after load
- **Server** = just needs to always serve index.html

---

## 4. Warning Signs

### What to Look For:

| Warning Sign | Indication |
|--------------|------------|
| `base: './'` in Vite config | Will cause asset loading issues |
| Assets 404ing on production | Base path problem |
| Works locally but not on Vercel | Routing/redirects missing |
| 404 on page refresh | _redirects not configured |

### Similar Mistakes:

| Scenario | Mistake | Fix |
|----------|---------|-----|
| Netlify deployment | No `_redirects` | Same file, Netlify uses it too |
| GitHub Pages | Wrong `base` | Set to repo name |
| Custom Express server | No SPA fallback | `app.get('*', (req, res) => res.sendFile('index.html'))` |

### Code Smells:

```javascript
// ❌ Bad - relative paths
base: './'

// ❌ Bad - overcomplicating
"routes": [
  { "src": "/(.*)", "dest": "/index.html" }
]

// ❌ Bad - missing redirects entirely
// (no _redirects file)
```

---

## 5. Alternatives & Trade-offs

### Option 1: `_redirects` File (Recommended) ✅

```
/* /index.html 200
```

| Pros | Cons |
|------|------|
| Simple, 1 line | Vercel/Netlify only |
| Works immediately | Needs to be in `public/` folder |

### Option 2: `vercel.json` rewrites

```json
{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}
```

| Pros | Cons |
|------|------|
| Vercel-native | More config |
| Explicit | Slightly more complex |

### Option 3: `next.config.js` (if using Next.js)

```javascript
module.exports = {
  trailingSlash: true,
}
```

| Pros | Cons |
|------|------|
| Framework-integrated | Only for Next.js |

### Option 4: Serverless Function Fallback

```javascript
// api/[...path].ts
export default (req, res) => {
  res.sendFile(path.join(__dirname, '../dist/index.html'))
}
```

| Pros | Cons |
|------|------|
| Full control | Overkill for simple SPA |
| Can add logic | Slower (function invocation) |

---

## Quick Reference Cheat Sheet

```
✅ DO:
  - Set base: '/' in vite.config.ts
  - Add public/_redirects with "/* /index.html 200"
  - Use Vercel's Vite framework preset

❌ DON'T:
  - Set base: './'
  - Overcomplicate vercel.json routes
  - Forget the _redirects file

🔍 DEBUG:
  - Check Network tab for 404 assets
  - Check Vercel Build Logs
  - Try accessing /index.html directly
```

---

## Verify Your Fix Works

After deploying, test:

1. ✅ Root URL works: `https://your-site.vercel.app`
2. ✅ Direct link works: `https://your-site.vercel.app/any/path`
3. ✅ Refresh works: Refresh on any URL
4. ✅ Assets load: No 404s in Network tab

---

## Still Stuck?

Check Vercel Build Logs for:
- Build errors
- Output directory verification
- Environment variables set

Check Browser DevTools for:
- Console errors
- Network 404s
- Correct base URL in assets
