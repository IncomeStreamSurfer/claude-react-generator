---
name: react-generator
description: Generates production-ready React components and custom hooks with TypeScript, following modern best practices and patterns. Use when building React components, hooks, or need React architecture guidance.
license: MIT
---

# React Component and Hook Generator

This skill provides expert guidance for generating production-quality React components and custom hooks with TypeScript support, following modern React best practices and design patterns.

## When to Use This Skill

- Creating new React functional components
- Building custom React hooks
- Setting up component architecture and file structure
- Implementing React patterns (compound components, render props, etc.)
- Adding TypeScript types to React components
- Creating reusable UI components
- Implementing state management within components
- Building form components with validation
- Creating context providers and consumers

## Core Capabilities

### Component Generation

1. **Functional Components**: Create modern React functional components with proper TypeScript typing
2. **Component Props**: Define clear, type-safe prop interfaces with JSDoc comments
3. **State Management**: Implement useState, useReducer for local state
4. **Side Effects**: Properly handle useEffect with cleanup functions
5. **Memoization**: Apply React.memo, useMemo, useCallback where appropriate
6. **Error Boundaries**: Create error boundary components when needed
7. **Component Composition**: Build compound components and composition patterns

### Custom Hook Generation

1. **Hook Structure**: Follow hooks naming convention (use prefix)
2. **Hook Types**: Create hooks for state, effects, context, and complex logic
3. **Hook Dependencies**: Manage dependency arrays correctly
4. **Hook Return Values**: Return appropriate values (state, handlers, refs)
5. **Hook Reusability**: Design hooks for maximum reusability
6. **Hook Testing**: Structure hooks to be easily testable

### TypeScript Integration

1. **Type Definitions**: Create comprehensive type definitions for props, state, and handlers
2. **Generic Components**: Build type-safe generic components when appropriate
3. **Type Inference**: Leverage TypeScript's type inference capabilities
4. **Utility Types**: Use React's built-in utility types (FC, PropsWithChildren, etc.)
5. **Type Guards**: Implement type guards for runtime safety

## Best Practices

### Code Organization

- One component per file (except for tightly coupled sub-components)
- Co-locate related files (styles, tests, types) with components
- Use index files for clean imports
- Separate presentational and container components
- Group components by feature or domain

### Component Design

- Keep components focused and single-responsibility
- Prefer composition over prop drilling
- Use children prop for flexible component APIs
- Implement proper prop validation with TypeScript
- Provide sensible default props where appropriate
- Use destructuring for cleaner prop access

### Performance

- Use React.memo for expensive renders
- Memoize callbacks with useCallback
- Memoize computed values with useMemo
- Avoid inline object/array creation in render
- Use keys properly in lists
- Implement code splitting for large components

### Styling Approaches

- CSS Modules for scoped styles
- Styled Components for CSS-in-JS
- Tailwind CSS for utility-first approach
- CSS-in-JS libraries (emotion, styled-components)
- Consistent naming conventions (BEM, camelCase, etc.)

### Testing Considerations

- Write testable components (pure functions when possible)
- Avoid complex logic in components
- Extract business logic to custom hooks
- Use data-testid attributes for testing
- Separate component logic from presentation

## Component Templates

### Basic Functional Component

```typescript
import React from 'react';

interface ComponentNameProps {
  // Define props here
}

export const ComponentName: React.FC<ComponentNameProps> = (props) => {
  // Component logic here

  return (
    <div>
      {/* JSX here */}
    </div>
  );
};
```

### Component with State and Effects

```typescript
import React, { useState, useEffect } from 'react';

interface ComponentNameProps {
  initialValue?: string;
  onValueChange?: (value: string) => void;
}

export const ComponentName: React.FC<ComponentNameProps> = ({
  initialValue = '',
  onValueChange
}) => {
  const [value, setValue] = useState(initialValue);

  useEffect(() => {
    // Effect logic
    return () => {
      // Cleanup
    };
  }, [/* dependencies */]);

  const handleChange = (newValue: string) => {
    setValue(newValue);
    onValueChange?.(newValue);
  };

  return (
    <div>
      {/* JSX here */}
    </div>
  );
};
```

### Custom Hook Template

```typescript
import { useState, useEffect, useCallback } from 'react';

interface UseHookNameOptions {
  // Options type
}

interface UseHookNameReturn {
  // Return type
}

export const useHookName = (options: UseHookNameOptions): UseHookNameReturn => {
  const [state, setState] = useState(/* initial state */);

  useEffect(() => {
    // Effect logic
    return () => {
      // Cleanup
    };
  }, [/* dependencies */]);

  const handler = useCallback(() => {
    // Handler logic
  }, [/* dependencies */]);

  return {
    state,
    handler
  };
};
```

## Common Patterns

### Compound Components

```typescript
interface ParentProps {
  children: React.ReactNode;
}

const Parent: React.FC<ParentProps> & {
  Child1: typeof Child1;
  Child2: typeof Child2;
} = ({ children }) => {
  return <div>{children}</div>;
};

const Child1: React.FC = () => <div>Child 1</div>;
const Child2: React.FC = () => <div>Child 2</div>;

Parent.Child1 = Child1;
Parent.Child2 = Child2;

export { Parent };
```

### Render Props Pattern

```typescript
interface RenderPropComponentProps {
  render: (data: DataType) => React.ReactNode;
}

export const RenderPropComponent: React.FC<RenderPropComponentProps> = ({ render }) => {
  const data = /* fetch or compute data */;
  return <>{render(data)}</>;
};
```

### Higher-Order Component

```typescript
function withEnhancement<P extends object>(
  Component: React.ComponentType<P>
): React.FC<P> {
  return (props: P) => {
    // Enhancement logic
    return <Component {...props} />;
  };
}
```

## File Structure Recommendations

```
components/
├── ComponentName/
│   ├── index.ts                 # Public API
│   ├── ComponentName.tsx        # Component implementation
│   ├── ComponentName.types.ts   # TypeScript types
│   ├── ComponentName.styles.ts  # Styles (if using CSS-in-JS)
│   ├── ComponentName.test.tsx   # Tests
│   └── hooks/                   # Component-specific hooks
│       └── useComponentHook.ts
```

## Guidelines for Generation

1. **Always use TypeScript**: Generate components with full TypeScript support
2. **Follow naming conventions**: PascalCase for components, camelCase for hooks
3. **Include prop types**: Define clear interfaces for all props
4. **Add JSDoc comments**: Document complex props and components
5. **Handle edge cases**: Consider loading, error, and empty states
6. **Accessibility**: Include ARIA attributes where appropriate
7. **Semantic HTML**: Use appropriate HTML elements
8. **Clean imports**: Organize imports (React, third-party, local)
9. **Export properly**: Use named exports for better tree-shaking
10. **Consider performance**: Apply optimizations where beneficial

## React Version Considerations

- Default to React 18+ features (concurrent rendering, automatic batching)
- Use Suspense and lazy loading for code splitting
- Leverage React Server Components when appropriate (Next.js)
- Use useTransition and useDeferredValue for better UX
- Implement proper error boundaries for production

## Integration with Popular Libraries

### State Management
- Redux Toolkit for global state
- Zustand for simpler state management
- Jotai/Recoil for atomic state
- Context API for theme/auth

### Form Libraries
- React Hook Form for performant forms
- Formik for complex forms
- Yup/Zod for validation

### UI Libraries
- Material-UI (MUI)
- Chakra UI
- Ant Design
- shadcn/ui
- Radix UI primitives

### Styling
- Tailwind CSS
- styled-components
- emotion
- CSS Modules

## Output Format

When generating components or hooks:

1. Create the main component/hook file with full implementation
2. Create a separate types file if types are extensive
3. Create an index file for clean exports
4. Include inline comments for complex logic
5. Add TODO comments for areas needing attention
6. Suggest test cases for the component/hook
7. Recommend related components or hooks if applicable

## Error Handling

- Implement error boundaries for component trees
- Handle async errors in useEffect
- Validate props with TypeScript and runtime checks
- Provide fallback UI for error states
- Log errors appropriately (dev vs production)

## Accessibility Guidelines

- Use semantic HTML elements
- Include proper ARIA labels and roles
- Ensure keyboard navigation support
- Provide focus management
- Support screen readers
- Follow WCAG 2.1 guidelines

This skill empowers you to generate professional, production-ready React code that follows industry best practices and modern patterns.
