# AGENTS.md - GreenNest Development Guide

This file provides guidelines for AI coding agents working on the GreenNest Plant Care Application.

---

## Project Overview

GreenNest is a mobile-first React 19 + TypeScript PWA for plant care management. The app features plant tracking, care reminders, photo uploads, and community features.

**Tech Stack:** React 19.2, TypeScript 5.9, Vite 7.3, Tailwind CSS 4.x, ESLint 9.x

---

## Build Commands

```bash
# Development
npm run dev              # Start Vite dev server with HMR

# Building
npm run build            # Run TypeScript check + Vite build
npm run build-only       # Vite build only (skip type check)

# Linting
npm run lint             # Run ESLint on entire project

# Preview
npm run preview          # Preview production build locally
```

**Running Tests:**
```bash
# Install test dependencies first, then:
npm run test             # Run all tests
npm run test:watch       # Watch mode for development
npm run test:coverage    # Coverage report
# For single test file:
npm run test -- path/to/test.file.ts
```

**Type Checking:**
```bash
npx tsc -b              # TypeScript build/check (used in npm run build)
npx tsc --noEmit        # Type check without emitting files
```

---

## Code Style Guidelines

### TypeScript Strict Mode

The project uses TypeScript strict mode with these enforced rules:
- `strict: true`
- `noUnusedLocals: true` - Report unused local variables
- `noUnusedParameters: true` - Report unused function parameters
- `noFallthroughCasesInSwitch: true` - Require break statements
- `noUncheckedSideEffectImports: true` - Verify imports have side effects

**Always:**
- Declare proper types for function parameters and return values
- Use interfaces for object shapes, types for unions/primitives
- Enable strictNullChecks behavior (implicit in strict mode)

```typescript
// Good
interface Plant {
  id: string;
  nickname: string;
  speciesId: string;
}

const getPlantById = (id: string): Plant | undefined => {
  return plants.find(p => p.id === id);
}

// Avoid - missing types
const getPlant = (id) => { ... }
```

### React Component Patterns

**File Naming:** PascalCase for components, camelCase for utilities
- Components: `PlantCard.tsx`, `CareSchedule.tsx`
- Hooks: `usePlants.ts`, `useCareReminders.ts`
- Utils: `formatDate.ts`, `validatePlant.ts`

**Component Structure:**
```typescript
// 1. Imports (grouped: React → external → internal → CSS)
import { useState, useEffect } from 'react';
import { useQuery } from '@tanstack/react-query';
import { Button } from '@/components/ui';
import { plantService } from '@/services';
import './PlantCard.css';

// 2. Types/interfaces
interface PlantCardProps {
  plant: Plant;
  onEdit?: (id: string) => void;
  onDelete?: (id: string) => void;
}

// 3. Component (named export preferred)
export function PlantCard({ plant, onEdit, onDelete }: PlantCardProps) {
  // 4. Hooks (alphabetical)
  const [isExpanded, setIsExpanded] = useState(false);
  
  // 5. Derived state
  const nextWatering = calculateNextWatering(plant);
  
  // 6. Event handlers
  const handleComplete = () => {
    onComplete(plant.id);
  };
  
  // 7. Render
  return (
    <div className="plant-card">
      <img src={plant.imageUrl} alt={plant.nickname} />
      <h3>{plant.nickname}</h3>
    </div>
  );
}
```

### Import Conventions

```typescript
// Order groups (separate with blank lines):
// 1. React core
import { useState, useEffect } from 'react';

// 2. Third-party libraries
import { useQuery, useMutation } from '@tanstack/react-query';
import { z } from 'zod';

// 3. Internal - absolute imports
import { Button } from '@/components/ui';
import { usePlants } from '@/hooks/usePlants';

// 4. Internal - relative imports
import { formatDate } from '@/utils/date';
import './Component.css';

// Avoid barrel exports (index.ts) for better tree-shaking
// Import directly: @/components/Button/Button.tsx
```

### Naming Conventions

```typescript
// Variables & Functions: camelCase
const plantCollection = [];
const getPlantsByUser = (userId: string) => { ... }

// Constants: SCREAMING_SNAKE_CASE
const MAX_PLANTS_PER_USER = 100;
const CARE_REMINDER_INTERVAL = 7 * 24 * 60 * 60 * 1000;

// Interfaces: PascalCase (no "I" prefix)
interface Plant { ... }
interface CareSchedule { ... }

// Types: PascalCase
type PlantStatus = 'healthy' | 'needs-care' | 'critical';

// Enums: PascalCase
enum CareTaskType {
  Water = 'water',
  Fertilize = 'fertilize',
  Prune = 'prune',
}

// CSS Classes: kebab-case
.plant-card { }
.care-schedule { }
```

### Error Handling

```typescript
// Use Error boundaries for React component errors
// Use try/catch for async operations
// Create custom error classes for domain errors

class PlantNotFoundError extends Error {
  constructor(plantId: string) {
    super(`Plant with ID ${plantId} not found`);
    this.name = 'PlantNotFoundError';
  }
}

async function fetchPlant(id: string): Promise<Plant> {
  try {
    const response = await plantService.getById(id);
    if (!response.data) {
      throw new PlantNotFoundError(id);
    }
    return response.data;
  } catch (error) {
    if (error instanceof PlantNotFoundError) {
      throw error;
    }
    console.error('Failed to fetch plant:', error);
    throw new Error('Unable to load plant. Please try again.');
  }
}

// Use error boundaries in UI
<ErrorBoundary fallback={<PlantError />}>
  <PlantDetail id={plantId} />
</ErrorBoundary>
```

### CSS & Styling (Tailwind CSS 4.x)

```typescript
// Use Tailwind utility classes with custom design tokens
// See @/Requirement/UIUXDesign.md for design tokens

// Good - using Tailwind utilities
<div className="flex items-center gap-4 p-4 bg-white rounded-lg shadow-md">
  <img className="w-16 h-16 rounded-lg object-cover" src={src} />
  <div className="flex-1">
    <h3 className="font-semibold text-earth-800">{name}</h3>
  </div>
</div>

// Custom colors from design system
<div className="text-primary-500 bg-primary-50">
  Styled with design tokens
</div>

// Use CSS Modules for component-specific styles when needed
import styles from './PlantCard.module.css';
<div className={styles.card}>...</div>
```

---

## Project Structure

```
greennest/
├── src/
│   ├── components/       # Reusable UI components (atomic design)
│   │   ├── ui/          # Atoms: Button, Input, Card, Badge, etc.
│   │   ├── molecules/    # PlantCard, CareTaskItem, etc.
│   │   └── organisms/    # PlantGrid, CareSchedule, etc.
│   ├── features/         # Feature-based modules
│   │   ├── auth/
│   │   ├── plants/
│   │   ├── care/
│   │   └── photos/
│   ├── pages/           # Route-level components
│   ├── hooks/           # Custom React hooks
│   ├── stores/          # Zustand state stores
│   ├── services/        # API services (Supabase client)
│   ├── types/          # TypeScript type definitions
│   ├── utils/          # Utility functions
│   └── styles/         # Global styles, design tokens
├── Requirement/         # PRD, DesignDoc, UIUXDesign
├── public/             # Static assets
└── dist/               # Production build output
```

---

## State Management

**Zustand** for client state (user session, UI preferences):
```typescript
import { create } from 'zustand';

interface UIState {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

export const useUIStore = create<UIState>((set) => ({
  theme: 'light',
  setTheme: (theme) => set({ theme }),
}));
```

**TanStack Query** for server state (API data, caching):
```typescript
import { useQuery, useMutation } from '@tanstack/react-query';

export const usePlants = () => {
  return useQuery({
    queryKey: ['plants'],
    queryFn: () => plantService.getAll(),
    staleTime: 5 * 60 * 1000,
  });
};
```

---

## API Integration

Supabase backend - use the centralized service layer:
```typescript
import { supabase } from '@/services/supabase';

async function createPlant(plant: PlantInput): Promise<Plant> {
  const { data, error } = await supabase
    .from('plants')
    .insert(plant)
    .select()
    .single();
    
  if (error) throw new Error(error.message);
  return data;
}
```

---

## Testing

- Use **Vitest** for unit tests
- Place tests alongside source files: `Component.test.tsx`
- Aim for meaningful test coverage on business logic
- Test user flows, not implementation details
- Mock API calls with MSW or similar

---

## Git Workflow

- **Commits:** Clear, descriptive messages explaining what/why
- **Branches:** Feature branches from `main`, PRs for review
- **Don't commit:** `dist/`, `node_modules/`, `.env` files

---

## Key Files to Reference

- `@/Requirement/PRD.md` - Product requirements
- `@/Requirement/DesignDoc.md` - Technical architecture
- `@/Requirement/UIUXDesign.md` - UI/UX specifications including design tokens

---

## Linting & Formatting

ESLint configuration enforces:
- React Hooks rules (exhaustive-deps)
- TypeScript best practices
- No unused variables
- Consistent formatting

Run `npm run lint` before committing to catch issues early.
