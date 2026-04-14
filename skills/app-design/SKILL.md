---
name: app-design
description: Use when designing app interfaces, dashboards, mobile screens, or internal tools for any Rama OS project. Applies brand-kit tokens and enforces UI/UX standards.
---

# App Design

Builds production-grade app UIs. Always load `brand-kit` first for the active project.

---

## Before writing a single line

1. **Load brand-kit** → get colors, fonts, token values
2. **Identify the user** — who uses this screen, what are they trying to do?
3. **Define the primary action** — one screen, one job
4. **Map the data** — what data is displayed, what can be changed?

---

## Stack

- **Framework:** Next.js (App Router) or React
- **Styling:** Tailwind CSS + CSS custom properties
- **Components:** Build from scratch or shadcn/ui — never vanilla MUI or Chakra
- **State:** Zustand for client state, TanStack Query for server state
- **Data:** Supabase — always scoped by `org_id` (see `supabase-rls-check`)

---

## Rama OS dashboard patterns

Most internal tools follow this layout:

```
┌─────────────────────────────────────────────┐
│ Sidebar (240px)   │ Main content area        │
│  - Logo           │  - Page header           │
│  - Nav items      │  - Filters / actions     │
│  - User           │  - Data table or cards   │
│                   │  - Empty / loading state │
└─────────────────────────────────────────────┘
```

**Dark mode by default for Rama OS.** Light mode for Ixxa/Felix customer-facing apps.

---

## Token setup (Rama OS dark)

```css
:root {
  --color-bg: #0F172A;
  --color-surface: #1E293B;
  --color-border: #334155;
  --color-text: #F8FAFC;
  --color-muted: #94A3B8;
  --color-primary: #3B82F6;
  --color-primary-hover: #2563EB;
  --color-success: #22C55E;
  --color-warning: #F59E0B;
  --color-danger: #EF4444;
}
```

---

## Component patterns

### Data table
```tsx
<div className="rounded-xl border border-[var(--color-border)] overflow-hidden">
  <table className="w-full text-sm">
    <thead className="bg-[var(--color-surface)] text-[var(--color-muted)]">
      <tr>
        <th className="px-4 py-3 text-left font-medium">Column</th>
      </tr>
    </thead>
    <tbody className="divide-y divide-[var(--color-border)]">
      <tr className="hover:bg-[var(--color-surface)] transition-colors">
        <td className="px-4 py-3">Value</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Stat card
```tsx
<div className="bg-[var(--color-surface)] rounded-xl p-6 border border-[var(--color-border)]">
  <p className="text-[var(--color-muted)] text-sm font-medium">Metric label</p>
  <p className="text-3xl font-bold text-[var(--color-text)] mt-2">$12,450</p>
  <p className="text-[var(--color-success)] text-sm mt-1">↑ 12% from last week</p>
</div>
```

### Empty state
```tsx
<div className="flex flex-col items-center justify-center py-24 text-center">
  <div className="w-12 h-12 rounded-full bg-[var(--color-surface)] flex items-center justify-center mb-4">
    <Icon className="text-[var(--color-muted)]" />
  </div>
  <p className="text-[var(--color-text)] font-medium">No items yet</p>
  <p className="text-[var(--color-muted)] text-sm mt-1">Create one to get started</p>
</div>
```

---

## UX rules

**One primary action per screen** — if there are three equally prominent buttons, there's a design problem.

**Loading states are not optional** — every data fetch needs a skeleton or spinner. No layout shift.

**Empty states are content** — write real copy, not "No data found". Tell the user what to do.

**Errors surface clearly** — toast for transient errors, inline for form errors, full-page for catastrophic failures.

**Mobile matters** — even internal tools get used on phones. Min touch target: 44px.

---

## Quality checklist

- [ ] Primary action is visually dominant
- [ ] Loading, empty, and error states handled
- [ ] No hardcoded colors outside CSS variables
- [ ] Touch targets ≥ 44px
- [ ] Data scoped by `org_id` (enforced at query level)
- [ ] No placeholder copy or mock data in deliverable
- [ ] Responsive at 375px and 1280px minimum
