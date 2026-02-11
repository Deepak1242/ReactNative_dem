a# Mobile E-commerce Application Plan

## Overview
A production-ready mobile e-commerce application built with React Native. The app prioritizes "Offline-First" architecture using caching mechanisms to handle connectivity issues gracefully. It connects to the generic DummyJSON API for product data and allows users to browse, view details, and manage a shopping cart.

## Project Type
**MOBILE** (Primary Agent: `mobile-developer`)

## Success Criteria
- [x] User can view products even when offline (if previously fetched).
- [x] "Proper failing mechanism" shows graceful error UI, not crashes.
- [x] UI/UX is premium (NativeWind/Tailwind) and responsive.
- [x] State management (Cart) persists across app reloads.
- [x] Testing infrastructure (Jest) is configured for future test writing.

## Tech Stack
- **Framework**: React Native (via Expo)
- **Language**: TypeScript
- **Styling**: NativeWind (Tailwind CSS)
- **State Management**: Zustand (with Persist Middleware)
- **Data Fetching/Caching**: TanStack Query (React Query) + Async Storage
- **Navigation**: Expo Router (File-based routing)
- **Icons**: Lucide React Native

## File Structure
```
/
├── app/                    # Expo Router pages
│   ├── index.tsx           # Home/Feed
│   ├── product/[id].tsx    # Product Details
│   ├── cart.tsx            # Shopping Cart
│   └── _layout.tsx         # Root Layout & Providers
├── src/
│   ├── components/         # Reusable UI
│   │   ├── ProductCard.tsx
│   │   ├── ErrorBoundary.tsx
│   │   └── CartItem.tsx
│   ├── store/              # Zustand Stores
│   │   └── useCartStore.ts
│   ├── services/           # API & Caching Layer
│   │   └── api.ts
│   └── types/              # TypeScript Definitions
├── __tests__/              # Jest Tests (Infrastructure)
└── package.json
```

## Task Breakdown

### Phase 1: Foundation (Agent: `mobile-developer`)
- [x] **Task 1: Project Initialization**
  - Input: `npx create-expo-app`
  - Output: Working Hello World app with TypeScript.
  - Verify: `npm start` opens in simulator/web.
- [x] **Task 2: Styling Setup**
  - Input: Configure NativeWind (Tailwind v4/v3).
  - Output: `className="bg-red-500"` works.
  - Verify: Red background visible on text.
- [x] **Task 3: Navigation & Layout**
  - Input: Setup `app/_layout.tsx` with Stack Navigation.
  - Output: Navigation between Home -> Detail.
  - Verify: Click dummy link -> transitions to detail page.

### Phase 2: Core Logic (Agent: `mobile-developer`)
- [x] **Task 4: State Management (Offline Cart)**
  - Input: Create `useCartStore` with `persist` middleware (AsyncStorage).
  - Output: `addToCart` / `removeFromCart` functions working.
  - Verify: Add item, reload app -> item still in state.
- [x] **Task 5: Data Layer (Offline Products)**
  - Input: Setup TanStack Query with `staleTime` and persistence.
  - Output: API hooks `useProducts` and `useProductDetails`.
  - Verify: Turn off wifi -> app still shows cached data (after first load).

### Phase 3: UI Implementation (Agent: `mobile-developer`)
- [x] **Task 6: Product Feed UI**
  - Input: Grid layout using `FlatList`.
  - Output: Beautiful product cards with images/price.
  - Verify: Scroll is smooth, images load.
- [x] **Task 7: Product Detail & Cart UI**
  - Input: Dedicated screens for "Add to Cart" flow.
  - Output: Detailed view and Cart summary screen.
  - Verify: "Add to Cart" updates badge count instantly.

### Phase 4: Resilience & Quality (Agent: `test-engineer`)
- [x] **Task 8: "Proper Failing" Mechanism**
  - Input: Create Global ErrorBoundary and API Error States.
  - Output: "Something went wrong" UI with "Retry" button.
  - Verify: Disconnect network -> Show "Offline" banner, not crash.
- [x] **Task 9: Test Infrastructure**
  - Input: Configure Jest and React Native Testing Library.
  - Output: `npm test` runs (even with 0 tests).
  - Verify: `npm test` passes dummy test.

## ✅ PHASE X: Verification
- [x] Security: `security_scan.py` (No secret leaks)
- [x] Lint: `lint_runner.py` (No ESLint errors)
- [x] Type Check: `tsc` passes
- [x] Build: App builds without error
