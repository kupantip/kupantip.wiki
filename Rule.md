# 🧹 Code Style & Formatting Guide (Next.js + TypeScript)

This project follows a strict and automated code style to keep our codebase **clean**, **consistent**, and **bug-free**.  
Follow these rules and use the provided scripts before committing.

---

## 📁 File & Folder Naming
- ✅ **Use PascalCase** for components files: `UserCard.tsx`, `use-user.ts`.
- ✅ **Use camelCase** for function files: `useUser.ts`.
- ✅ Co-locate component files in their own folder:

- ✅ Use `@/` absolute imports instead of deep relative paths.
- ❌ Don’t mix server & client code in the same file.

---

## 🧩 Components
- ✅ Prefer **Server Components** (no `"use client"` unless you need state/effects/refs).
- ✅ Component names in **PascalCase**. One component per file.
- ✅ Define props with `type Props = { ... }` and keep them typed.
- ❌ Don’t mutate props or pass huge prop bags (group related props).

---

## 🪝 Hooks & Utilities
- ✅ Hooks: use `useSomething` naming convention.
- ✅ Place shared hooks under `hooks/`, general helpers under `lib/` or `utils/`.
- ✅ Hooks must be called unconditionally at the top level.
- ❌ Don’t perform network calls inside random utils — use route handlers or server actions.

---

## 📥 Imports
- ✅ Import order (auto-sorted by ESLint):
1. Node / third-party
2. `@/` imports
3. Relative `./` imports
- ❌ Don’t use deep `../../../../` relative imports.

---

## 🎨 Styling
- ✅ Use one approach consistently:
- Tailwind (with `prettier-plugin-tailwindcss`), **or**
- CSS Modules (`*.module.css`), **or**
- a design system (MUI/shadcn)
- ❌ Don’t mix multiple styling systems in the same component.

---

## 🌐 Data Fetching
- ✅ Use `fetch()` or `axios` with `{ cache, revalidate }` in server components.
- ✅ Mutations go through **server actions** or **route handlers** (`app/api/**/route.ts`).
- ❌ Don’t fetch the same data on server + client without a reason.

---

## 🔑 Environment Variables
- ✅ Store secrets in `.env` (never commit).
- ✅ Prefix client-safe variables with `NEXT_PUBLIC_`.
- ❌ Never access `process.env` inside client components.

---

## 🧪 Testing & Linting
- ✅ Co-locate tests with code (`*.test.tsx`).
- ✅ CI & local checks must pass:

