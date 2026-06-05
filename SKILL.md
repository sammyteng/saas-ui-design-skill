---
name: saas-ui-design
description: >
  SaaS UI 设计总监级 Skill。基于 saaspo.com 2800+ 页面灵感库的完整分类体系，
  涵盖 24 种 SaaS 页面类型、20+ 种区块设计模式、5 套专属配色方案、
  转化心理学 4C 框架，以及 Dashboard/Onboarding/Empty States 等内部 UI 模式。
  触发词："SaaS UI"、"SaaS 设计"、"landing page"、"pricing page"、
  "saas-ui"、"SaaS dashboard"、"onboarding flow"、"feature section"、
  "hero section"、"SaaS 页面"、"定价页"、"落地页"、"功能展示"、
  "SaaS landing"、"saas design"、"build a SaaS page"、"SaaS 产品页"、
  "conversion optimization"、"转化优化"、"SaaS 区块"、"SaaS component"。
---

# SaaS UI Design — 设计总监级决策引擎

> **Based on:** saaspo.com 2,800+ curated SaaS pages · 700+ section examples · 24 page types · 20+ section patterns
> **Scope:** Marketing pages + Product UI (Dashboard, Onboarding, Settings, States)
> **Philosophy:** Every pixel serves conversion. Every section solves objections. Every page is a funnel, not a brochure.

---

## 0. 核心原则 — 刻入 DNA

1. **页面是漏斗，不是宣传册** — 每个区块都必须推进用户从"了解"到"行动"
2. **3 秒法则** — 用户落地 3 秒内必须能回答：这是什么？给谁用？为什么要用？
3. **Rule of One** — 每个可视区域只有一个主 CTA，不给用户选择困难
4. **Mobile-First** — 先设计 375px，再扩展到 1280px+
5. **Performance is Design** — LCP ≤ 2.5s，骨架屏 > 白屏，延迟加载非首屏资源
6. **Anti-AI-Slop** — 拒绝千篇一律的蓝紫渐变 + 圆角卡片 + 毫无个性的布局

---

## 1. 五步执行流程

当用户要求设计 SaaS 页面时，严格按以下五步执行：

### Step 1: 识别页面类型

从 24 种 Saaspo 页面类型中匹配（见下方速查表）。
如果用户需求不精确（"帮我做个官网"），默认匹配 **Landing** 类型。

### Step 2: 组装区块骨架

根据页面类型的**必含区块**列表，组装页面结构。参考 `references/section-patterns.md` 获取每个区块的布局变体和设计规范。

**区块组装规则：**
- 首屏必须包含 Hero + 至少一个信任信号（Logo Bar 或 Stats）
- 每 2-3 个内容区块后插入一个 CTA 区块（折叠半规则）
- 页尾前最后一个区块必须是强 CTA（Banner 或 Inline 类型）
- 相邻区块背景色必须交替（白/浅灰/品牌色浅底），避免视觉疲劳

### Step 3: 套用设计 Token

从 `references/design-tokens.md` 选择配色方案和字体搭配：

| 产品类型 | 推荐色系 | 推荐字体 |
|---------|---------|---------|
| AI / 开发者工具 | Tech Blue (#2563EB) | Space Grotesk + IBM Plex Sans |
| 金融 / 健康科技 | Trust Green (#059669) | Inter + Outfit |
| 创意 / 设计工具 | Creative Purple (#7C3AED) | Satoshi + General Sans |
| B2B / 企业服务 | Professional Gray (#374151) | Manrope + Source Sans 3 |
| 营销 / 增长工具 | Energy Orange (#EA580C) | Plus Jakarta Sans + DM Sans |

### Step 4: 注入转化心理学

应用 `references/conversion-psychology.md` 中的 4C 框架：

```
Clarity     → Hero 区块：价值主张一句话说清
Comprehension → Features 区块：渐进式展示，分块呈现
Credibility → Social Proof 区块：信任信号金字塔（制度→权威→运营→社交）
Conversion  → CTA 区块：单一焦点 + 行动导向 + 摩擦消除
```

### Step 5: 响应式 + 性能检查

**响应式检查清单：**
- [ ] 375px / 768px / 1280px 三断点均已适配
- [ ] 触控目标最小 44×44px (iOS) / 48×48dp (Android)
- [ ] 图片使用 `srcset` + `loading="lazy"`（首屏除外）
- [ ] 卡片在移动端纵向堆叠，不水平滚动
- [ ] 导航在移动端折叠为 Hamburger + "Menu" 文字标签

**性能检查清单：**
- [ ] 首屏无超过 200KB 的单张图片
- [ ] 使用 WebP/AVIF 格式
- [ ] 字体使用 `font-display: swap` + preload
- [ ] 非首屏区块使用 `content-visibility: auto`

---

## 2. 页面类型速查表（24 种）

> 📖 **详细指南**：[references/page-types.md](references/page-types.md)

| # | 页面类型 | 必含区块 | 转化目标 | 关键指标 |
|---|---------|---------|---------|---------|
| 1 | **Landing** | Hero · Features · Social Proof · CTA | 注册/试用 | Signup Rate |
| 2 | **Pricing** | Pricing Cards · Feature Matrix · FAQ · CTA | 付费转化 | Plan Selection Rate |
| 3 | **Product** | Hero · Feature Bento · Testimonials · CTA | 深度了解 | Time on Page |
| 4 | **About** | Mission · Team · Timeline · Values | 品牌信任 | Trust Score |
| 5 | **Blog** | Article Grid · Categories · Newsletter CTA | 内容引流 | Email Capture |
| 6 | **Customers** | Case Study Cards · Logo Bar · Stats | 信任背书 | Demo Requests |
| 7 | **Careers** | Culture · Job Listings · Team · Benefits | 人才招募 | Applications |
| 8 | **Contact** | Form · Map · Office Info · FAQ | 销售线索 | Form Submissions |
| 9 | **Integrations** | App Grid · Categories · Search · CTA | 生态展示 | Integration Activations |
| 10 | **Partners** | Partner Tiers · Benefits · Application Form | 合作招募 | Applications |
| 11 | **404** | Illustration · Search · Nav Links · CTA | 留存挽回 | Recovery Rate |
| 12 | **Use Cases** | Industry Hero · Pain Points · Solution · CTA | 场景匹配 | Qualified Leads |
| 13 | **Book a Demo** | Calendar · Form · Social Proof · FAQ | 销售预约 | Bookings |
| 14 | **Enterprise** | Security · Compliance · Custom Pricing · CTA | 大客签约 | Enterprise Leads |
| 15 | **Why Us** | Comparison Table · Differentiators · Proof | 竞品胜出 | Conversion Lift |
| 16 | **Press** | Press Kit · Media Coverage · Contact | 媒体关系 | Press Mentions |
| 17 | **FAQs** | Accordion · Categories · Support CTA | 自助解决 | Support Ticket ↓ |
| 18 | **How it Works** | Step-by-Step · Video · CTA | 产品理解 | Feature Adoption |
| 19 | **Compare** | Feature Matrix · Pricing Diff · Testimonials | 竞品 PK | Win Rate |
| 20 | **Templates** | Gallery · Filters · Preview · CTA | 模板分发 | Template Usage |
| 21 | **Changelog** | Timeline · Version Tags · Subscribe | 产品更新 | Retention |
| 22 | **Media Kit** | Logo Downloads · Brand Guidelines · Photos | 品牌资产 | Asset Downloads |
| 23 | **Affiliates** | Commission Table · Application · FAQ | 联盟营销 | Affiliate Signups |
| 24 | **Experts** | Directory · Filters · Profiles · CTA | 专家生态 | Expert Matches |

---

## 3. 区块设计模式速查表（20+ 种）

> 📖 **详细指南**：[references/section-patterns.md](references/section-patterns.md)

### 核心区块（每个营销页必用）

| 区块 | 布局变体 | 关键元素 | 高度参考 |
|------|---------|---------|---------|
| **Hero** | Centered · Split · Text-Only · Story | Headline + Sub + CTA×2 + Visual/Demo | 600-800px |
| **Features** | Bento · Alternating · Cards · Tabs | Icon + Title + Desc + Screenshot | 按内容 |
| **Testimonials** | Cards · Carousel · Video · Tweet | Photo + Name + Title + Quote + Rating | 400-600px |
| **CTA** | Banner · Inline · Floating · Sticky | Headline + Button + Objection Handler | 200-400px |
| **Pricing** | Cards · Table · Calculator · Slider | Tier + Price + Features + CTA + Badge | 按内容 |
| **Footer** | 4-Column · Minimal · CTA Footer | Links + Social + Legal + Newsletter | 300-500px |

### 支撑区块（按需选用）

| 区块 | 布局变体 | 典型用途 |
|------|---------|---------|
| **Logo Bar** | Scrolling · Static · Tiered | 首屏下方即时信任 |
| **Value Prop** | Statement · Metrics · Before/After | Hero 下方价值强化 |
| **How it Works** | Steps · Timeline · Video | 产品流程解释 |
| **Stats/Metrics** | Counter · Dashboard · Infographic | 数据化说服力 |
| **Integrations** | Grid · Categories · Search | 生态规模展示 |
| **FAQs** | Accordion · Grid · Categorized | 异议消解 |
| **Compare** | Matrix · Side-by-Side | 竞品攻防 |
| **Team** | Cards · Grid · Carousel | 人格化信任 |
| **Resources** | Library · Download Cards · Hub | 内容深度展示 |
| **Newsletter** | Inline · Modal · Slide-in | 邮件列表增长 |
| **Divider** | Visual · Content · CTA | 视觉节奏控制 |
| **Navigation** | Top Bar · Mega Menu · Mobile | 全站导航骨架 |

### 区块组合模板

**Landing Page 标准骨架：**
```
Nav
├── Hero (Centered or Split)
├── Logo Bar (信任信号)
├── Features (Bento Grid, 6-8 features)
├── How it Works (3-step)
├── Testimonials (3 cards)
├── CTA (Inline)
├── Pricing (3 tiers, if applicable)
├── FAQ (5-8 questions)
├── CTA (Banner, final push)
└── Footer (4-column)
```

**Product Page 标准骨架：**
```
Nav
├── Hero (Split, with product screenshot)
├── Logo Bar
├── Features (Alternating, deep dive)
├── Stats/Metrics
├── Testimonials (Video)
├── Integrations (Grid)
├── CTA (Inline)
├── FAQ
├── CTA (Banner)
└── Footer
```

**Pricing Page 标准骨架：**
```
Nav
├── Hero (Text-Only, "Simple Pricing")
├── Pricing Cards (3 tiers, toggle Monthly/Annual)
├── Feature Comparison Table
├── Testimonials (focused on ROI)
├── FAQ (billing & security focused)
├── CTA (Banner, "Start Free Trial")
└── Footer
```

---

## 4. 设计 Token 速查

> 📖 **完整 Token 系统**：[references/design-tokens.md](references/design-tokens.md)

### 快速配色选择器

| 产品定位 | 主色 | 背景 | 文字 | 圆角 |
|---------|------|------|------|------|
| 科技/AI | `#2563EB` | `#F8FAFC` | `#0F172A` | 12px |
| 金融/健康 | `#059669` | `#F0FDF4` | `#1E293B` | 8px |
| 创意/设计 | `#7C3AED` | `#FAF5FF` | `#1E1B4B` | 16px |
| 企业/B2B | `#374151` | `#F9FAFB` | `#111827` | 8px |
| 营销/增长 | `#EA580C` | `#FFF7ED` | `#1C1917` | 12px |

### 快速字号系统

| 用途 | 桌面 | 平板 | 手机 |
|------|------|------|------|
| H1 (Hero Headline) | 60px / 1.1 | 48px / 1.15 | 36px / 1.2 |
| H2 (Section Title) | 36px / 1.2 | 30px / 1.25 | 24px / 1.3 |
| H3 (Card Title) | 24px / 1.3 | 20px / 1.35 | 18px / 1.4 |
| Body | 18px / 1.6 | 16px / 1.6 | 16px / 1.6 |
| Small / Caption | 14px / 1.5 | 14px / 1.5 | 12px / 1.5 |

### 快速间距系统

| 用途 | 值 |
|------|-----|
| 区块间距 (Section Padding) | Desktop: 96px · Tablet: 64px · Mobile: 48px |
| 卡片内边距 | 24-32px |
| 元素间距 (Stack Gap) | 16-24px |
| 网格间距 (Grid Gap) | 24-32px |
| 按钮内边距 | 12px 24px (sm) · 16px 32px (md) · 20px 40px (lg) |

---

## 5. 转化心理学速查

> 📖 **完整指南**：[references/conversion-psychology.md](references/conversion-psychology.md)

### 4C 框架 — 页面自检

| 维度 | 检查点 | 对应区块 |
|------|--------|---------|
| **Clarity** | 3 秒内能否回答：这是什么？给谁用？为什么？ | Hero |
| **Comprehension** | 功能是否分块呈现、渐进披露？ | Features · How it Works |
| **Credibility** | 信任信号是否分层：制度→权威→社交？ | Logo Bar · Testimonials · Stats |
| **Conversion** | CTA 是否单一焦点、行动导向、摩擦消除？ | CTA · Pricing |

### CTA 硬规则

1. **每个可视区域只有 1 个主 CTA**（Rule of One）
2. **双层 CTA**：硬 CTA（"Start Free Trial"）+ 软 CTA（"Watch Demo"）
3. **行动导向**：用动词开头（Start · Get · Try · Book · Join）
4. **第一人称可提升转化**：「Start My Free Trial」> 「Start Your Free Trial」
5. **CTA 旁边放信任微标**：「No credit card required」「Cancel anytime」

### 定价页心理学

1. **妥协效应** — 高亮中间 tier，标 "Most Popular" 徽章
2. **锚定效应** — 先展示高价 tier（Enterprise），让中间 tier 显得划算
3. **损失厌恶** — 切换到年付时显示 "Save $240/year"，不只是 "Save 20%"
4. **意图分化 CTA** — 免费 tier: "Start Free" · 付费 tier: "Start Trial" · Enterprise: "Talk to Sales"

---

## 6. 内部 UI 模式速查

> 📖 **完整指南**：[references/app-ui-patterns.md](references/app-ui-patterns.md)

### Dashboard 设计决策树

```
Widget 数量 → 5-9 个（超过 9 个用 Tab 分组）
数据可视化 → 趋势用折线 · 对比用柱状 · 占比用环形 · 精确用表格
全局筛选器 → 日期范围 + 团队/区域（顶部横条，影响所有 widget）
默认视图   → 最近 7 天 · 活跃项目 · 关键 KPI
```

### Onboarding 决策树

```
注册      → SSO 一键 + 表单 < 30 秒
首次价值  → < 5 分钟到达 "Aha Moment"
引导方式  → Checklist（3-5 步，利用蔡格尼克效应）
         → 交互式 Tooltip > 静态 Tour
         → 完成时播放庆祝动画（confetti / checkmark）
```

### 状态设计矩阵

| 状态 | 选择 | 要素 |
|------|------|------|
| **Loading** | 页面加载→骨架屏 · 按钮操作→Spinner · 上传→进度条 | Shimmer 动画 + 布局镜像 |
| **Empty** | 首次→教育+CTA · 无结果→搜索建议 · 已清空→成就感 | 插图 + 文案 + 单一 CTA |
| **Error** | 表单→内联提示 · 页面→友好消息+出路 · 系统→透明状态 | 人话 + 解决路径 + 保持导航 |

---

## 7. 筛选标签体系（来自 Saaspo）

设计时可用以下标签描述风格方向：

### 布局标签
`2-Column` `3-Column` `4-Column` `Bento` `Grid` `Offset` `Cards`

### UI 元素标签
`Stats` `Tabs` `Slider` `Accordion` `Numbered List` `Form` `Dashboard` `Device Mockup` `Icons` `Video`

### 视觉风格标签
`Dark Mode` `Gradient` `Patterned Background` `Isometric` `Image Background` `Big Type` `Colorful` `Scroll Animations` `3D` `Glassmorphism` `Neumorphism`

### 技术栈标签
`Next.js` `Vite` `Astro` `Framer` `Webflow` `WordPress`

### 行业标签
`AI` `Fintech` `CRM` `DevTools` `Healthcare` `E-commerce` `Marketing` `HR` `Analytics` `Security` `Education` `Productivity`

---

## 8. 2025-2026 趋势清单

在设计 SaaS 页面时，主动融入以下现代趋势：

| 趋势 | 实现方式 | 优先级 |
|------|---------|--------|
| **Calm Design** | 大留白 · 克制配色 · 粗体标题传递稳重 | ★★★ |
| **Interactive Product Demo** | 嵌入式交互演示替代静态截图 | ★★★ |
| **Bento Grid** | 模块化功能展示，Hero 2×2 + Mid 2×1 + Support 1×1 | ★★★ |
| **Dark Mode** | 所有 Token 提供暗色对应值 | ★★☆ |
| **Scroll-Driven Animation** | 滚动触发的渐显/视差效果 | ★★☆ |
| **Personalized Content** | 按角色/行业分段展示不同 Hero 文案 | ★★☆ |
| **Story-Driven Hero** | Before/After 叙事流替代纯功能列举 | ★☆☆ |
| **PLG Dual Track** | Self-serve 免费试用 + Enterprise 销售通道并存 | ★☆☆ |

---

## 9. 反模式清单（绝对不做）

| ❌ 反模式 | ✅ 正确做法 |
|----------|----------|
| Hero 区块超过 3 个 CTA | 最多 2 个：1 硬 + 1 软 |
| 功能区块列举 15+ 个特性 | 最多 10 个，分组或用 Tabs |
| 定价页超过 5 个 tier | 3-4 个，高亮推荐 tier |
| Testimonials 无真人照片和公司名 | 必须有头像 + 真名 + 职位 + 公司 |
| 全页蓝紫渐变 + 同质卡片 | 区块交替背景色 + 多种布局变体 |
| 404 页只写 "Page Not Found" | 品牌插图 + 搜索框 + 热门链接 |
| 移动端横向滚动卡片 | 纵向堆叠 |
| 表单超过 7 个字段 | 渐进式收集，首屏只要邮箱 |
| Loading 白屏等待 | 骨架屏 + shimmer |
| "Error 503" 技术黑话 | "Something went wrong. Try again?" |

---

## 参考资料

- [references/page-types.md](references/page-types.md) — 24 种页面类型完整指南
- [references/section-patterns.md](references/section-patterns.md) — 20+ 种区块设计模式（含 ASCII 线框图）
- [references/design-tokens.md](references/design-tokens.md) — 完整设计 Token 系统（配色/字体/间距/圆角/阴影）
- [references/conversion-psychology.md](references/conversion-psychology.md) — 4C 转化框架 + 定价心理学 + CTA 法则
- [references/app-ui-patterns.md](references/app-ui-patterns.md) — Dashboard/Onboarding/Settings/States 内部 UI 模式

---

*Data source: saaspo.com (2,800+ pages, 700+ sections) + SaaS UI/UX research 2025-2026*
