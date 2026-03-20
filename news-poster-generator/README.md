# News Poster Generator（新闻海报生成器）

将任意新闻列表生成精美全屏海报图片。

> 从 [x-news-daily](https://clawhub.ai/airbai/x-news-daily) 中提取的独立技能，不绑定任何特定新闻来源。

## 快速开始

### 1. 准备新闻数据

创建 JSON 文件，格式参见 [`examples/sample-data.json`](examples/sample-data.json)：

```json
{
  "title": "AI 每日简报",
  "date": "2026-03-20",
  "items": [
    { "rank": 1, "title": "标题", "url": "https://...", "summary": "摘要", "source": "来源", "engagement": "10K" }
  ]
}
```

### 2. 填充模板

将新闻数据填入 `template.html` 的占位符：

| 占位符 | 说明 |
|---|---|
| `{{POSTER_TITLE}}` | 海报标题 |
| `{{DATE}}` | 日期 |
| `{{NEWS_ITEMS}}` | 新闻卡片 HTML（见 SKILL.md） |
| `{{BRAND_NAME}}` | 品牌名称 |
| `{{BRAND_URL}}` | 品牌链接 |

每条新闻的 HTML 结构：

```html
<div class="news-item">
  <div class="news-rank">1</div>
  <div class="news-content">
    <div class="news-title"><a href="URL" target="_blank">标题</a></div>
    <div class="news-summary">摘要</div>
    <div class="news-meta">
      <span class="news-source">来源</span>
      <span class="news-engagement">10K likes</span>
    </div>
  </div>
</div>
```

### 3. 截图

```bash
# 推荐：Headless Chrome 大视口截图
chrome --headless --disable-gpu --screenshot=output.png --window-size=1080,1920 "file:///path/to/poster.html"

# 或：打印 PDF
chrome --headless --disable-gpu --print-to-pdf=output.pdf "file:///path/to/poster.html"
```

## 文件结构

```
news-poster-generator/
├── SKILL.md           # 技能指导文件（双语）
├── template.html      # HTML 海报模板
├── README.md          # 本文件
└── examples/
    └── sample-data.json   # 示例数据
```

## 设计规范

| 元素 | 样式 |
|---|---|
| 背景 | 浅灰渐变 `#f8f9fa → #e9ecef` |
| 卡片 | 白色 `#fff` + 阴影 |
| 主题色 | 红色 `#e63946` |
| 标题 | 28px 加粗 `#212529` |
| 摘要 | 20px `#6c757d` |

## 许可证

MIT-0
