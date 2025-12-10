# HTML 报告模板参考

生成报告时，使用以下 HTML 结构和样式。确保报告具有数据仪表盘的现代感。

## 完整模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{商品名称}} - 评论分析报告</title>
  <style>
    :root {
      --bg-primary: #0f172a;
      --bg-secondary: #1e293b;
      --bg-card: #334155;
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --accent-blue: #3b82f6;
      --accent-green: #22c55e;
      --accent-yellow: #eab308;
      --accent-red: #ef4444;
      --accent-purple: #a855f7;
    }
    
    * { box-sizing: border-box; margin: 0; padding: 0; }
    
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
      padding: 2rem;
    }
    
    .container { max-width: 1200px; margin: 0 auto; }
    
    /* Header */
    .header {
      text-align: center;
      margin-bottom: 2rem;
      padding: 2rem;
      background: linear-gradient(135deg, var(--bg-secondary) 0%, var(--bg-card) 100%);
      border-radius: 1rem;
      border: 1px solid rgba(255,255,255,0.1);
    }
    
    .header h1 {
      font-size: 1.75rem;
      margin-bottom: 0.5rem;
      background: linear-gradient(90deg, var(--accent-blue), var(--accent-purple));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    
    .header .meta {
      color: var(--text-secondary);
      font-size: 0.875rem;
    }
    
    .header .meta span { margin: 0 1rem; }
    
    /* Stats Cards */
    .stats-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin-bottom: 2rem;
    }
    
    .stat-card {
      background: var(--bg-secondary);
      border-radius: 0.75rem;
      padding: 1.5rem;
      border: 1px solid rgba(255,255,255,0.05);
    }
    
    .stat-card .label {
      color: var(--text-secondary);
      font-size: 0.875rem;
      margin-bottom: 0.5rem;
    }
    
    .stat-card .value {
      font-size: 2rem;
      font-weight: 700;
    }
    
    .stat-card.negative .value { color: var(--accent-red); }
    .stat-card.warning .value { color: var(--accent-yellow); }
    .stat-card.info .value { color: var(--accent-blue); }
    
    /* Section */
    .section {
      background: var(--bg-secondary);
      border-radius: 1rem;
      padding: 1.5rem;
      margin-bottom: 1.5rem;
      border: 1px solid rgba(255,255,255,0.05);
    }
    
    .section h2 {
      font-size: 1.25rem;
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }
    
    .section h2::before {
      content: '';
      width: 4px;
      height: 1.25rem;
      background: var(--accent-blue);
      border-radius: 2px;
    }
    
    /* Dimension Analysis */
    .dimension {
      background: var(--bg-card);
      border-radius: 0.5rem;
      padding: 1rem;
      margin-bottom: 0.75rem;
    }
    
    .dimension-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.5rem;
    }
    
    .dimension-name { font-weight: 600; }
    
    .dimension-frequency {
      font-size: 0.75rem;
      padding: 0.25rem 0.75rem;
      border-radius: 1rem;
    }
    
    .frequency-high { background: var(--accent-red); }
    .frequency-medium { background: var(--accent-yellow); color: #000; }
    .frequency-low { background: var(--accent-green); }
    
    .progress-bar {
      height: 6px;
      background: rgba(255,255,255,0.1);
      border-radius: 3px;
      overflow: hidden;
      margin-bottom: 0.75rem;
    }
    
    .progress-bar .fill {
      height: 100%;
      border-radius: 3px;
      background: linear-gradient(90deg, var(--accent-red), var(--accent-yellow));
    }
    
    .dimension-issues {
      color: var(--text-secondary);
      font-size: 0.875rem;
    }
    
    .dimension-quote {
      background: rgba(0,0,0,0.2);
      border-left: 3px solid var(--accent-purple);
      padding: 0.75rem;
      margin-top: 0.5rem;
      font-style: italic;
      font-size: 0.875rem;
      color: var(--text-secondary);
    }
    
    /* Pain Points */
    .pain-point {
      background: rgba(239, 68, 68, 0.1);
      border: 1px solid rgba(239, 68, 68, 0.3);
      border-radius: 0.5rem;
      padding: 1rem;
      margin-bottom: 0.75rem;
    }
    
    .pain-point-header {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 600;
      color: var(--accent-red);
      margin-bottom: 0.5rem;
    }
    
    /* Suggestions */
    .suggestion {
      background: rgba(34, 197, 94, 0.1);
      border: 1px solid rgba(34, 197, 94, 0.3);
      border-radius: 0.5rem;
      padding: 1rem;
      margin-bottom: 0.75rem;
    }
    
    .suggestion-header {
      display: flex;
      align-items: center;
      gap: 0.5rem;
      font-weight: 600;
      color: var(--accent-green);
      margin-bottom: 0.5rem;
    }
    
    /* Reviews Accordion */
    .reviews-toggle {
      background: var(--bg-card);
      border: none;
      color: var(--text-primary);
      padding: 1rem;
      width: 100%;
      text-align: left;
      cursor: pointer;
      border-radius: 0.5rem;
      font-size: 1rem;
    }
    
    .reviews-content {
      max-height: 400px;
      overflow-y: auto;
      margin-top: 1rem;
    }
    
    .review-item {
      background: var(--bg-card);
      border-radius: 0.5rem;
      padding: 1rem;
      margin-bottom: 0.5rem;
    }
    
    .review-text { margin-bottom: 0.5rem; }
    
    .review-meta {
      color: var(--text-secondary);
      font-size: 0.75rem;
    }
    
    /* Footer */
    .footer {
      text-align: center;
      color: var(--text-secondary);
      font-size: 0.75rem;
      margin-top: 2rem;
      padding-top: 1rem;
      border-top: 1px solid rgba(255,255,255,0.1);
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Header -->
    <header class="header">
      <h1>📊 商品评论分析报告</h1>
      <div class="meta">
        <span>商品：{{商品名称}}</span>
        <span>来源：京东</span>
        <span>分析时间：{{分析时间}}</span>
      </div>
    </header>
    
    <!-- Stats Cards -->
    <div class="stats-grid">
      <div class="stat-card negative">
        <div class="label">分析评论数</div>
        <div class="value">{{评论总数}}</div>
      </div>
      <div class="stat-card warning">
        <div class="label">识别问题维度</div>
        <div class="value">{{问题维度数}}</div>
      </div>
      <div class="stat-card info">
        <div class="label">挖掘痛点数</div>
        <div class="value">{{痛点数量}}</div>
      </div>
    </div>
    
    <!-- Dimension Analysis -->
    <section class="section">
      <h2>🔍 多维度分析</h2>
      
      <!-- 重复此块来展示每个维度 -->
      <div class="dimension">
        <div class="dimension-header">
          <span class="dimension-name">{{维度名称}}</span>
          <span class="dimension-frequency frequency-high">高频</span>
        </div>
        <div class="progress-bar">
          <div class="fill" style="width: {{百分比}}%;"></div>
        </div>
        <div class="dimension-issues">{{问题归纳}}</div>
        <div class="dimension-quote">"{{用户原声}}"</div>
      </div>
    </section>
    
    <!-- Pain Points -->
    <section class="section">
      <h2>⚠️ 用户痛点挖掘</h2>
      
      <div class="pain-point">
        <div class="pain-point-header">🔴 {{痛点标题}}</div>
        <p>{{痛点描述}}</p>
      </div>
    </section>
    
    <!-- Suggestions -->
    <section class="section">
      <h2>💡 改进建议</h2>
      
      <div class="suggestion">
        <div class="suggestion-header">✅ {{建议标题}}</div>
        <p>{{建议内容}}</p>
      </div>
    </section>
    
    <!-- Raw Reviews -->
    <section class="section">
      <h2>📝 原始评论摘录</h2>
      <button class="reviews-toggle" onclick="this.nextElementSibling.style.display = this.nextElementSibling.style.display === 'none' ? 'block' : 'none'">
        点击展开/收起原始评论
      </button>
      <div class="reviews-content" style="display: none;">
        <div class="review-item">
          <div class="review-text">{{评论内容}}</div>
          <div class="review-meta">用户：{{用户昵称}} | {{评论时间}}</div>
        </div>
      </div>
    </section>
    
    <!-- Footer -->
    <footer class="footer">
      <p>由 JD Review Analyzer 自动生成 | 数据来源：京东商品评论</p>
    </footer>
  </div>
</body>
</html>
```

## 变量说明

| 变量名 | 说明 | 示例 |
|--------|------|------|
| `{{商品名称}}` | 商品标题（可截断） | "Apple AirPods Pro 第二代" |
| `{{分析时间}}` | 报告生成时间 | "2024-12-10 21:30" |
| `{{评论总数}}` | 分析的评论数量 | "67" |
| `{{问题维度数}}` | 有问题的维度数量 | "5" |
| `{{痛点数量}}` | 识别的痛点数量 | "8" |
| `{{维度名称}}` | 分析维度名称 | "产品质量" |
| `{{百分比}}` | 问题严重程度百分比 | "75" |
| `{{用户原声}}` | 直接引用的评论 | "做工太粗糙了..." |

## 频率标签规则

- `高频` (frequency-high): 出现 10+ 次
- `中频` (frequency-medium): 出现 5-9 次
- `低频` (frequency-low): 出现 1-4 次
