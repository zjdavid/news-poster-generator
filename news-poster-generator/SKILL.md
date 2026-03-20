---
name: News Poster Generator
description: 将任意新闻列表生成精美全屏海报图片并部署为可点击网页。接收 JSON 格式新闻数据，渲染 HTML 模板，截图输出 PNG，同时部署到 GitHub Pages 提供可点击链接版本。通用新闻海报技能，不绑定任何特定新闻源。
---

# News Poster Generator（新闻海报生成器）

## English

Generate beautiful full-screen news poster images from any news data source. This skill accepts structured news data (JSON), renders a responsive HTML poster, and captures it as a PNG image.

### Features
- **Source-agnostic**: Works with any news data — X.com, RSS, API, manual input
- **Beautiful Design**: Full-screen poster with modern gradient background, card layout, and brand accent color
- **Flexible Input**: Accepts 5–15 news items with title, summary, source, and engagement stats
- **Dual Output**: Screenshot image for IM sharing + deployed web page with clickable links
- **Web Deployment**: Auto-deploy to GitHub Pages for persistent, shareable URLs
- **Multiple Screenshot Methods**: Headless Chrome PDF, large viewport PNG, or kiosk mode
- **Multi-Platform Delivery**: Send as file to QQ, Telegram, Discord, WeChat, etc.

### Triggers
- User says "生成新闻海报", "news poster", "generate poster"
- User provides a list of news items and asks for a visual summary
- Called by other skills/workflows that need to visualize news data

### Input Data Format

The skill expects news data as a JSON object:

```json
{
  "title": "AI Daily Brief",
  "date": "2026-03-20",
  "brandName": "MyBrand",
  "brandUrl": "https://example.com",
  "items": [
    {
      "rank": 1,
      "title": "News headline here",
      "url": "https://example.com/article",
      "summary": "1-2 sentence summary of the news item",
      "source": "Source Name",
      "engagement": "10K likes"
    }
  ]
}
```

**Required fields**: `title`, `date`, `items` (each item needs `rank`, `title`, `summary`)
**Optional fields**: `brandName`, `brandUrl`, `url`, `source`, `engagement`

### Execution Steps

1. **Receive news data**: Accept structured news data (JSON list of 5–15 items with title, summary, source)
2. **Load HTML template**: Use the `template.html` file as the base poster layout
3. **Populate template**: Replace placeholders in the HTML template:
   - `{{POSTER_TITLE}}` → Poster headline (e.g., "AI 每日简报")
   - `{{DATE}}` → Current date
   - `{{NEWS_ITEMS}}` → Generated HTML for each news card
   - `{{BRAND_NAME}}` → Brand name (default: "News Poster Generator")
   - `{{BRAND_URL}}` → Brand URL
4. **Generate news item HTML**: For each news item, create a card:
   ```html
   <div class="news-item">
     <div class="news-rank">1</div>
     <div class="news-content">
       <div class="news-title"><a href="URL" target="_blank">新闻标题</a></div>
       <div class="news-summary">摘要内容</div>
       <div class="news-meta">
         <span class="news-source">来源</span>
         <span class="news-engagement">10K likes</span>
       </div>
     </div>
   </div>
   ```
   > If the news item has no `url`, use plain text instead of an `<a>` tag.
5. **Save HTML file**: Save as date-named file (e.g., `2026-03-20.html`)
6. **Take screenshot**: Use one of the methods below to capture as PNG
7. **Deploy to web** (optional): Push HTML to GitHub Pages for a clickable web version
8. **Send to user**: Send BOTH the screenshot image AND the web page link
   - Image: via platform-specific method (QQ: `<qqimg>`, Telegram: image, etc.)
   - Link: `https://<username>.github.io/news-posters/2026-03-20.html`

### Screenshot Methods

**Method 1: Headless Chrome Print to PDF (Recommended)**
```bash
chrome --headless --disable-gpu --print-to-pdf=output.pdf --virtual-time-budget=10000 "file:///path/to/poster.html"
```

**Method 2: Headless Chrome Large Viewport Screenshot**
```bash
chrome --headless --disable-gpu --screenshot=output.png --window-size=1080,1920 "file:///path/to/poster.html"
```

**Method 3: Chrome Kiosk Mode + OS Screenshot**
- Open HTML using `file://` protocol (NOT http)
- Use Chrome `--kiosk` flag for fullscreen
- macOS: `screencapture -x output.png`
- Windows: Use `nircmd` or PowerShell `Add-Type` screenshot

> **Important**: Use `file://` protocol to open the HTML, NOT http. Headless Chrome default screenshot only captures viewport — use `--print-to-pdf` or large `--window-size` for full page.

### HTML Poster Design Tokens

| Element | Style |
|---|---|
| Background | Light gray gradient `#f8f9fa → #e9ecef` |
| Card | White `#ffffff` + subtle box shadow |
| Accent color | Red `#e63946` |
| Headline | 28px bold, dark black `#212529` |
| Summary | 20px, gray `#6c757d` |
| Rank badge | Accent color background, white text |
| Footer | Brand URL + "Powered by" text |

### Notes
- Support 5–15 news items per poster
- Each item should have a 1–2 sentence summary
- Send both image file AND web link to user
- The poster is designed for mobile-first viewing (1080×1920 portrait)

---

## OpenClaw Installation & Web Deployment

### Method 1: Install via ClawHub

```bash
clawhub install news-poster-generator
```

Or download the skill folder and copy to:
```
~/.openclaw/skills/news-poster-generator/
```

### Method 2: Manual Installation

1. Copy the entire `news-poster-generator/` folder to your OpenClaw skills directory:
   - macOS/Linux: `~/.openclaw/skills/`
   - Windows: `%USERPROFILE%\.openclaw\skills\`
   - Or project-level: `<project>/skills/`

2. Restart OpenClaw or reload skills.

### Web Deployment: GitHub Pages (Recommended)

To make the generated HTML poster accessible as a clickable web page, deploy to GitHub Pages:

#### One-time Setup

1. **Create a GitHub repo** for hosting posters:
   ```bash
   # Create repo (using GitHub CLI)
   gh repo create news-posters --public
   cd news-posters
   git init
   echo "# News Posters" > index.html
   git add . && git commit -m "init"
   git push -u origin main
   ```

2. **Enable GitHub Pages**:
   - Go to repo Settings → Pages
   - Source: Deploy from branch `main`, folder `/` (root)
   - Save. Your site will be at `https://<username>.github.io/news-posters/`

#### Automated Deployment Flow (in SKILL.md execution)

After generating the HTML poster, the skill should:

```bash
# 1. Copy the generated HTML to the repo
cp 2026-03-20.html /path/to/news-posters/

# 2. Commit and push
cd /path/to/news-posters
git add .
git commit -m "Add poster: 2026-03-20"
git push

# 3. The page is now live at:
# https://<username>.github.io/news-posters/2026-03-20.html
```

#### Alternative: Cloudflare Pages / Vercel

If you prefer other hosting:
- **Cloudflare Pages**: Connect your GitHub repo, auto-deploy on push
- **Vercel**: `npx vercel --prod` from the repo directory
- **Netlify**: Drag & drop the HTML folder

#### Alternative: Local Web Server

If your OpenClaw server is publicly accessible:
```bash
# Python simple server (for testing)
python -m http.server 8080 --directory /path/to/news-posters

# Or use Nginx/Apache and serve from a web-accessible directory
```

## 中文

将任意新闻数据列表生成精美全屏海报图片。接收结构化新闻数据（JSON），渲染 HTML 海报模板，截图输出 PNG。

### 功能
- **不绑定来源**：适用于任意新闻数据 — X.com、RSS、API、手动输入
- **精美设计**：全屏海报，现代渐变背景，卡片布局，品牌主题色
- **灵活输入**：接收 5-15 条新闻，含标题、摘要、来源、互动数据
- **多种截图方式**：Headless Chrome PDF、大视口 PNG、kiosk 模式
- **多平台发送**：支持 QQ、Telegram、Discord、微信等

### 触发方式
- 用户说 "生成新闻海报"、"news poster"、"做成图片"
- 用户提供新闻列表并要求可视化
- 被其他技能/工作流调用，需要将新闻数据可视化

### 输入数据格式

JSON 对象，格式如下：

```json
{
  "title": "AI 每日简报",
  "date": "2026-03-20",
  "brandName": "我的品牌",
  "brandUrl": "https://example.com",
  "items": [
    {
      "rank": 1,
      "title": "新闻标题",
      "url": "https://example.com/article",
      "summary": "1-2 句话的摘要",
      "source": "来源名称",
      "engagement": "1万 点赞"
    }
  ]
}
```

**必填字段**：`title`、`date`、`items`（每条需含 `rank`、`title`、`summary`）
**可选字段**：`brandName`、`brandUrl`、`url`、`source`、`engagement`

### 执行步骤

1. **接收新闻数据**：接收 JSON 格式的新闻列表（5-15 条，含标题、摘要、来源）
2. **加载 HTML 模板**：使用 `template.html` 作为海报基础布局
3. **填充模板**：替换 HTML 模板中的占位符：
   - `{{POSTER_TITLE}}` → 海报标题（如 "AI 每日简报"）
   - `{{DATE}}` → 当前日期
   - `{{NEWS_ITEMS}}` → 生成的新闻卡片 HTML
   - `{{BRAND_NAME}}` → 品牌名称
   - `{{BRAND_URL}}` → 品牌链接
4. **生成新闻卡片 HTML**：每条新闻生成一个卡片（详见英文部分 HTML 结构）
5. **保存 HTML 文件**：保存为日期命名的文件（如 `2026-03-20.html`）
6. **截图**：使用以下任一方式截图为 PNG
7. **部署到网页**（可选）：将 HTML 推送到 GitHub Pages，生成可点击版本
8. **发送给用户**：同时发送截图图片和网页链接
   - 图片：通过对应平台方式发送（QQ 用 `<qqimg>`、Telegram 直接发图片等）
   - 链接：`https://<用户名>.github.io/news-posters/2026-03-20.html`

### 截图方法

**方式 1：Headless Chrome 打印 PDF（推荐）**
```bash
chrome --headless --disable-gpu --print-to-pdf=output.pdf --virtual-time-budget=10000 "file:///path/to/poster.html"
```

**方式 2：Headless Chrome 大视口截图**
```bash
chrome --headless --disable-gpu --screenshot=output.png --window-size=1080,1920 "file:///path/to/poster.html"
```

**方式 3：Chrome kiosk 模式 + 系统截图**
- 用 `file://` 协议打开 HTML（不要用 http）
- Chrome `--kiosk` 参数全屏显示
- macOS：`screencapture -x output.png`
- Windows：使用 `nircmd` 或 PowerShell 截图

> **重要**：使用 `file://` 协议打开 HTML，不要用 http。Headless Chrome 默认只截取视口范围，请使用 `--print-to-pdf` 或大 `--window-size` 获取完整页面。

### 注意事项
- 支持 5-15 条新闻
- 每条新闻配 1-2 句话的摘要
- 同时发送图片和网页链接给用户
- 海报为竖版移动端优先设计（1080×1920）

> **安装和部署详情请参见上方 "OpenClaw Installation & Web Deployment" 章节。**
