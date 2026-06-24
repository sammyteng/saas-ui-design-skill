# SaaS UI Design Skill

> 🎨 **SaaS 设计总监级 Agent Skill** — 基于 [saaspo.com](https://saaspo.com) 2,800+ 页面灵感库的完整分类体系

[![Pages](https://img.shields.io/badge/Page_Types-24-blue)]()
[![Sections](https://img.shields.io/badge/Section_Patterns-20+-green)]()
[![Lines](https://img.shields.io/badge/Lines-5,866-orange)]()
[![License](https://img.shields.io/badge/License-MIT-lightgrey)]()

## 🗺️ 一图看懂流程

![SaaS 页面设计五步生成流程](references/flow.svg)

> 🟪 新写代码 · 🟩 复用现成 · 🟧 省钱闸门 · ⬜ 输入/输出

## 💡 这是什么？

一个可供 AI Agent 即时调用的 SaaS UI 设计决策引擎。覆盖从 **Landing Page 到 Dashboard**、从 **Hero Section 到 Empty State** 的全链路 SaaS 设计知识。

**核心能力：**
- 🏗️ **24 种页面类型** — Landing · Pricing · Product · About · Blog · 及更多
- 🧩 **20+ 种区块模式** — Hero · Features · CTA · Testimonials · Pricing · Footer
- 🎨 **5 套配色方案** — Tech Blue · Trust Green · Creative Purple · Pro Gray · Energy Orange
- 🧠 **转化心理学** — 4C 框架 · CTA 法则 · 定价心理学 · 信任信号金字塔
- 📱 **内部 UI 模式** — Dashboard · Onboarding · Settings · Empty/Error/Loading States

---

## 📁 文件结构

```
saas-ui-design/
├── SKILL.md                          # 主指令（五步法 + 速查表 + 反模式）
├── README.md                         # 本文件
├── images/                           # 24 种页面类型可视化截图
│   ├── landing_page.png
│   ├── pricing_page.png
│   ├── product_page.png
│   └── ... (24 张)
└── references/
    ├── page-types.md                 # 24 种页面类型详细指南
    ├── section-patterns.md           # 20+ 种区块设计模式（含 ASCII 线框）
    ├── design-tokens.md              # SaaS 专属设计 Token 系统
    ├── conversion-psychology.md      # 转化心理学 4C 框架
    └── app-ui-patterns.md            # 内部 UI 模式
```

---

## 📸 页面类型预览

### 营销页面

| Landing Page | Pricing Page | Product Page |
|:---:|:---:|:---:|
| ![Landing](images/landing_page.png) | ![Pricing](images/pricing_page.png) | ![Product](images/product_page.png) |

| About Page | Blog Page | Customers Page |
|:---:|:---:|:---:|
| ![About](images/about_page.png) | ![Blog](images/blog_page.png) | ![Customers](images/customers_page.png) |

| Careers Page | Contact Page | Integrations Page |
|:---:|:---:|:---:|
| ![Careers](images/careers_page.png) | ![Contact](images/contact_page.png) | ![Integrations](images/integrations_page.png) |

### 转化页面

| Book a Demo | Enterprise | Why Us |
|:---:|:---:|:---:|
| ![Demo](images/book_demo_page.png) | ![Enterprise](images/enterprise_page.png) | ![Why Us](images/why_us_page.png) |

| Compare | How it Works | Use Cases |
|:---:|:---:|:---:|
| ![Compare](images/compare_page.png) | ![How it Works](images/how_it_works_page.png) | ![Use Cases](images/use_cases_page.png) |

### 资源页面

| Templates | Changelog | FAQs |
|:---:|:---:|:---:|
| ![Templates](images/templates_page.png) | ![Changelog](images/changelog_page.png) | ![FAQs](images/faq_page.png) |

| Press | Media Kit | Partners |
|:---:|:---:|:---:|
| ![Press](images/press_page.png) | ![Media Kit](images/media_kit_page.png) | ![Partners](images/partners_page.png) |

### 生态页面

| Affiliates | Experts | 404 Error |
|:---:|:---:|:---:|
| ![Affiliates](images/affiliates_page.png) | ![Experts](images/experts_page.png) | ![404](images/error_404_page.png) |

---

## 🚀 使用方式

### 作为 Agent Skill 安装

将此目录放入你的 Agent Skill 目录：

```bash
# Antigravity / Claude Code
cp -r saas-ui-design/ ~/.gemini/config/plugins/shared-skills-plugin/skills/

# 或 Claude Code (原生)
cp -r saas-ui-design/ ~/shared-skills/
```

### 触发词

以下任意关键词会自动激活 Skill：

```
SaaS UI · SaaS 设计 · landing page · pricing page · SaaS dashboard
onboarding flow · hero section · feature section · 定价页 · 落地页
功能展示 · 转化优化 · SaaS component · saas design
```

### 五步执行流程

```
Step 1: 识别页面类型 → 从 24 种页面类型匹配
Step 2: 组装区块骨架 → 从 20+ 区块中选择必含/可选
Step 3: 套用设计 Token → 配色/字体/间距一致性
Step 4: 注入转化心理学 → 4C 框架驱动每个设计决策
Step 5: 响应式 + 性能检查 → Mobile-first, LCP ≤ 2.5s
```

---

## 🎨 5 套配色方案

| 方案 | 主色 | 适用场景 |
|------|------|---------|
| **Tech Blue** | `#2563EB` | AI / 开发者工具 / SaaS |
| **Trust Green** | `#059669` | 金融 / 健康科技 / 安全 |
| **Creative Purple** | `#7C3AED` | 创意工具 / 设计平台 |
| **Professional Gray** | `#374151` | B2B / 企业服务 |
| **Energy Orange** | `#EA580C` | 营销工具 / 增长平台 |

---

## 📊 数据来源

- **[saaspo.com](https://saaspo.com)** — 2,800+ 精选 SaaS 页面，700+ 区块样例
- **SaaS UI/UX 研究** — 2025-2026 行业最佳实践
- **转化心理学** — 4C 框架、CTA 法则、定价心理学研究

---

## 📝 License

MIT License — 自由使用、修改和分发。

---

*Created with ❤️ by 477 × Antigravity*
