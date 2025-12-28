# Rule: Generating Synthetic Data for Features

## Goal

Create realistic synthetic data that enables UI development before backend implementation. Synthetic data allows developers to build and validate the complete user interface without waiting for backend APIs.

## When to Use This Rule

Use this rule during **Phase 1** of the 4-phase development workflow, before building the UI. The synthetic data created here will power the UI until the backend is ready.

## Process

1. **Review the PRD:** Read the Data Model section to understand entities, fields, and relationships.
2. **Check Existing Types:** Look for existing TypeScript interfaces in the codebase that can be reused or extended.
3. **Define Types:** Create TypeScript interfaces matching the required data shape.
4. **Generate Fixtures:** Create synthetic data files with realistic sample data.
5. **Validate Coverage:** Ensure data covers all UI states the feature requires.

## Output

- **Format:** TypeScript (`.ts`)
- **Location:** `src/data/synthetic/` or alongside the feature in a `data/` subdirectory
- **Files:**
  - `types.ts` - TypeScript interfaces (or add to existing types file)
  - `[feature]-data.ts` - Synthetic data exports

## Guidelines for Quality Synthetic Data

### Use Realistic Values
- Use real-sounding names, emails, and addresses (not "test123" or "foo@bar.com")
- Use plausible dates, amounts, and quantities
- Vary the data to represent real-world diversity

**Good:**
```typescript
{ name: "Sarah Chen", email: "sarah.chen@company.com", role: "Engineering Manager" }
{ name: "Marcus Johnson", email: "m.johnson@startup.io", role: "Senior Developer" }
```

**Bad:**
```typescript
{ name: "Test User", email: "test@test.com", role: "Test" }
{ name: "User 2", email: "user2@example.com", role: "Role" }
```

### Cover All UI States
Create data that exercises every state the UI needs to display:

- **Normal state:** Typical data with all fields populated
- **Empty state:** Empty arrays, null optional fields
- **Edge cases:** Very long strings, maximum values, minimum values
- **Error scenarios:** Data that would trigger validation errors (for testing error UI)

### Include Sufficient Volume
- **Lists:** Include 5-10 items to test scrolling, pagination, and layout
- **Nested data:** Include 2-3 levels of nesting if applicable
- **Relationships:** Include data that demonstrates entity relationships

### Make Data Easily Swappable
Structure exports so they can be easily replaced with API calls later:

```typescript
// synthetic/users-data.ts
export const syntheticUsers: User[] = [...];

// Later in component, easy to swap:
// import { syntheticUsers as users } from './data/synthetic/users-data';
// becomes:
// const { data: users } = useQuery('users', fetchUsers);
```

## Example Output Structure

### types.ts
```typescript
export interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'member' | 'viewer';
  avatarUrl?: string;
  createdAt: Date;
  lastActiveAt?: Date;
}

export interface Team {
  id: string;
  name: string;
  members: User[];
  createdAt: Date;
}
```

### users-data.ts
```typescript
import { User, Team } from './types';

export const syntheticUsers: User[] = [
  {
    id: 'usr_001',
    name: 'Sarah Chen',
    email: 'sarah.chen@acme.com',
    role: 'admin',
    avatarUrl: 'https://i.pravatar.cc/150?u=sarah',
    createdAt: new Date('2023-06-15T09:00:00Z'),
    lastActiveAt: new Date('2024-01-10T14:30:00Z'),
  },
  {
    id: 'usr_002',
    name: 'Marcus Johnson',
    email: 'm.johnson@acme.com',
    role: 'member',
    avatarUrl: 'https://i.pravatar.cc/150?u=marcus',
    createdAt: new Date('2023-08-22T11:00:00Z'),
    lastActiveAt: new Date('2024-01-09T16:45:00Z'),
  },
  {
    id: 'usr_003',
    name: 'Elena Rodriguez',
    email: 'e.rodriguez@acme.com',
    role: 'member',
    createdAt: new Date('2023-11-01T08:00:00Z'),
    // No avatar - tests fallback UI
    // No lastActiveAt - tests optional field handling
  },
  {
    id: 'usr_004',
    name: 'A very long name that might cause layout issues in the UI component',
    email: 'longname@acme.com',
    role: 'viewer',
    createdAt: new Date('2024-01-01T00:00:00Z'),
  },
];

export const syntheticTeams: Team[] = [
  {
    id: 'team_001',
    name: 'Engineering',
    members: syntheticUsers.slice(0, 3),
    createdAt: new Date('2023-06-01T00:00:00Z'),
  },
  {
    id: 'team_002',
    name: 'Design',
    members: [], // Empty team - tests empty state
    createdAt: new Date('2023-07-15T00:00:00Z'),
  },
];

// Helper for empty state testing
export const emptyUsers: User[] = [];

// Helper for loading state (if needed for Storybook/tests)
export const loadingState = { isLoading: true, data: null };
```

## Checklist Before Moving to UI Phase

- [ ] Types/interfaces defined and exported
- [ ] Synthetic data uses realistic values
- [ ] Normal state data included (5-10 items for lists)
- [ ] Empty state data included
- [ ] Edge cases covered (long strings, nulls, min/max values)
- [ ] Data is exported and importable by components
- [ ] Relationships between entities are represented
- [ ] Optional fields are both present and absent in different records

## Integration with Existing Codebase

Before creating new types, check for:
- Existing type definitions that can be extended
- Shared types in `src/types/` or similar
- API response types that should match

If existing types exist, extend them rather than duplicating:

```typescript
import { BaseUser } from '@/types/user';

// Extend existing type for this feature
export interface UserWithActivity extends BaseUser {
  lastActiveAt?: Date;
  activityScore: number;
}
```
