# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

AirSquared Intelligent Sales is a React-based sales intelligence platform built with TypeScript, Vite, Supabase, and shadcn/ui. The application provides client management, opportunity tracking, and AI-powered sales strategy tools with psychological profiling capabilities.

## Development Commands

```bash
# Install dependencies
npm i

# Start development server (runs on http://localhost:8080)
npm run dev

# Build for production
npm run build

# Build for development (with dev optimizations)
npm run build:dev

# Lint code
npm run lint

# Preview production build
npm run preview
```

## Technology Stack

- **Frontend**: React 18 + TypeScript
- **Build Tool**: Vite 5.4 with SWC for fast compilation
- **Backend**: Supabase (PostgreSQL + Edge Functions)
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Styling**: Tailwind CSS 3.4
- **Routing**: React Router 6.30
- **State Management**: TanStack React Query 5.8 (server state only, no global client state)
- **Forms**: React Hook Form + Zod validation
- **Icons**: Lucide React

## Application Architecture

### Entry Point & Routing

**App.tsx** is the root component containing:
- React Query client initialization
- Supabase auth session management
- Route definitions with `<ProtectedRoute>` wrapper for all authenticated pages
- Provider hierarchy: QueryClient → TooltipProvider → Router → Toaster components

**Route Structure:**
```
/auth              - Public authentication page
/                  - Redirects to /clients
/clients           - Client list/management (protected)
/clients/:clientId - Client detail page (protected)
/opportunities     - Opportunity pipeline view (protected)
/strategize        - Embedded AI chatbot (protected)
/users             - User management, admin only (protected)
```

### Data Layer

**Supabase Integration** (src/integrations/supabase/):
- `client.ts`: Singleton Supabase client with auto-refresh tokens
- `types.ts`: Auto-generated TypeScript types from database schema
- Environment variables: `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`

**Database Tables:**
- `clients`: Client records with tier, sector, deal size, win rates
- `opportunities`: Service opportunities with 3-year revenue projections
- `user_roles`: RBAC mapping (admin, manager, sales, viewer)
- `client_access`: User-to-client visibility permissions
- `email_templates`: PSI marketing templates with influence principles
- `generated_emails`: History of AI-generated emails

**Supabase Edge Functions** (supabase/functions/):
- `create-user`: Admin function to create new users
- `update-user`: Admin function to update user credentials
- `delete-user`: Admin function to remove users
- `list-users`: Admin function to list all users
- All functions require Bearer token authentication and admin role verification

### Custom Hooks Pattern

All data fetching/mutations are in `src/hooks/` following consistent patterns:

**Query Hooks** (read operations):
```typescript
export function useClients() {
  return useQuery({
    queryKey: ["clients"],
    queryFn: async () => { /* fetch logic */ }
  });
}
```

**Mutation Hooks** (write operations):
```typescript
export function useAssignRole() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ userId, role }) => { /* mutation logic */ },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["users"] });
      toast({ title: "Success message" });
    },
    onError: (error) => {
      toast({ title: "Error", variant: "destructive" });
    }
  });
}
```

All mutations include error handling, query invalidation, and toast notifications.

### Component Organization

**src/pages/**: Route-based page components (Auth, Clients, Opportunities, Strategize, UserManagement, ClientDetails)
**src/components/**: Shared components
- `Layout.tsx`: Main layout wrapper with navigation header, auth state, logout
- `ui/`: shadcn/ui component library (50+ pre-built components)

**src/lib/**:
- `utils.ts`: `cn()` function for merging Tailwind classes
- `userValidation.ts`: Zod schemas for input validation

**src/data/**:
- `clientIntelligenceLoader.ts`: Hardcoded client intelligence profiles with psychological analysis

### Authentication & Authorization

**Auth Flow:**
1. Supabase session-based authentication with JWT tokens
2. `ProtectedRoute` wrapper checks authentication, redirects to /auth if not logged in
3. Session persisted to localStorage with auto-refresh

**Authorization:**
- RBAC via `user_roles` table with roles: admin, manager, sales, viewer
- Database function `has_role()` for permission checks
- Frontend admin check: email whitelist (`henryb@binaryadvisers.com`, `hmc@howardmcohen.com`)
- Client access control via `client_access` table for granular permissions

### Path Aliases

Use `@/` to reference `src/` directory:
```typescript
import { supabase } from "@/integrations/supabase/client";
import { Button } from "@/components/ui/button";
```

## Key Architectural Patterns

### State Management Strategy
- **Server State**: React Query handles ALL server data (queries, mutations, caching, refetching)
- **UI State**: React `useState` in components for filters, dialogs, form inputs
- **No Redux/Zustand**: Simple approach suitable for mid-sized applications

### Component Composition
- Use shadcn/ui components as building blocks
- Import from `@/components/ui/` (e.g., Button, Input, Dialog, Table)
- Components are unstyled primitives + Tailwind CSS for customization
- Accessible by default (ARIA attributes, keyboard navigation)

### Data Flow
1. Page component renders and mounts
2. Custom hook (e.g., `useClients()`) triggers React Query fetch
3. Query result provides `data`, `isLoading`, `error` states
4. User action triggers mutation hook (e.g., `useAssignRole()`)
5. Mutation success → query invalidation → automatic refetch → UI updates

### Mobile Responsiveness
- Pages include both desktop table and mobile card views
- `use-mobile` hook for breakpoint detection
- Responsive navigation in Layout component

## Adding New Features

### Add a New Page
1. Create component in `src/pages/NewPage.tsx`
2. Add route in `App.tsx` inside `<Routes>` (wrap with `<ProtectedRoute>` if auth required)
3. Create data hooks in `src/hooks/` if needed
4. Update navigation links in `Layout.tsx`

### Add a Database Table
1. Create migration in `supabase/migrations/YYYYMMDDHHMMSS_description.sql`
2. Run migration against Supabase project
3. Regenerate types: Update `src/integrations/supabase/types.ts` with new table definitions
4. Create hooks in `src/hooks/` for queries/mutations

### Add a New UI Component
- Use existing shadcn/ui components from `src/components/ui/`
- If component doesn't exist, add via shadcn CLI or create custom component
- Follow shadcn patterns: Radix primitive + Tailwind styling + variants via CVA

## Important Implementation Details

### Client Intelligence System
- Each client has a psychological profile with Big Five personality traits
- Profiles stored in `src/data/clientIntelligenceLoader.ts`
- Currently hardcoded for 4 clients (Mecklenburg, Maplewood, Gaston, Abba)
- Used for strategic engagement recommendations

### Email Templates with Influence Principles
- Templates in `email_templates` table use psychological influence principles
- Principles: reciprocity, consistency, social_proof, authority, liking, scarcity, unity
- AI-generated emails stored in `generated_emails` table

### CSV Export Pattern
Pages implement CSV export using:
```typescript
const csvContent = "data:text/csv;charset=utf-8," + /* CSV string */;
const encodedUri = encodeURI(csvContent);
const link = document.createElement("a");
link.setAttribute("href", encodedUri);
link.setAttribute("download", "filename.csv");
document.body.appendChild(link);
link.click();
document.body.removeChild(link);
```

### Embedded Chatbot
- Strategize page embeds Chatbase AI chatbot via iframe
- Chatbot widget visibility toggled based on current route
- Full-height iframe for immersive experience

## Development Environment

- **Dev Server Port**: 8080 (configured in vite.config.ts)
- **Environment Variables**: Defined in `.env`, prefixed with `VITE_`
- **Hot Module Replacement**: Enabled via Vite + React SWC plugin
- **Lovable Tagger**: Development-only plugin for component tagging (Lovable.dev integration)

## Common Patterns & Conventions

- **Toast Notifications**: Use `toast()` from `@/hooks/use-toast` for user feedback
- **Loading States**: React Query provides `isLoading`, `isPending` states
- **Error Handling**: Try-catch in mutation functions, display toast on error
- **Form Validation**: Zod schemas with React Hook Form integration
- **Styling**: Tailwind utility classes, semantic color names (e.g., `coral-dark`, `status-green`)
- **Type Safety**: Leverage auto-generated Supabase types for all database operations

## Testing

No test framework is currently configured. To add testing:
1. Install Vitest + React Testing Library
2. Configure `vitest.config.ts`
3. Add test scripts to package.json
4. Create tests alongside components with `.test.tsx` extension
