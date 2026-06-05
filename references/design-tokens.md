# SaaS Design Token System

> Complete design token reference for SaaS applications.
> All tokens use `--saas-*` namespace as CSS custom properties — copy-paste ready.

---

## 1. Color Palettes — 五套 SaaS 配色方案

### 1.1 Tech Blue — 专业/企业级 (Primary: #2563EB)

```css
:root {
  /* Primary 主色阶 */
  --saas-blue-50:  #EFF6FF;
  --saas-blue-100: #DBEAFE;
  --saas-blue-200: #BFDBFE;
  --saas-blue-300: #93C5FD;
  --saas-blue-400: #60A5FA;
  --saas-blue-500: #3B82F6;
  --saas-blue-600: #2563EB;  /* ← Primary */
  --saas-blue-700: #1D4ED8;
  --saas-blue-800: #1E40AF;
  --saas-blue-900: #1E3A8A;
  --saas-blue-950: #172554;

  /* Secondary 辅助色 */
  --saas-blue-secondary:       #6366F1;  /* Indigo accent */
  --saas-blue-accent:          #06B6D4;  /* Cyan highlight */

  /* Semantic 语义色 */
  --saas-blue-success:  #10B981;
  --saas-blue-warning:  #F59E0B;
  --saas-blue-error:    #EF4444;
  --saas-blue-info:     #3B82F6;

  /* Background 背景 — Light */
  --saas-blue-bg-primary:    #FFFFFF;
  --saas-blue-bg-secondary:  #F8FAFC;
  --saas-blue-bg-tertiary:   #F1F5F9;
  --saas-blue-bg-accent:     #EFF6FF;

  /* Background 背景 — Dark */
  --saas-blue-bg-dark-primary:    #0F172A;
  --saas-blue-bg-dark-secondary:  #1E293B;
  --saas-blue-bg-dark-tertiary:   #334155;
  --saas-blue-bg-dark-accent:     #1E3A8A;

  /* Text 文字色 */
  --saas-blue-text-primary:    #0F172A;
  --saas-blue-text-secondary:  #475569;
  --saas-blue-text-muted:      #94A3B8;
  --saas-blue-text-on-primary: #FFFFFF;
}
```

### 1.2 Trust Green — 金融/健康 (Primary: #059669)

```css
:root {
  --saas-green-50:  #ECFDF5;
  --saas-green-100: #D1FAE5;
  --saas-green-200: #A7F3D0;
  --saas-green-300: #6EE7B7;
  --saas-green-400: #34D399;
  --saas-green-500: #10B981;
  --saas-green-600: #059669;  /* ← Primary */
  --saas-green-700: #047857;
  --saas-green-800: #065F46;
  --saas-green-900: #064E3B;
  --saas-green-950: #022C22;

  --saas-green-secondary:  #0D9488;  /* Teal */
  --saas-green-accent:     #2563EB;  /* Blue anchor */

  --saas-green-success: #10B981;
  --saas-green-warning: #F59E0B;
  --saas-green-error:   #EF4444;
  --saas-green-info:    #0EA5E9;

  --saas-green-bg-primary:   #FFFFFF;
  --saas-green-bg-secondary: #F0FDF4;
  --saas-green-bg-tertiary:  #F8FAFC;
  --saas-green-bg-accent:    #ECFDF5;

  --saas-green-bg-dark-primary:   #0C1917;
  --saas-green-bg-dark-secondary: #14231F;
  --saas-green-bg-dark-tertiary:  #1C3530;
  --saas-green-bg-dark-accent:    #064E3B;

  --saas-green-text-primary:    #0C1917;
  --saas-green-text-secondary:  #3F6257;
  --saas-green-text-muted:      #6B8F85;
  --saas-green-text-on-primary: #FFFFFF;
}
```

### 1.3 Creative Purple — 创意/设计工具 (Primary: #7C3AED)

```css
:root {
  --saas-purple-50:  #F5F3FF;
  --saas-purple-100: #EDE9FE;
  --saas-purple-200: #DDD6FE;
  --saas-purple-300: #C4B5FD;
  --saas-purple-400: #A78BFA;
  --saas-purple-500: #8B5CF6;
  --saas-purple-600: #7C3AED;  /* ← Primary */
  --saas-purple-700: #6D28D9;
  --saas-purple-800: #5B21B6;
  --saas-purple-900: #4C1D95;
  --saas-purple-950: #2E1065;

  --saas-purple-secondary:  #EC4899;  /* Pink accent */
  --saas-purple-accent:     #06B6D4;  /* Cyan contrast */

  --saas-purple-success: #10B981;
  --saas-purple-warning: #F59E0B;
  --saas-purple-error:   #EF4444;
  --saas-purple-info:    #8B5CF6;

  --saas-purple-bg-primary:   #FFFFFF;
  --saas-purple-bg-secondary: #FAFAFE;
  --saas-purple-bg-tertiary:  #F5F3FF;
  --saas-purple-bg-accent:    #EDE9FE;

  --saas-purple-bg-dark-primary:   #0E0A1A;
  --saas-purple-bg-dark-secondary: #1A1128;
  --saas-purple-bg-dark-tertiary:  #2D1F4E;
  --saas-purple-bg-dark-accent:    #4C1D95;

  --saas-purple-text-primary:    #1A0536;
  --saas-purple-text-secondary:  #4A3768;
  --saas-purple-text-muted:      #8B7FAF;
  --saas-purple-text-on-primary: #FFFFFF;
}
```

### 1.4 Professional Gray — B2B/企业 (Primary: #374151)

```css
:root {
  --saas-gray-50:  #F9FAFB;
  --saas-gray-100: #F3F4F6;
  --saas-gray-200: #E5E7EB;
  --saas-gray-300: #D1D5DB;
  --saas-gray-400: #9CA3AF;
  --saas-gray-500: #6B7280;
  --saas-gray-600: #4B5563;
  --saas-gray-700: #374151;  /* ← Primary */
  --saas-gray-800: #1F2937;
  --saas-gray-900: #111827;
  --saas-gray-950: #030712;

  --saas-gray-secondary:  #2563EB;  /* Blue CTA */
  --saas-gray-accent:     #8B5CF6;  /* Purple highlight */

  --saas-gray-success: #059669;
  --saas-gray-warning: #D97706;
  --saas-gray-error:   #DC2626;
  --saas-gray-info:    #2563EB;

  --saas-gray-bg-primary:   #FFFFFF;
  --saas-gray-bg-secondary: #F9FAFB;
  --saas-gray-bg-tertiary:  #F3F4F6;
  --saas-gray-bg-accent:    #E5E7EB;

  --saas-gray-bg-dark-primary:   #0A0A0B;
  --saas-gray-bg-dark-secondary: #141416;
  --saas-gray-bg-dark-tertiary:  #1F2023;
  --saas-gray-bg-dark-accent:    #2A2B2F;

  --saas-gray-text-primary:    #111827;
  --saas-gray-text-secondary:  #4B5563;
  --saas-gray-text-muted:      #9CA3AF;
  --saas-gray-text-on-primary: #FFFFFF;
}
```

### 1.5 Energy Orange — 营销/增长工具 (Primary: #EA580C)

```css
:root {
  --saas-orange-50:  #FFF7ED;
  --saas-orange-100: #FFEDD5;
  --saas-orange-200: #FED7AA;
  --saas-orange-300: #FDBA74;
  --saas-orange-400: #FB923C;
  --saas-orange-500: #F97316;
  --saas-orange-600: #EA580C;  /* ← Primary */
  --saas-orange-700: #C2410C;
  --saas-orange-800: #9A3412;
  --saas-orange-900: #7C2D12;
  --saas-orange-950: #431407;

  --saas-orange-secondary:  #0EA5E9;  /* Sky blue balance */
  --saas-orange-accent:     #FACC15;  /* Yellow energy */

  --saas-orange-success: #10B981;
  --saas-orange-warning: #FACC15;
  --saas-orange-error:   #EF4444;
  --saas-orange-info:    #0EA5E9;

  --saas-orange-bg-primary:   #FFFFFF;
  --saas-orange-bg-secondary: #FFFBF5;
  --saas-orange-bg-tertiary:  #FFF7ED;
  --saas-orange-bg-accent:    #FFEDD5;

  --saas-orange-bg-dark-primary:   #1A0E05;
  --saas-orange-bg-dark-secondary: #27160A;
  --saas-orange-bg-dark-tertiary:  #3D2112;
  --saas-orange-bg-dark-accent:    #7C2D12;

  --saas-orange-text-primary:    #1C0A00;
  --saas-orange-text-secondary:  #5C3D1E;
  --saas-orange-text-muted:      #A8855C;
  --saas-orange-text-on-primary: #FFFFFF;
}
```

### Color Palette Quick-Reference — 配色速查表

| Palette           | Primary   | Secondary | Accent    | Best For                    |
|-------------------|-----------|-----------|-----------|-----------------------------|
| Tech Blue         | `#2563EB` | `#6366F1` | `#06B6D4` | Dashboards, analytics, dev  |
| Trust Green       | `#059669` | `#0D9488` | `#2563EB` | Fintech, healthcare, legal  |
| Creative Purple   | `#7C3AED` | `#EC4899` | `#06B6D4` | Design tools, AI, creative  |
| Professional Gray | `#374151` | `#2563EB` | `#8B5CF6` | Enterprise, B2B, consulting |
| Energy Orange     | `#EA580C` | `#0EA5E9` | `#FACC15` | Marketing, CRM, growth      |

---

## 2. Typography System — 字体系统

### 2.1 Font Pairings — 五组 SaaS 字体搭配

| #  | Headings             | Body               | Vibe              | CSS Import                                                         |
|----|----------------------|---------------------|-------------------|--------------------------------------------------------------------|
| 1  | **Inter**            | **Outfit**          | Clean, data-rich  | `Inter:wght@400;500;600;700` + `Outfit:wght@300;400;500;600`      |
| 2  | **Plus Jakarta Sans**| **DM Sans**         | Friendly, modern  | `Plus+Jakarta+Sans:wght@500;600;700;800` + `DM+Sans:wght@400;500` |
| 3  | **Manrope**          | **Source Sans 3**   | Technical, clear  | `Manrope:wght@500;600;700;800` + `Source+Sans+3:wght@400;600`     |
| 4  | **Satoshi**          | **General Sans**    | Geometric, trendy | Self-hosted from fontshare.com                                     |
| 5  | **Space Grotesk**    | **IBM Plex Sans**   | Developer, mono   | `Space+Grotesk:wght@500;600;700` + `IBM+Plex+Sans:wght@400;500`   |

```css
:root {
  /* Pairing 1 — Default */
  --saas-font-heading: 'Inter', system-ui, -apple-system, sans-serif;
  --saas-font-body:    'Outfit', system-ui, -apple-system, sans-serif;
  --saas-font-mono:    'JetBrains Mono', 'Fira Code', ui-monospace, monospace;

  /* Pairing 2 */
  --saas-font-heading-alt2: 'Plus Jakarta Sans', sans-serif;
  --saas-font-body-alt2:    'DM Sans', sans-serif;

  /* Pairing 3 */
  --saas-font-heading-alt3: 'Manrope', sans-serif;
  --saas-font-body-alt3:    'Source Sans 3', sans-serif;

  /* Pairing 4 */
  --saas-font-heading-alt4: 'Satoshi', sans-serif;
  --saas-font-body-alt4:    'General Sans', sans-serif;

  /* Pairing 5 */
  --saas-font-heading-alt5: 'Space Grotesk', sans-serif;
  --saas-font-body-alt5:    'IBM Plex Sans', sans-serif;
}
```

### 2.2 Type Scale — 字阶系统

```css
:root {
  --saas-text-xs:   0.75rem;   /* 12px */
  --saas-text-sm:   0.875rem;  /* 14px */
  --saas-text-base: 1rem;      /* 16px */
  --saas-text-lg:   1.125rem;  /* 18px */
  --saas-text-xl:   1.25rem;   /* 20px */
  --saas-text-2xl:  1.5rem;    /* 24px */
  --saas-text-3xl:  1.875rem;  /* 30px */
  --saas-text-4xl:  2.25rem;   /* 36px */
  --saas-text-5xl:  3rem;      /* 48px */
  --saas-text-6xl:  3.75rem;   /* 60px */
  --saas-text-7xl:  4.5rem;    /* 72px */
}
```

| Token            | Size   | Line-Height | Letter-Spacing | Usage 用途                |
|------------------|--------|-------------|----------------|---------------------------|
| `--saas-text-xs` | 12px   | 1.5 (18px)  | `0.02em`       | Captions, badges, labels  |
| `--saas-text-sm` | 14px   | 1.5 (21px)  | `0.01em`       | Secondary text, metadata  |
| `--saas-text-base`| 16px  | 1.6 (26px)  | `0em`          | Body text default         |
| `--saas-text-lg` | 18px   | 1.55 (28px) | `-0.01em`      | Lead paragraphs           |
| `--saas-text-xl` | 20px   | 1.5 (30px)  | `-0.01em`      | Card titles, sub-sections |
| `--saas-text-2xl`| 24px   | 1.4 (34px)  | `-0.02em`      | Section headings (h3)     |
| `--saas-text-3xl`| 30px   | 1.35 (41px) | `-0.02em`      | Page sub-headings (h2)    |
| `--saas-text-4xl`| 36px   | 1.3 (47px)  | `-0.025em`     | Page titles (h1)          |
| `--saas-text-5xl`| 48px   | 1.2 (58px)  | `-0.03em`      | Hero headings             |
| `--saas-text-6xl`| 60px   | 1.1 (66px)  | `-0.03em`      | Landing hero              |
| `--saas-text-7xl`| 72px   | 1.05 (76px) | `-0.04em`      | Display / statement       |

```css
:root {
  --saas-leading-xs:   1.5;
  --saas-leading-sm:   1.5;
  --saas-leading-base: 1.6;
  --saas-leading-lg:   1.55;
  --saas-leading-xl:   1.5;
  --saas-leading-2xl:  1.4;
  --saas-leading-3xl:  1.35;
  --saas-leading-4xl:  1.3;
  --saas-leading-5xl:  1.2;
  --saas-leading-6xl:  1.1;
  --saas-leading-7xl:  1.05;

  --saas-tracking-xs:    0.02em;
  --saas-tracking-sm:    0.01em;
  --saas-tracking-base:  0em;
  --saas-tracking-lg:   -0.01em;
  --saas-tracking-xl:   -0.01em;
  --saas-tracking-2xl:  -0.02em;
  --saas-tracking-3xl:  -0.02em;
  --saas-tracking-4xl:  -0.025em;
  --saas-tracking-5xl:  -0.03em;
  --saas-tracking-6xl:  -0.03em;
  --saas-tracking-7xl:  -0.04em;
}
```

### 2.3 Responsive Type Scale — 响应式字阶调整

```css
/* Mobile-first: base sizes above are for mobile (< 640px) */
/* 平板及以上自动放大 */
@media (min-width: 768px) {
  :root {
    --saas-text-4xl: 2.5rem;   /* 40px */
    --saas-text-5xl: 3.5rem;   /* 56px */
    --saas-text-6xl: 4.25rem;  /* 68px */
    --saas-text-7xl: 5rem;     /* 80px */
  }
}
@media (min-width: 1280px) {
  :root {
    --saas-text-5xl: 3.75rem;  /* 60px */
    --saas-text-6xl: 4.5rem;   /* 72px */
    --saas-text-7xl: 6rem;     /* 96px */
  }
}
```

---

## 3. Spacing System — 间距系统 (4px Grid)

```css
:root {
  --saas-space-1:   0.25rem;   /*  4px */
  --saas-space-2:   0.5rem;    /*  8px */
  --saas-space-3:   0.75rem;   /* 12px */
  --saas-space-4:   1rem;      /* 16px */
  --saas-space-5:   1.25rem;   /* 20px */
  --saas-space-6:   1.5rem;    /* 24px */
  --saas-space-8:   2rem;      /* 32px */
  --saas-space-10:  2.5rem;    /* 40px */
  --saas-space-12:  3rem;      /* 48px */
  --saas-space-16:  4rem;      /* 64px */
  --saas-space-20:  5rem;      /* 80px */
  --saas-space-24:  6rem;      /* 96px */
  --saas-space-32:  8rem;      /* 128px */
}
```

### Section Padding Rules — 区块间距规范

| Context 场景       | Desktop (≥1024px)         | Tablet (768–1023px)       | Mobile (<768px)           |
|--------------------|---------------------------|---------------------------|---------------------------|
| Section (vertical) | `80–120px` (`space-20`–`space-24+`) | `60–80px` (`space-16`–`space-20`) | `40–60px` (`space-10`–`space-16`) |
| Page horizontal    | `max-width` + `auto` mx   | `32–48px` padding         | `16–24px` padding         |
| Card padding       | `24–32px` (`space-6`–`space-8`)     | `20–24px`                 | `16–20px`                 |
| Stack gap (items)  | `16–24px`                 | `12–16px`                 | `12px`                    |
| Inline gap         | `8–12px`                  | `8px`                     | `8px`                     |
| Form field gap     | `20–24px`                 | `16–20px`                 | `16px`                    |

```css
:root {
  /* Semantic spacing shortcuts 语义化间距 */
  --saas-section-py-desktop: var(--saas-space-24);  /* 96px */
  --saas-section-py-tablet:  var(--saas-space-16);  /* 64px */
  --saas-section-py-mobile:  var(--saas-space-12);  /* 48px */

  --saas-card-padding:       var(--saas-space-6);   /* 24px */
  --saas-card-gap:           var(--saas-space-4);   /* 16px */
  --saas-stack-gap:          var(--saas-space-4);   /* 16px */
  --saas-inline-gap:         var(--saas-space-2);   /*  8px */
  --saas-form-gap:           var(--saas-space-5);   /* 20px */
}
```

---

## 4. Border Radius — 圆角系统

```css
:root {
  --saas-radius-sm:   6px;     /* Input fields, small chips                    */
  --saas-radius-md:   8px;     /* Buttons, cards, dropdowns                    */
  --saas-radius-lg:   12px;    /* Feature cards, modals, large containers      */
  --saas-radius-xl:   16px;    /* Hero cards, pricing cards, floating panels   */
  --saas-radius-2xl:  24px;    /* Showcase sections, testimonial cards         */
  --saas-radius-full: 9999px;  /* Avatars, pills, badges, toggle switches     */
}
```

| Level  | Value    | When to Use 使用场景                                        |
|--------|----------|-------------------------------------------------------------|
| `sm`   | `6px`    | Text inputs, tags, small UI chips, table cells              |
| `md`   | `8px`    | Buttons, standard cards, dropdown menus, tooltips           |
| `lg`   | `12px`   | Modal dialogs, feature cards, sidebar panels                |
| `xl`   | `16px`   | Pricing cards, hero content blocks, floating panels         |
| `2xl`  | `24px`   | Landing page showcase sections, testimonial containers      |
| `full` | `9999px` | Avatars, status badges, pill buttons, toggle tracks         |

---

## 5. Shadows — 阴影系统

### Light Mode Shadows

```css
:root {
  /* Card — subtle lift 卡片微浮 */
  --saas-shadow-sm:
    0 1px 2px rgba(0, 0, 0, 0.04),
    0 1px 3px rgba(0, 0, 0, 0.06);

  /* Dropdown — clear elevation 下拉弹出 */
  --saas-shadow-md:
    0 4px 6px -1px rgba(0, 0, 0, 0.07),
    0 2px 4px -2px rgba(0, 0, 0, 0.05),
    0 0 0 1px rgba(0, 0, 0, 0.03);

  /* Modal — prominent depth 模态层 */
  --saas-shadow-lg:
    0 20px 25px -5px rgba(0, 0, 0, 0.08),
    0 8px 10px -6px rgba(0, 0, 0, 0.04),
    0 0 0 1px rgba(0, 0, 0, 0.03);

  /* Focus ring 焦点环 */
  --saas-shadow-focus:
    0 0 0 2px var(--saas-blue-100),
    0 0 0 4px var(--saas-blue-500);
}
```

### Dark Mode Shadows

```css
[data-theme="dark"] {
  --saas-shadow-sm:
    0 1px 2px rgba(0, 0, 0, 0.3),
    0 1px 3px rgba(0, 0, 0, 0.4);

  --saas-shadow-md:
    0 4px 6px -1px rgba(0, 0, 0, 0.4),
    0 2px 4px -2px rgba(0, 0, 0, 0.3),
    0 0 0 1px rgba(255, 255, 255, 0.05);

  --saas-shadow-lg:
    0 20px 25px -5px rgba(0, 0, 0, 0.5),
    0 8px 10px -6px rgba(0, 0, 0, 0.3),
    0 0 0 1px rgba(255, 255, 255, 0.06);

  --saas-shadow-focus:
    0 0 0 2px rgba(37, 99, 235, 0.25),
    0 0 0 4px rgba(37, 99, 235, 0.5);
}
```

| Level | Light Purpose          | Dark Purpose           | Use Case                  |
|-------|------------------------|------------------------|---------------------------|
| `sm`  | Subtle card lift       | Soft edge definition   | Cards, list items         |
| `md`  | Clear popup elevation  | Medium float           | Dropdowns, popovers       |
| `lg`  | Prominent modal depth  | Strong float           | Modals, command palettes  |

---

## 6. Dark Mode Token Mapping — 深色模式映射

Use `[data-theme="dark"]` or `@media (prefers-color-scheme: dark)`.

```css
/* Unified semantic tokens — switch via data attribute */
:root {
  --saas-bg-primary:     var(--saas-blue-bg-primary);
  --saas-bg-secondary:   var(--saas-blue-bg-secondary);
  --saas-bg-tertiary:    var(--saas-blue-bg-tertiary);
  --saas-bg-accent:      var(--saas-blue-bg-accent);

  --saas-fg-primary:     var(--saas-blue-text-primary);
  --saas-fg-secondary:   var(--saas-blue-text-secondary);
  --saas-fg-muted:       var(--saas-blue-text-muted);

  --saas-border-default: #E2E8F0;
  --saas-border-strong:  #CBD5E1;
  --saas-border-muted:   #F1F5F9;
}

[data-theme="dark"] {
  --saas-bg-primary:     var(--saas-blue-bg-dark-primary);
  --saas-bg-secondary:   var(--saas-blue-bg-dark-secondary);
  --saas-bg-tertiary:    var(--saas-blue-bg-dark-tertiary);
  --saas-bg-accent:      var(--saas-blue-bg-dark-accent);

  --saas-fg-primary:     #F1F5F9;
  --saas-fg-secondary:   #94A3B8;
  --saas-fg-muted:       #64748B;

  --saas-border-default: #334155;
  --saas-border-strong:  #475569;
  --saas-border-muted:   #1E293B;
}
```

### Complete Light ↔ Dark Correspondence — 完整映射表

| Semantic Token          | Light Value       | Dark Value         |
|-------------------------|-------------------|--------------------|
| `--saas-bg-primary`     | `#FFFFFF`         | `#0F172A`          |
| `--saas-bg-secondary`   | `#F8FAFC`         | `#1E293B`          |
| `--saas-bg-tertiary`    | `#F1F5F9`         | `#334155`          |
| `--saas-bg-accent`      | `#EFF6FF`         | `#1E3A8A`          |
| `--saas-fg-primary`     | `#0F172A`         | `#F1F5F9`          |
| `--saas-fg-secondary`   | `#475569`         | `#94A3B8`          |
| `--saas-fg-muted`       | `#94A3B8`         | `#64748B`          |
| `--saas-border-default` | `#E2E8F0`         | `#334155`          |
| `--saas-border-strong`  | `#CBD5E1`         | `#475569`          |
| `--saas-border-muted`   | `#F1F5F9`         | `#1E293B`          |
| `--saas-shadow-sm`      | `rgba(0,0,0,0.06)`| `rgba(0,0,0,0.4)`  |
| `--saas-shadow-md`      | `rgba(0,0,0,0.07)`| `rgba(0,0,0,0.4)`  |
| `--saas-shadow-lg`      | `rgba(0,0,0,0.08)`| `rgba(0,0,0,0.5)`  |

---

## 7. Breakpoints & Containers — 断点与容器

```css
:root {
  --saas-bp-sm:  640px;
  --saas-bp-md:  768px;
  --saas-bp-lg:  1024px;
  --saas-bp-xl:  1280px;
  --saas-bp-2xl: 1536px;
}
```

| Breakpoint | Min-Width | Container Max-Width | Target 目标设备        |
|------------|-----------|---------------------|-----------------------|
| `sm`       | `640px`   | `600px`             | Large phones          |
| `md`       | `768px`   | `720px`             | Tablets portrait      |
| `lg`       | `1024px`  | `960px`             | Tablets landscape     |
| `xl`       | `1280px`  | `1200px`            | Desktop standard      |
| `2xl`      | `1536px`  | `1400px`            | Wide desktop          |

```css
/* Container utility — 容器工具 */
.saas-container {
  width: 100%;
  margin-inline: auto;
  padding-inline: var(--saas-space-4); /* 16px mobile */
}

@media (min-width: 640px)  { .saas-container { max-width: 600px;  padding-inline: var(--saas-space-6); } }
@media (min-width: 768px)  { .saas-container { max-width: 720px;  } }
@media (min-width: 1024px) { .saas-container { max-width: 960px;  padding-inline: var(--saas-space-8); } }
@media (min-width: 1280px) { .saas-container { max-width: 1200px; } }
@media (min-width: 1536px) { .saas-container { max-width: 1400px; } }

/* Narrow container for text-heavy content 窄容器用于阅读 */
.saas-container-narrow {
  max-width: 720px;
  margin-inline: auto;
  padding-inline: var(--saas-space-4);
}
```

---

## 8. Quick Copy-Paste Starter — 快速启动模板

```css
/* === SaaS Design Tokens Starter (Tech Blue) === */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Outfit:wght@300;400;500;600&display=swap');

:root {
  /* Colors */
  --saas-primary:    #2563EB;
  --saas-primary-hover: #1D4ED8;
  --saas-secondary:  #6366F1;
  --saas-accent:     #06B6D4;
  --saas-success:    #10B981;
  --saas-warning:    #F59E0B;
  --saas-error:      #EF4444;
  --saas-info:       #3B82F6;

  /* Backgrounds */
  --saas-bg:         #FFFFFF;
  --saas-bg-subtle:  #F8FAFC;
  --saas-bg-muted:   #F1F5F9;

  /* Text */
  --saas-text:       #0F172A;
  --saas-text-sub:   #475569;
  --saas-text-muted: #94A3B8;

  /* Borders */
  --saas-border:     #E2E8F0;

  /* Typography */
  --saas-font-h: 'Inter', system-ui, sans-serif;
  --saas-font-b: 'Outfit', system-ui, sans-serif;

  /* Spacing */
  --saas-gap:   16px;
  --saas-pad:   24px;

  /* Radius */
  --saas-r-sm:  6px;
  --saas-r-md:  8px;
  --saas-r-lg:  12px;

  /* Shadows */
  --saas-sh-sm: 0 1px 2px rgba(0,0,0,0.04), 0 1px 3px rgba(0,0,0,0.06);
  --saas-sh-md: 0 4px 6px -1px rgba(0,0,0,0.07), 0 2px 4px -2px rgba(0,0,0,0.05);
  --saas-sh-lg: 0 20px 25px -5px rgba(0,0,0,0.08), 0 8px 10px -6px rgba(0,0,0,0.04);
}

[data-theme="dark"] {
  --saas-bg:         #0F172A;
  --saas-bg-subtle:  #1E293B;
  --saas-bg-muted:   #334155;
  --saas-text:       #F1F5F9;
  --saas-text-sub:   #94A3B8;
  --saas-text-muted: #64748B;
  --saas-border:     #334155;
  --saas-sh-sm: 0 1px 2px rgba(0,0,0,0.3), 0 1px 3px rgba(0,0,0,0.4);
  --saas-sh-md: 0 4px 6px -1px rgba(0,0,0,0.4), 0 2px 4px -2px rgba(0,0,0,0.3);
  --saas-sh-lg: 0 20px 25px -5px rgba(0,0,0,0.5), 0 8px 10px -6px rgba(0,0,0,0.3);
}

body {
  font-family: var(--saas-font-b);
  font-size: 1rem;
  line-height: 1.6;
  color: var(--saas-text);
  background: var(--saas-bg);
}

h1, h2, h3, h4, h5, h6 {
  font-family: var(--saas-font-h);
  font-weight: 600;
}
```
