# Create Slides

Build a fully functional presentation slides app — either deployed online (Next.js + Vercel + GitHub storage) or as a standalone local HTML file.

---

## Phase 1 — Requirements Gathering

Ask the user the following questions. Ask them **all at once** in a single message, numbered. Wait for the user's full response before continuing.

```
以下是我需要了解的信息，请逐一回答：

1. **主题与用途** — 这个 Slides 讲什么？用于什么场合？（内部培训 / 客户演示 / 公开分享）

2. **部署方式** — 需要发布到线上让别人通过链接访问吗？
   - 是 → 线上模式（Next.js + Vercel，生成编辑页 + 只读分享页）
   - 否 → 本地模式（单个 HTML 文件，双击打开，localStorage 保存）

3. **章节与内容** — 大概有几个章节？每个章节的标题和核心要点是什么？
   你可以直接粘贴已有的材料、大纲或笔记，我来帮你梳理成页面结构。

4. **功能需求** — 需要以下功能吗？（说不需要的可以跳过）
   - 图片粘贴 + 自由拖拽定位
   - 自由文字框（随意拖放到 canvas 任意位置）
   - 分享用只读页面（线上模式自动包含）

5. **设计风格** — 偏好哪种？
   - 深色科技（深蓝底色，适合技术类）
   - 浅色商务（白底，适合汇报/客户）
   - 极简（纯白，最简洁）

6. **账号准备**（仅线上模式需要）
   - 有 GitHub 账号和 Personal Access Token（repo 权限）吗？
   - 有 Vercel 账号吗？（没有可以免费注册）
```

---

## Phase 2 — Summarize & Confirm

After the user answers, do the following:

1. **If the user provided raw materials** (notes, bullet points, paragraphs): analyze them and propose a slide-by-slide structure. Infer logical groupings, create section titles, and map content to appropriate slide types.

2. Present a complete summary in this format:

```
── 项目确认清单 ──────────────────────────

主题：[主题]
部署：[线上 / 本地]
风格：[深色科技 / 浅色商务 / 极简]

Slides 结构：
  封面       → [标题] / [副标题] / 分享人 / 日期
  概要       → [章节列表]
  [章节1]    → [页面1标题] / [页面2标题] / ...
  [章节2]    → ...
  结尾       → Thanks

功能：
  ✓ 编辑/预览模式切换
  ✓ TOC 侧边栏导航
  [✓ 图片粘贴 + 拖拽] (如需要)
  [✓ 自由文字框]      (如需要)
  [✓ /view 只读分享页] (线上模式)

交付物：
  [线上] 编辑页 URL + 只读分享 URL
  [本地] slides.html 文件

─────────────────────────────────────────

确认无误请回复「开始」，需要修改请直接说。
```

**Do not write any code until the user replies "开始" or equivalent confirmation.**

---

## Phase 3 — Execution

### Online Mode

Execute in this exact order. Complete each step fully before the next.

**Step 1 — Project scaffold**

Create a Next.js 14 project with pages router:

```bash
npx create-next-app@14 [project-name] --no-typescript --no-tailwind --no-eslint --no-app --no-src-dir --import-alias "@/*"
cd [project-name]
```

Create `pages/api/slides.js` — GitHub Contents API backend:

```js
export const config = { api: { bodyParser: { sizeLimit: '20mb' } } };

const GITHUB_REPO = '[owner]/[repo]-storage';
const GITHUB_FILE = 'slides.json';
const GITHUB_API = `https://api.github.com/repos/${GITHUB_REPO}/contents/${GITHUB_FILE}`;

async function getFile(token) {
  const r = await fetch(GITHUB_API, {
    headers: { Authorization: `token ${token}`, Accept: 'application/vnd.github.v3+json' },
    cache: 'no-store',
  });
  if (!r.ok) throw new Error(`GitHub GET failed: ${r.status}`);
  const data = await r.json();
  const sha = data.sha;
  let raw;
  if (data.encoding === 'none' || !data.content) {
    if (!data.download_url) throw new Error('File >1MB and no download_url');
    const rawR = await fetch(`${data.download_url}&nocache=${Date.now()}`, {
      headers: { Authorization: `token ${token}` }, cache: 'no-store',
    });
    if (!rawR.ok) throw new Error(`Raw download failed: ${rawR.status}`);
    raw = (await rawR.text()).trim();
  } else {
    raw = Buffer.from(data.content, 'base64').toString('utf-8').trim();
  }
  if (!raw) return { parsed: { slides: [] }, sha, empty: true };
  return { parsed: JSON.parse(raw), sha, empty: false };
}

async function putFile(token, payload, sha) {
  const jsonStr = JSON.stringify(payload);
  if (!jsonStr || jsonStr.length < 10) throw new Error('Invalid payload, refusing write');
  const content = Buffer.from(jsonStr).toString('base64');
  const r = await fetch(GITHUB_API, {
    method: 'PUT',
    headers: { Authorization: `token ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ message: 'update slides', content, sha }),
  });
  if (!r.ok) {
    const err = await r.text();
    throw new Error(`GitHub PUT failed: ${r.status} — ${err.slice(0, 200)}`);
  }
  return r.json();
}

export default async function handler(req, res) {
  const token = process.env.GITHUB_SLIDES_TOKEN;
  if (!token) return res.status(500).json({ error: 'GITHUB_SLIDES_TOKEN not configured' });
  if (req.method === 'GET') {
    try {
      const { parsed, empty } = await getFile(token);
      if (empty) return res.json({ slides: null, error: 'Cloud file is empty' });
      return res.json({ slides: parsed.slides || null });
    } catch (e) {
      return res.json({ slides: null, error: e.message });
    }
  }
  if (req.method === 'POST') {
    try {
      const { slides: browserSlides } = req.body;
      if (!browserSlides || !Array.isArray(browserSlides) || browserSlides.length === 0)
        return res.status(400).json({ error: 'Invalid or empty slides data' });
      const { sha } = await getFile(token);
      await putFile(token, { slides: browserSlides, updatedAt: new Date().toISOString() }, sha);
      return res.json({ ok: true, total: browserSlides.length });
    } catch (e) {
      return res.status(500).json({ error: e.message });
    }
  }
  return res.status(405).end();
}
```

**Step 2 — Build `pages/index.js`**

Build the full editor with:
- Color constants matching chosen style (dark/light/minimal)
- `INITIAL_SLIDES` array matching confirmed slide structure
- All required slide type components (cover, agenda, content, two-col, code, blank, thanks — only include what the structure needs)
- `SlideContent` switch dispatcher
- `DraggableImage` + `DraggableTextBox` components (if user requested free canvas)
- Canvas with dynamic minHeight based on image/textbox positions
- `TOCPanel` with collapsible groups and drag-to-reorder
- Save to cloud (POST /api/slides) with loading state
- Load from cloud (GET /api/slides) on mount
- Edit mode toggle button
- Keyboard navigation (ArrowLeft/ArrowRight)
- Browser tab title matching project name

**Step 3 — Build `pages/view.js`** (read-only sharing page)

- Same slide renderers but all `contentEditable` removed
- Static image + textbox components (no drag)
- Polls `/api/slides` every 30 seconds
- Collapsible TOC sidebar (toggle button in top bar)
- Keyboard navigation
- No save/edit controls

**Step 4 — Storage repo**

Create a GitHub repo named `[project-name]-storage` via API:

```bash
curl -s -X POST https://api.github.com/user/repos \
  -H "Authorization: token [GITHUB_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{"name": "[project-name]-storage", "private": false, "auto_init": true}'
```

Initialize `slides.json` with the confirmed slide structure as the initial content (all slides pre-populated with their content from Phase 2).

**Step 5 — Deploy to Vercel**

```bash
npx vercel --prod
```

Set environment variable:
```bash
npx vercel env add GITHUB_SLIDES_TOKEN production
# paste the GitHub token when prompted
npx vercel --prod  # redeploy with env var
```

After deploy, disable SSO protection so the URL is publicly accessible without Vercel login:
```bash
# Get project ID from .vercel/project.json, then:
curl -s -X PATCH "https://api.vercel.com/v9/projects/[PROJECT_ID]?teamId=[TEAM_ID]" \
  -H "Authorization: Bearer [VERCEL_TOKEN]" \
  -H "Content-Type: application/json" \
  -d '{"ssoProtection": {"deploymentType": "preview"}}'
```

**Step 6 — Report URLs**

```
── 完成 ──────────────────────────────────
编辑页：https://[project-name].vercel.app
分享页：https://[project-name].vercel.app/view
─────────────────────────────────────────
```

---

### Local Mode

**Step 1 — Generate `slides.html`**

Generate a single self-contained HTML file with:
- All CSS inline in `<style>` — use chosen color palette
- All JS inline in `<script>` — vanilla JS, zero dependencies
- `SLIDES` array initialized with the confirmed slide structure and content
- `localStorage` auto-save (debounced 1s after any change)
- Slide renderer supporting: cover, agenda, content, two-col, code, blank, thanks
- Edit mode toggle (click title/content to edit inline)
- TOC sidebar (collapsible)
- Keyboard navigation
- Top bar with: slide counter, prev/next buttons, edit toggle, save status
- "Export JSON backup" button → downloads current slides as `.json`
- "Import JSON" button → restores from a `.json` file
- "Export as HTML" button → downloads current state as a fresh self-contained `.html`

**Step 2 — Save the file**

Write `slides.html` to the current working directory (or user-specified path).

**Step 3 — Report**

```
── 完成 ──────────────────────────────────
文件：[path]/slides.html
打开方式：直接双击，或 open slides.html
数据保存：浏览器 localStorage（自动）
备份：点击"导出 JSON"保存到本地文件
─────────────────────────────────────────
```

---

## Design Palettes

### Dark Tech (深色科技)
```
bg: #0F172A      bgSlide: #1E293B    border: #334155
text: #F1F5F9    muted: #94A3B8      navy: #1E3A5F
blue: #2563EB    orange: #EA580C
```

### Light Business (浅色商务)
```
bg: #F8FAFC      bgSlide: #FFFFFF    border: #E2E8F0
text: #1E293B    muted: #64748B      navy: #1E3A5F
blue: #2563EB    orange: #EA580C
```

### Minimal (极简)
```
bg: #FFFFFF      bgSlide: #F9FAFB    border: #F0F0F0
text: #111111    muted: #888888      navy: #222222
blue: #000000    orange: #555555
```

---

## Slide Type Reference

When building slide components, use these structures:

| Type | Data fields | Layout |
|---|---|---|
| `cover` | title, subtitle, presenter, date | centered, large title |
| `agenda` | title, items[{num,title,sub}] | 2-col grid of numbered cards |
| `content` | title, intro, cards[{title,body}] | title + card grid |
| `two-col` | title, left{title,points[]}, right{title,points[]} | 50/50 split |
| `code` | title, lang, code, notes | code block with monospace |
| `blank` | title, textBoxes[], images[] | free canvas |
| `thanks` | (none) | centered "Thanks" |

---

## Notes for Claude

- Never overwrite user-edited cloud content. When patching specific slides, always fetch current cloud state first, update only the target slide's fields, then PUT back.
- For the `blank` slide type, canvas `minHeight` must dynamically compute from image and textbox positions: `Math.max(540, ...images.map(i => i.y + i.height + 60), ...textBoxes.map(t => t.y + t.height + 60))`.
- Image compression before upload: max 1400px, JPEG quality 0.82, via HTML Canvas API.
- The GitHub Contents API returns `encoding: "none"` for files >1MB — always handle this by fetching via `download_url`.
- Do not start coding until the user explicitly confirms the plan in Phase 2.
