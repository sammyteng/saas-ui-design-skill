# SaaS Internal / Product UI Patterns

> Actionable patterns for AI agents building SaaS product interfaces.
> Every value (px, ms, ratio) is a **concrete default** — override only with explicit user instruction.

---

## 1. Dashboard Design

### 1.1 Widget Count & Layout

| Rule | Value | Rationale |
|------|-------|-----------|
| Max widgets per dashboard | **5–9** | Miller's Law — cognitive overload beyond 9 chunks (认知负荷上限) |
| Default grid | **12-column**, gap `24px` | Aligns with standard design systems |
| Min widget width | **3 columns** (25%) | Ensures readability on 1280px+ screens |
| Max widget height | **400px** initial | Prevents scroll-dominated layouts |
| Mobile breakpoint | **< 768px** → single column stack | Touch-friendly reflow |

**Widget size classes:**

| Size | Columns | Use case |
|------|---------|----------|
| `sm` | 3 cols | KPI card, single metric |
| `md` | 6 cols | Chart, mini-table |
| `lg` | 9 cols | Complex chart with legend |
| `xl` | 12 cols | Full-width table, timeline |

### 1.2 Progressive Disclosure (渐进式披露)

```
Level 0: Dashboard summary     → KPI cards, sparklines
Level 1: Widget drill-down     → Click card → expanded chart + filters
Level 2: Detail view           → Click data point → record detail page
Level 3: Raw data              → Export / API access
```

- **Never** show Level 2+ data on the dashboard surface
- Each level should load in **< 500ms** (skeleton during transition)
- Use slide-over panels or inline expansion — avoid full page navigations from dashboard

### 1.3 Global Filtering

| Filter | Default | Persistence |
|--------|---------|-------------|
| Date range | Last 30 days | URL param + localStorage |
| Region / Workspace | User's primary | Session-scoped |
| Team / Department | All (if admin) | URL param |
| Comparison toggle | Off | Not persisted |

**Implementation rules:**
- Filter bar: **sticky**, top of dashboard, height `48–56px`
- Filters apply to **all widgets simultaneously** (全局联动)
- Show active filter count badge when filters ≠ defaults
- "Reset filters" link always visible when non-default
- Date presets: Today, 7d, 30d, 90d, YTD, Custom range

### 1.4 Customizable Layouts

| Feature | Implementation |
|---------|---------------|
| Drag-and-drop | `react-grid-layout` or CSS Grid + Drag API |
| Resize handles | Bottom-right corner, min size enforced |
| Save layout | Per-user, stored in backend |
| Reset to default | Always available in dashboard settings |
| Add/remove widgets | Widget picker modal, categorized |

- Show grid guides during drag (`border: 1px dashed var(--border-subtle)`)
- Snap to grid with `8px` increments
- Persist layout as JSON: `{ widgetId, x, y, w, h }[]`

### 1.5 Data Visualization Selection Tree

```
What are you showing?
├── Trend over time          → Line chart (折线图)
│   ├── Single metric        → Simple line
│   ├── Multiple metrics     → Multi-line (max 5 lines)
│   └── With target/goal     → Line + reference line (dashed)
├── Comparison               → Bar chart (柱状图)
│   ├── Few categories (<7)  → Vertical bars
│   ├── Many categories      → Horizontal bars
│   └── Over time            → Grouped/stacked bars
├── Composition / Parts      → Donut chart (环形图)
│   ├── 2-5 segments         → Donut with center metric
│   └── >5 segments          → Donut with "Other" bucket
├── Distribution             → Histogram or box plot
├── Relationship             → Scatter plot
├── Precision / Detail       → Table (表格)
└── Single value             → KPI card with trend
```

**Chart defaults:**

| Property | Value |
|----------|-------|
| Font family | System UI / Inter |
| Axis label size | `12px`, color `var(--text-secondary)` |
| Grid lines | Horizontal only, `1px`, `var(--border-subtle)` |
| Legend position | Bottom, horizontal, `14px` |
| Tooltip delay | `200ms` |
| Animation duration | `400ms` ease-out on initial load, none on filter change |
| Color palette | Max **6 distinct hues**, derived from brand primary |

### 1.6 KPI Card Pattern

```
┌─────────────────────────────────┐
│  Label (text-secondary, 12px)   │
│  ████████  (number, 32px, bold) │
│  ▲ +12.5%  vs last period      │
│  ▁▂▃▅▆▇▅▃▂▁ (sparkline, 32px h)│
└─────────────────────────────────┘
```

| Element | Spec |
|---------|------|
| Card padding | `20px 24px` |
| Card min-width | `240px` |
| Card border-radius | `12px` |
| Number font-size | `28–36px`, `font-weight: 700` |
| Label font-size | `12–13px`, `text-transform: uppercase`, `letter-spacing: 0.5px` |
| Trend indicator | `▲` green (`#22c55e`) for positive, `▼` red (`#ef4444`) for negative |
| Trend font-size | `13px`, `font-weight: 600` |
| Sparkline height | `32px`, stroke `2px`, no axis labels |
| Sparkline color | Match trend direction (green/red) or brand neutral |

### 1.7 "Calm Design" Whitespace Rules (留白原则)

| Area | Spacing |
|------|---------|
| Page top padding | `32px` |
| Section gap | `32–40px` |
| Widget internal padding | `20–24px` |
| Between widget title and content | `16px` |
| Between KPI number and sparkline | `12px` |
| Dashboard side margins | `24–32px` (desktop), `16px` (mobile) |
| Line-height for dashboard text | `1.5` minimum |

**Anti-patterns to avoid:**
- ❌ Cramming >9 widgets — split into tabs or sub-dashboards
- ❌ Auto-refresh intervals < 30s — use WebSocket for real-time
- ❌ Pie charts (use donut with center metric instead)
- ❌ 3D charts — never

---

## 2. Navigation (App-Level)

### 2.1 Vertical Sidebar

| Property | Expanded | Collapsed (icon-only) |
|----------|----------|-----------------------|
| Width | `240–280px` | `64px` |
| Transition | `200ms ease` | `200ms ease` |
| Background | `var(--surface-sidebar)` or `var(--gray-900)` for dark |
| Item height | `40px` | `40px` |
| Item padding | `8px 12px` | `8px` (centered icon) |
| Icon size | `20px` | `20px` |
| Active indicator | Left border `3px` + background tint | Left border `3px` |
| Hover state | `background: var(--hover-overlay)` | Tooltip with label |
| Section divider | `1px` line + `24px` vertical gap | Same |

**Collapse behavior:**
- Toggle via hamburger icon or `Cmd+\`
- Persist preference in localStorage
- On hover in collapsed mode: show tooltip with nav item label (delay `300ms`)
- On `< 1024px`: overlay mode (sidebar floats over content, scrim behind)

### 2.2 Object-Oriented Structure (面向对象导航)

```
Primary nav (sidebar):
├── Home / Dashboard
├── [Core Object 1] — e.g., Contacts, Projects, Orders
├── [Core Object 2] — e.g., Campaigns, Pipelines
├── [Core Object 3] — e.g., Reports, Analytics
├── ─── divider ───
├── [Utility] — e.g., Templates, Automations
├── ─── divider ───
├── Settings (bottom-pinned)
└── Help / Support (bottom-pinned)
```

- **Max 7±2 primary nav items** (not counting settings/help)
- Group related objects under collapsible sections if >9 items
- Use **noun labels** ("Contacts"), not verbs ("Manage Contacts")
- Icon + label for expanded; icon-only for collapsed

### 2.3 Context-Aware Navigation

| Feature | Implementation |
|---------|---------------|
| Recent items | Dropdown or sidebar section, max **8 items**, sorted by last access |
| Team quick-access | Show team members' avatars in sidebar for quick switching |
| Favorites / Pinned | Star icon on any object → appears in sidebar "Favorites" section |
| Search integration | `Cmd+K` opens command palette (see §2.7) |
| Notification badge | Red dot or count badge on nav item, max display `99+` |

### 2.4 Settings & Support Placement

```
Sidebar bottom section (always visible):
┌─────────────────────┐
│ ⚙ Settings          │  ← Links to /settings
│ ? Help & Support    │  ← Opens help center / chat widget
│ ─────────────────── │
│ 👤 User avatar+name │  ← Dropdown: Profile, Logout, Theme
└─────────────────────┘
```

- Settings and Help are **always bottom-pinned** in sidebar
- User menu: avatar (32px circle) + name + role badge
- User dropdown items: Profile, Preferences, Theme toggle, Keyboard shortcuts, Logout

### 2.5 Breadcrumbs (面包屑导航)

| Rule | Value |
|------|-------|
| Separator | `/` or `›` (not `>`) |
| Font size | `13–14px` |
| Color | `var(--text-tertiary)`, last item `var(--text-primary)` |
| Max depth | **4 levels** displayed; truncate middle with `...` |
| Clickable | All except last (current page) |
| Position | Top of content area, below top bar, height `40px` |

```
Home › Projects › Acme Corp › Campaign Settings
```

### 2.6 80/20 Rule for Feature Visibility

| Visibility tier | Criteria | Treatment |
|-----------------|----------|-----------|
| **Always visible** | Used by >80% of users | Primary nav, prominent buttons |
| **Discoverable** | Used by 20–80% | Secondary nav, "More" menus, command palette |
| **Hidden** | Used by <20% | Settings, advanced options, feature flags |
| **Deprecated** | Scheduled for removal | Banner notice, redirect plan |

- Run analytics to classify features quarterly
- New features: start in "Discoverable" tier, promote based on adoption
- Never hide core CRUD operations

### 2.7 Command Palette (`Cmd+K`) Patterns

| Property | Value |
|----------|-------|
| Trigger | `Cmd+K` (Mac) / `Ctrl+K` (Windows) |
| Overlay | Centered modal, `560px` wide, max-height `480px` |
| Background scrim | `rgba(0,0,0,0.5)`, click to dismiss |
| Search input | Auto-focused, `16px` font, placeholder "Search or jump to..." |
| Result categories | Pages, Actions, Recent, People, Settings |
| Result limit | **8 per category**, show "View all" link |
| Keyboard nav | `↑↓` to navigate, `Enter` to select, `Esc` to close |
| Shortcut hints | Right-aligned in each result row, `12px`, muted |
| Debounce | `150ms` on keystroke |
| Animation | Fade + scale from `0.95` → `1.0`, `150ms` |

**Result item anatomy:**
```
[Icon]  Label                    [Shortcut / Category badge]
        Description (truncated, 1 line)
```

---

## 3. Onboarding Flows

### 3.1 Minimal Path to Activation (MPA — 最短激活路径)

| Metric | Target |
|--------|--------|
| Signup completion | **< 30 seconds** |
| Time to first value | **< 5 minutes** |
| Activation milestone | **< 24 hours** |
| Signup fields | **3 max**: Email, Password, Name (or SSO only) |
| Steps to first value | **≤ 5 clicks** after signup |

**Signup flow:**
1. Email + Password (or Google/GitHub SSO — single click)
2. Verify email (magic link preferred over 6-digit code)
3. → Immediately land in product (not a "Welcome" wall)

**Anti-patterns:**
- ❌ Asking company size, role, use case BEFORE signup
- ❌ Requiring credit card for free trial
- ❌ Multi-page signup forms
- ❌ Mandatory product tours before any interaction

### 3.2 Onboarding Checklists (引导清单)

| Property | Value |
|----------|-------|
| Task count | **3–5 tasks** (Zeigarnik effect — 蔡格尼克效应: incomplete tasks stay in memory) |
| Position | Sidebar widget or bottom-right floating card |
| Card width | `320px` |
| Progress | Circular progress ring or linear bar |
| Pre-checked | 1 task auto-completed (e.g., "Create account ✓") — momentum effect |
| Dismissible | Yes, but confirm ("Are you sure? You can reopen from Help") |
| Persistence | Until all tasks complete OR user dismisses |
| Completion reward | Confetti animation + congratulatory message |

**Example checklist:**
```
Your Setup Progress (3/5 complete)
████████████░░░░░░░░ 60%

✅ Create your account
✅ Set up your workspace
✅ Invite a team member
◻ Create your first project
◻ Connect an integration
```

### 3.3 Progress Bars & Step Indicators

| Type | When to use |
|------|-------------|
| Linear progress bar | Checklist completion, file uploads |
| Step indicator (dots/numbers) | Multi-step wizards (≤ 6 steps) |
| Circular progress | Single metric completion (e.g., profile 70%) |

**Step indicator specs:**

| Property | Value |
|----------|-------|
| Step circle size | `32px` |
| Active color | `var(--primary)` |
| Completed color | `var(--primary)` + checkmark icon |
| Inactive color | `var(--border-default)` |
| Connector line | `2px`, same color logic |
| Label font-size | `13px` below circle |
| Spacing between steps | `80–120px` |

### 3.4 Interactive Tooltips vs Static Tours

| Approach | Rating | When to use |
|----------|--------|-------------|
| **Interactive tooltips** (推荐) | ★★★★★ | Default — contextual, non-blocking |
| Coach marks (spotlight) | ★★★★☆ | First-time complex features |
| Static product tours | ★★☆☆☆ | Avoid — low completion rates (<20%) |
| Video tutorials | ★★★☆☆ | Help center, not inline |

**Tooltip specs:**

| Property | Value |
|----------|-------|
| Max width | `280px` |
| Padding | `16px` |
| Border-radius | `8px` |
| Arrow size | `8px` |
| Background | `var(--surface-elevated)` or brand dark |
| Shadow | `0 4px 16px rgba(0,0,0,0.12)` |
| Dismiss | "Got it" button + X icon |
| Trigger | Automatic on first visit to feature area |
| Sequence | Max **3 tooltips** in sequence, then stop |

### 3.5 Gamification & Celebrations

| Milestone | Celebration |
|-----------|-------------|
| Account created | Subtle welcome animation (fade-in brand mark) |
| First core action | Confetti burst (`canvas-confetti`, 2s duration) |
| Checklist 100% | Full-screen celebration + unlock message |
| 7-day streak | Badge + in-app notification |
| Invited teammate | Social proof ("You + 3 teammates are set up!") |

**Confetti specs:** `particleCount: 100`, `spread: 70`, `origin: { y: 0.6 }`, duration `2000ms`

### 3.6 Progressive Profiling (渐进式用户画像)

```
Timeline:
├── Signup         → Email, Password, Name only
├── First session  → "What's your role?" (dropdown, skippable)
├── Day 2-3        → "What's your main goal?" (radio, skippable)
├── Day 7          → "How big is your team?" (only if relevant)
└── Day 14         → NPS survey (1-10 rating)
```

- **Never gate features** behind profiling questions
- Store incrementally: each answer enriches user profile
- Use answers to personalize: default dashboard, suggested templates, email content

---

## 4. Settings Pages

### 4.1 Settings Navigation

```
/settings
├── sidebar (left, 220px width)
│   ├── Profile
│   ├── Account
│   ├── ─── Workspace ───
│   ├── General
│   ├── Billing & Plans
│   ├── Team Members
│   ├── Roles & Permissions
│   ├── ─── Configuration ───
│   ├── Notifications
│   ├── Integrations
│   ├── API Keys
│   ├── Security
│   ├── ─── Advanced ───
│   ├── Import / Export
│   └── Danger Zone
└── content area (right, fluid)
```

| Property | Value |
|----------|-------|
| Settings sidebar width | `200–240px` |
| Content max-width | `720px` (readable line length) |
| Content padding | `32px 40px` |
| Section heading | `20px`, `font-weight: 600`, `margin-bottom: 24px` |
| Sub-section gap | `32px` |
| Mobile | Sidebar collapses to top-level list → drill into category |

### 4.2 Category Patterns

| Category | Key elements |
|----------|-------------|
| **Profile** | Avatar upload (128px circle), name, email, timezone, language |
| **Billing** | Current plan card, usage meter, payment method, invoice history table |
| **Security** | Password change, 2FA setup, session management, login history |
| **Notifications** | Channel matrix (email/in-app/slack × event type), global mute toggle |
| **Integrations** | Card grid of available integrations, connected status badge, configure button |
| **API** | Key list table, create key button, usage stats, rate limit display |
| **Team** | Member table (name, role, status, last active), invite button, role filter |

### 4.3 Progressive Disclosure for Advanced Options

```
Basic settings (always visible):
┌──────────────────────────────┐
│ Workspace Name    [________] │
│ Default Timezone  [v Select] │
│ Language          [v Select] │
└──────────────────────────────┘

[▸ Advanced Options]  ← Click to expand

Advanced settings (collapsed by default):
┌──────────────────────────────┐
│ Custom Domain     [________] │
│ Session Timeout   [v 30min ] │
│ Data Retention    [v 90days] │
│ Audit Logging     [  toggle] │
└──────────────────────────────┘
```

- Default: collapsed (`display: none`, animated expand `300ms ease`)
- Persist expansion state per-user in localStorage
- "Advanced" sections should be < 30% of total settings

### 4.4 Inline Validation

| Trigger | Timing | Feedback |
|---------|--------|----------|
| Required field empty | On blur (失焦时) | Red border + "This field is required" |
| Format error (email) | On blur | Red border + "Enter a valid email address" |
| Async check (username taken) | Debounced `500ms` after typing stops | Inline spinner → success/error |
| Password strength | On type (实时) | Strength meter (weak/fair/strong) |
| Success | On blur after fix | Green checkmark icon |

| Property | Value |
|----------|-------|
| Error text color | `#dc2626` (red-600) |
| Error text size | `13px` |
| Error border | `2px solid #dc2626` |
| Success icon | `#16a34a` (green-600) checkmark |
| Position | Below input, `4px` gap |
| Animation | Fade-in `150ms` |

### 4.5 Button Patterns in Settings

| Button type | Style | Use case |
|-------------|-------|----------|
| **Primary** (Save) | Solid fill, brand color, `height: 40px` | Main action per section |
| **Secondary** (Cancel) | Outline or ghost, `height: 40px` | Dismiss changes |
| **Danger** (Delete) | Red fill or red outline | Destructive actions |
| **Link** (Learn more) | Text-only, underline on hover | Navigation to docs |

- **One primary button per visible section** — never two solid buttons side by side
- Save button: disabled until changes detected (dirty state tracking)
- Show "Unsaved changes" indicator if navigating away

### 4.6 Danger Zone

```
┌─────────────────────────────────────────────────┐
│ ⚠ Danger Zone                                    │
│ border-top: 2px solid #dc2626                    │
│                                                   │
│ Delete Workspace                                  │
│ Once deleted, all data will be permanently lost.  │
│ This action cannot be undone.                     │
│                                                   │
│ [Delete Workspace] ← red button                  │
└─────────────────────────────────────────────────┘
```

**Confirmation flow (3-step for critical actions):**
1. Click "Delete" → Modal appears
2. Modal shows consequences + requires typing workspace name to confirm
3. Final "I understand, delete permanently" button (red, full-width in modal)

| Property | Value |
|----------|-------|
| Danger zone border | `1px solid #dc2626`, `border-radius: 8px` |
| Background | `var(--red-50)` or subtle red tint |
| Padding | `24px` |
| Position | **Bottom of settings page** — never top |
| Confirmation input | Must match exact name, case-sensitive |
| Cooldown | Optional 5s countdown on final button |

---

## 5. Empty States

### 5.1 Empty State Types

| Type | Trigger | Tone | Primary CTA |
|------|---------|------|-------------|
| **First-time use** (首次使用) | New user, no data yet | Encouraging, educational | "Create your first..." |
| **No results** (无搜索结果) | Search/filter returned 0 | Helpful | "Clear filters" or "Try..." |
| **User cleared** (用户清空) | User deleted all items | Accomplishment or neutral | "Create new" or passive |
| **Error empty** (错误导致) | Failed to load data | Apologetic | "Retry" |
| **Permission empty** (权限不足) | No access to view | Informative | "Request access" |

### 5.2 Empty State Anatomy

```
┌───────────────────────────────────────┐
│                                       │
│         [Illustration: 200px]         │  ← Relevant, not generic
│                                       │
│     No projects yet                   │  ← Headline: 18-20px, bold
│     Create your first project to      │  ← Body: 14px, text-secondary
│     start tracking your work.         │     Max 2 lines
│                                       │
│     [+ Create Project]                │  ← Primary CTA button
│      or import from CSV               │  ← Secondary action (text link)
│                                       │
│     📖 Learn about projects →         │  ← Help link (optional)
│                                       │
└───────────────────────────────────────┘
```

| Element | Spec |
|---------|------|
| Illustration | `160–240px` wide, brand-colored, simple line art or flat |
| Headline | `18–20px`, `font-weight: 600`, `var(--text-primary)` |
| Body text | `14px`, `var(--text-secondary)`, max `360px` width |
| CTA button | Standard primary button, centered |
| Secondary action | Text link below CTA, `14px` |
| Container padding | `48–64px` vertical, centered horizontally |
| Vertical position | **Center of content area**, not top-aligned |

### 5.3 Sample Data / Templates

| Approach | When to use | Implementation |
|----------|-------------|----------------|
| **Sample data** (示例数据) | Complex products where empty = confusing | Pre-populated with "Acme Corp" demo data |
| **Templates** | Creative tools, project management | Template picker grid (6-12 options) |
| **Quick start wizard** | Enterprise products | 3-step guided setup |

- Sample data: clearly labeled with a **persistent banner** "You're viewing sample data. [Start fresh] or [Keep exploring]"
- Template thumbnails: `200×150px`, hover to preview, click to create from template
- Always provide "Blank / Start from scratch" option alongside templates

### 5.4 No Dead Ends Rule (永不死路)

Every state must offer at least ONE of:
1. ✅ A CTA to create/add something
2. ✅ A link to relevant help/docs
3. ✅ A way to adjust the current view (filters, search)
4. ✅ Navigation to go back/home

**Audit checklist:**
- [ ] Every empty list has an empty state component
- [ ] Every search with 0 results shows suggestions
- [ ] Every error page has navigation intact
- [ ] Every permission block explains why + how to get access

---

## 6. Error States

### 6.1 Human Language Errors (人话错误提示)

| ❌ Technical | ✅ Human |
|-------------|---------|
| Error 503: Service Unavailable | We're having trouble connecting. Please try again in a moment. |
| 404 Not Found | We couldn't find that page. It may have been moved or deleted. |
| 422 Unprocessable Entity | Some of your information needs to be corrected. See the highlighted fields below. |
| 500 Internal Server Error | Something went wrong on our end. We've been notified and are looking into it. |
| ECONNREFUSED | We can't reach the server right now. Check your internet connection or try again. |
| TypeError: undefined | Something unexpected happened. Please refresh the page. |

### 6.2 Error Anatomy: Problem + Resolution

```
┌───────────────────────────────────────┐
│                                       │
│         [Illustration / Icon]         │
│                                       │
│     Oops, something went wrong        │  ← What happened (simple)
│                                       │
│     We couldn't save your changes     │  ← Specific context
│     because the server didn't         │
│     respond in time.                  │
│                                       │
│     [Try Again]  [Go to Dashboard]    │  ← Resolution paths
│                                       │
│     Still having trouble?             │
│     Contact support →                 │  ← Escalation path
│                                       │
└───────────────────────────────────────┘
```

### 6.3 Error Page Rules

| Rule | Implementation |
|------|---------------|
| **Maintain navigation** | Sidebar and top bar remain visible — never blank page |
| **Provide 2-3 actions** | Retry (primary), Go home (secondary), Contact support (link) |
| **Log automatically** | Send error details to monitoring (Sentry, etc.) without user action |
| **Show error ID** | Small muted text: "Error ID: abc-123" for support reference |
| **Don't blame the user** | "We couldn't..." not "You broke..." |
| **Preserve user input** | If form submission fails, keep all entered data |

### 6.4 Inline Field Errors vs Summary Errors

| Pattern | When to use |
|---------|-------------|
| **Inline** (字段级) | Default for all form validation — show error below the specific field |
| **Summary** (汇总级) | Server-side validation returns multiple errors; show alert box at form top |
| **Toast** (通知级) | Non-blocking system errors (save failed, sync error) |
| **Inline + Summary** | Complex forms (>10 fields) — summary links to individual fields |

**Summary error box:**
```
┌─ ⚠ Please fix the following errors: ─────────┐
│                                                │
│  • Email address is already in use  [→ field]  │
│  • Password must be at least 8 characters      │
│                                                │
└────────────────────────────────────────────────┘
```
- Background: `var(--red-50)`, border-left: `4px solid var(--red-500)`
- Scroll to summary box on submit failure
- Each error links/scrolls to the corresponding field

---

## 7. Loading States

### 7.1 Decision Tree

```
What is loading?
├── Full page content     → Skeleton screen (骨架屏)
├── User-initiated action → Spinner on button / inline
│   ├── < 1 second        → Spinner (don't show if < 300ms)
│   └── > 1 second        → Spinner + "Saving..." text
├── File upload            → Progress bar with percentage
├── Background process     → Toast notification when complete
└── Infinite list          → Skeleton rows at bottom
```

### 7.2 Skeleton Screens (骨架屏)

| Rule | Value |
|------|-------|
| Mirror actual layout | Skeleton shapes must match real content dimensions |
| Animation | Shimmer sweep left-to-right, `1.5s` duration, infinite |
| Shimmer gradient | `linear-gradient(90deg, transparent, rgba(255,255,255,0.4), transparent)` |
| Background | `var(--gray-200)` (light) or `var(--gray-700)` (dark) |
| Border-radius | Match real element's radius (e.g., `4px` for text, full for avatar) |
| Skip threshold | Don't show skeleton if content loads in **< 300ms** |
| Max display | Replace with real content within **3 seconds** or show error |

**Skeleton element sizes:**

| Element | Skeleton shape |
|---------|---------------|
| Heading | Rectangle `60%` width, `24px` height |
| Body text | Rectangle `100%` width, `16px` height, 3 rows |
| Avatar | Circle `40px` |
| Button | Rectangle `100px × 36px` |
| Image | Rectangle matching aspect ratio |
| Table row | Full-width rectangle `48px` height, repeated |

### 7.3 Spinner Patterns

| Context | Spinner type | Size |
|---------|-------------|------|
| Button (submitting) | Replace button text with spinner | `16px` |
| Inline (loading more) | Centered spinner | `24px` |
| Page section | Centered spinner + text | `32px` |
| Full page (avoid) | Centered spinner | `40px` |

- Spinner animation: `rotate 360deg` linear `800ms` infinite
- Minimum display time: **500ms** (avoid flash)
- Button state during loading: `disabled`, `opacity: 0.7`, `cursor: not-allowed`

### 7.4 Optimistic Updates (乐观更新)

| Action | Optimistic behavior | Rollback on failure |
|--------|--------------------|--------------------|
| Toggle (like, star) | Instant UI change | Revert + error toast |
| Add item to list | Immediately append | Remove + error toast |
| Edit inline text | Immediately show new value | Revert + error toast |
| Delete | Immediate remove + undo toast (5s) | Restore if undo or server fails |
| Reorder (drag) | Immediate reorder | Snap back + error toast |

**Undo toast:** `"Item deleted. [Undo]"` — auto-dismiss after `5000ms`, black background, bottom-center

### 7.5 Accessibility for Loading States

| Attribute | When to use |
|-----------|-------------|
| `aria-busy="true"` | On container while loading content |
| `aria-live="polite"` | On region that will be updated (search results, table body) |
| `aria-live="assertive"` | On critical error messages |
| `role="progressbar"` | On progress bars, with `aria-valuenow`, `aria-valuemin`, `aria-valuemax` |
| `role="status"` | On loading spinners with visually hidden text "Loading..." |
| Screen reader text | `<span class="sr-only">Loading content, please wait</span>` |

### 7.6 Long Wait Explanatory Text

| Duration | Treatment |
|----------|-----------|
| < 300ms | No indicator |
| 300ms – 2s | Spinner only |
| 2s – 10s | Spinner + "Loading..." |
| 10s – 30s | Progress bar + specific message ("Processing 1,247 records...") |
| 30s+ | Progress + ETA + "You can close this tab, we'll email you when done" |

---

## 8. Tables & Data Display

### 8.1 Table Structure

| Feature | Spec |
|---------|------|
| Header height | `44–48px` |
| Row height | `48–56px` (comfortable) or `36–40px` (compact) |
| Header background | `var(--surface-secondary)` or very subtle tint |
| Header font | `13px`, `font-weight: 600`, `text-transform: uppercase`, `letter-spacing: 0.5px` |
| Cell font | `14px`, `font-weight: 400` |
| Cell padding | `12px 16px` |
| Row border | `1px solid var(--border-subtle)` bottom |
| Row hover | `background: var(--hover-row)` |
| Alternating rows | Optional (avoid in modern design — use hover instead) |
| Corner radius | `8–12px` on table container |

### 8.2 Sortable Headers

```
Column Name ▲    ← Active sort: filled arrow, primary color
Column Name △    ← Inactive: hollow/muted arrow
Column Name      ← Not sortable: no arrow
```

| Property | Value |
|----------|-------|
| Sort indicator | `▲▼` arrows, `10px`, right of header text |
| Click area | Entire header cell |
| Default sort | Most relevant column, descending |
| Sort animation | Smooth row transition `300ms` |
| Multi-sort | `Shift+click` for secondary sort (show sort order badge `①②`) |

### 8.3 Pagination vs Infinite Scroll

| Approach | When to use | Specs |
|----------|-------------|-------|
| **Pagination** | Tables with >100 rows, data analysis, need to jump to page | `[← Prev] Page 1 of 24 [Next →]`, 25/50/100 per page selector |
| **Infinite scroll** | Feed-like content, activity logs, message lists | Load 25 at a time, skeleton rows as loading indicator |
| **Load more button** | Compromise — user controls when to load | `[Load more (showing 50 of 1,247)]` centered below table |

**Pagination bar:**
```
Showing 1-25 of 1,247 results     [25 ▾]  [← Prev] [1] [2] [3] ... [50] [Next →]
```
- Position: below table, right-aligned controls
- Height: `48px`
- Font size: `13px`

### 8.4 Row Actions

| Pattern | When to use | Implementation |
|---------|-------------|----------------|
| **Inline icon buttons** | ≤3 frequent actions | Show on hover, right side of row |
| **Dropdown menu** (⋮) | >3 actions or less frequent | `⋮` icon, right side, always visible |
| **Inline + overflow** | Mix of frequent + rare | 2 icons + `⋮` for more |
| **Row click** | Primary action is "view detail" | Entire row clickable, cursor pointer |

**Dropdown menu specs:**
- Trigger: `⋮` or `···` icon, `32px` hit target
- Menu width: `200px` min
- Menu items: `36px` height, `14px` font
- Destructive actions: red text, separated by divider at bottom
- Keyboard: `Enter` to open, `↑↓` to navigate, `Esc` to close

### 8.5 Bulk Selection

```
┌───┬────────────────────────────────────────────────────┐
│ ☐ │ Name           │ Status  │ Created    │ Actions   │  ← Header checkbox: select all
├───┼────────────────────────────────────────────────────┤
│ ☑ │ Project Alpha  │ Active  │ 2024-01-15 │ ⋮         │  ← Selected row: highlight bg
│ ☑ │ Project Beta   │ Draft   │ 2024-01-20 │ ⋮         │
│ ☐ │ Project Gamma  │ Active  │ 2024-02-01 │ ⋮         │
└───┴────────────────────────────────────────────────────┘

Bulk action bar (appears when ≥1 selected):
┌────────────────────────────────────────────────────────┐
│ 2 selected  [Export]  [Archive]  [Delete]   [✕ Clear]  │
└────────────────────────────────────────────────────────┘
```

| Property | Value |
|----------|-------|
| Checkbox column width | `48px` |
| Selected row bg | `var(--primary-50)` or light primary tint |
| Bulk bar position | Sticky top of table or floating bottom |
| Bulk bar bg | `var(--surface-elevated)`, shadow `0 2px 8px rgba(0,0,0,0.1)` |
| "Select all on this page" | Header checkbox selects visible rows |
| "Select all 1,247" | Link appears in bulk bar for cross-page selection |

### 8.6 Empty Table State

```
┌────────────────────────────────────────────────┐
│ Name    │ Status  │ Created    │ Actions       │  ← Headers remain visible
├────────────────────────────────────────────────┤
│                                                │
│          No projects found.                    │
│          [Create your first project]           │
│                                                │
└────────────────────────────────────────────────┘
```

- **Always show table headers** even when empty (maintains context — 保持表头可见)
- Center empty state message within table body
- Height: at least `200px` to avoid layout collapse

### 8.7 Responsive Tables

| Breakpoint | Treatment |
|------------|-----------|
| **≥ 1024px** | Full table with all columns |
| **768–1023px** | Hide low-priority columns, show on hover/expand |
| **< 768px** | Transform to **card view** (each row becomes a card) |

**Card view structure:**
```
┌─────────────────────────────┐
│ Project Alpha         [⋮]  │
│ Status: Active              │
│ Created: Jan 15, 2024       │
│ Owner: Jane Smith           │
└─────────────────────────────┘
```

---

## 9. Forms

### 9.1 Single-Column Layout Rule

| ✅ Do | ❌ Don't |
|-------|---------|
| Single column, full-width inputs | Side-by-side inputs (except: First/Last name, City/State/Zip) |
| Top-aligned labels | Left-aligned labels (increases completion time by 50%) |
| `max-width: 480px` for form container | Full-width forms spanning 1200px |
| Consistent input heights | Mixed heights for different input types |

**Input specs:**

| Property | Value |
|----------|-------|
| Input height | `40–44px` |
| Input font-size | `14–15px` |
| Input padding | `10px 12px` |
| Input border | `1px solid var(--border-default)` |
| Input border-radius | `6–8px` |
| Focus ring | `2px solid var(--primary)`, `offset: 2px` |
| Label font-size | `14px`, `font-weight: 500` |
| Label-to-input gap | `6–8px` |
| Input-to-input gap | `20–24px` |
| Help text | `13px`, `var(--text-tertiary)`, below input, `4px` gap |

### 9.2 Logical Grouping with Fieldsets

```
── Personal Information ──────────────
  Full Name     [________________]
  Email         [________________]

── Company Details ───────────────────
  Company       [________________]
  Role          [▾ Select role   ]

── Preferences ───────────────────────
  Timezone      [▾ Auto-detected ]
  Language      [▾ English       ]
```

| Property | Value |
|----------|-------|
| Fieldset legend | `16px`, `font-weight: 600` |
| Fieldset border | `none` (use visual spacing, not borders) |
| Gap between fieldsets | `32–40px` |
| Fieldset separator | Optional subtle `1px` line or just whitespace |

### 9.3 Inline Validation Timing

| Event | Validate? | Notes |
|-------|-----------|-------|
| On focus | ❌ No | Don't show errors before user types anything |
| On type (keystroke) | ❌ No (exception: password strength meter) | Distracting — let user finish |
| On blur (leave field) | ✅ Yes | Primary validation trigger (主要验证时机) |
| On submit | ✅ Yes | Catch any missed validations |
| After first error shown | ✅ On type | Once error is shown, validate live to clear it ASAP |

### 9.4 Smart Defaults (智能默认值)

| Field | Smart default |
|-------|---------------|
| Country | Detect from IP / browser locale |
| Timezone | `Intl.DateTimeFormat().resolvedOptions().timeZone` |
| Currency | Match detected country |
| Date format | Match locale (US: MM/DD/YYYY, EU: DD/MM/YYYY) |
| Language | Browser `navigator.language` |
| Team name | User's company name (if known) |
| Notification preferences | All on (opt-out is easier than opt-in) |

### 9.5 Autosave vs Explicit Save

| Approach | When to use | Implementation |
|----------|-------------|----------------|
| **Autosave** | Settings, profile, rich text editors | Debounce `1000ms`, show "Saved" indicator |
| **Explicit save** | Forms with validation, critical data | "Save" button, dirty state tracking |
| **Hybrid** | Complex editors | Autosave drafts, explicit publish/submit |

**Autosave indicator:**
```
Saving...  →  ✓ Saved just now  →  ✓ Saved 2 min ago
```
- Position: near the top-right of form area or in header
- Font: `13px`, `var(--text-tertiary)`
- "Saving..." shows spinner icon
- "Saved" shows for `3s` then fades to timestamp
- On error: "Failed to save. [Retry]" in red

### 9.6 Multi-Step Forms

| Property | Value |
|----------|-------|
| Max steps | **6** (ideally 3–4) |
| Step indicator | Horizontal at top (desktop) or vertical left (complex forms) |
| Navigation | "Back" (secondary) + "Continue" (primary) at form bottom |
| Skip | Allow skipping optional steps — mark as "(Optional)" in step indicator |
| Validation | Validate current step before allowing "Continue" |
| Progress persistence | Save each step server-side or in sessionStorage |
| Review step | Final step shows summary of all inputs with "Edit" links per section |
| Submit | Only on final step — never auto-submit mid-flow |

**Step indicator:**
```
  (1)──────(2)──────(3)──────(4)
 Details   Plan    Payment  Review
   ✓       ●        ○        ○
```

| State | Style |
|-------|-------|
| Completed | Checkmark icon, filled circle, primary color |
| Current | Filled circle, primary color, bold label |
| Upcoming | Hollow circle, muted color, regular label |
| Connector line | `2px`, colored for completed, muted for upcoming |

---

## Quick Reference: Spacing Scale

| Token | Value | Use |
|-------|-------|-----|
| `--space-1` | `4px` | Inline gaps, icon-to-text |
| `--space-2` | `8px` | Input inner padding, tight groups |
| `--space-3` | `12px` | Between related elements |
| `--space-4` | `16px` | Default component padding |
| `--space-5` | `20px` | Card padding |
| `--space-6` | `24px` | Section padding, grid gaps |
| `--space-8` | `32px` | Section separators |
| `--space-10` | `40px` | Page margins, major sections |
| `--space-12` | `48px` | Hero padding |
| `--space-16` | `64px` | Page top/bottom padding |

## Quick Reference: Transition Defaults

| Property | Duration | Easing |
|----------|----------|--------|
| Color, background | `150ms` | `ease` |
| Transform (hover scale) | `200ms` | `ease-out` |
| Sidebar collapse | `200ms` | `ease` |
| Modal open | `200ms` | `ease-out` |
| Modal close | `150ms` | `ease-in` |
| Skeleton shimmer | `1500ms` | `linear` (infinite) |
| Toast slide-in | `300ms` | `cubic-bezier(0.4, 0, 0.2, 1)` |
| Page transition | `200ms` | `ease` |
| Expand/collapse | `300ms` | `ease` |
| Chart animation | `400ms` | `ease-out` |

## Quick Reference: z-index Scale

| Layer | z-index | Element |
|-------|---------|---------|
| Base | `0` | Page content |
| Dropdown | `100` | Menus, selects, popovers |
| Sticky | `200` | Sticky headers, filter bars |
| Sidebar overlay | `300` | Mobile sidebar |
| Modal scrim | `400` | Background overlay |
| Modal | `500` | Dialog content |
| Toast | `600` | Notification toasts |
| Tooltip | `700` | Tooltips, command palette |
| Emergency | `9999` | Critical system alerts |
