# Development Guidelines & Best Practices

## Core Principles

Follow these fundamental principles for all code development:

- **Clean Code**: Write code that is readable, maintainable, and self-documenting
- **Security First**: Implement security measures from the ground up, not as an afterthought
- **Performance Oriented**: Optimize for efficiency without sacrificing readability
- **Standards Compliance**: Use official documentation and established community standards

## Official Documentation Sources

### Python

- **Primary Documentation**: https://docs.python.org/
- **Coding Standards**: https://peps.python.org/ (especially PEP 8)
- **Package Repository**: https://pypi.org/
- **Django Framework**: https://docs.djangoproject.com/
- **Flask Framework**: https://flask.palletsprojects.com/
- **FastAPI Framework**: https://fastapi.tiangolo.com/
- **Best Practices**: https://realpython.com/ | https://docs.python-guide.org/

### React

- **Official Documentation**: https://react.dev/
- **JavaScript Standards**: https://developer.mozilla.org/
- **Coding Standards**: https://github.com/airbnb/javascript
- **TypeScript Integration**: https://react-typescript-cheatsheet.netlify.app/

### Java

- **Official Documentation**: https://docs.oracle.com/javase/
- **Open Source Reference**: https://openjdk.org/
- **Spring Framework**: https://spring.io/guides
- **Build Tools**: https://maven.apache.org/ | https://gradle.org/
- **Coding Standards**: https://google.github.io/styleguide/javaguide.html
- **Oracle Conventions**: https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html

### General Resources

- **Web Standards**: https://developer.mozilla.org/
- **Industry Insights**: https://survey.stackoverflow.co/
- **Open Source Examples**: https://github.com/

# Project Instructions

## Key Documentation

- **PRD.md**: Contains all product requirements and specifications
- **Always reference PRD.md** when implementing new features
- Follow the technical specifications outlined in PRD.md section 4

## Implementation Guidelines

- Check PRD.md for acceptance criteria before marking tasks complete
- Ensure all API endpoints match PRD.md specifications
- Follow the security requirements defined in PRD.md

## Clean Code Guidelines

### Naming Conventions

- Use descriptive, pronounceable names
- Avoid abbreviations and mental mapping
- Use searchable names for important concepts
- Follow language-specific conventions (camelCase, snake_case, etc.)

### Functions and Methods

- Keep functions small and focused (single responsibility)
- Limit parameters (ideally 3 or fewer)
- Use pure functions when possible
- Return meaningful values or throw exceptions

### Code Organization

- Organize code by feature, not by type
- Use consistent indentation and formatting
- Group related functionality together
- Minimize dependencies between modules

### Comments and Documentation

- Write self-documenting code that reduces need for comments
- Comment the "why," not the "what"
- Keep comments up-to-date with code changes
- Use docstrings/JSDoc for API documentation

## Security Best Practices

### Input Validation

- Validate all user inputs on both client and server side
- Use parameterized queries to prevent SQL injection
- Sanitize data before processing or storage
- Implement proper data type checking

### Authentication & Authorization

- Use strong password policies and multi-factor authentication
- Implement proper session management
- Follow principle of least privilege
- Use established authentication libraries/frameworks

### Data Protection

- Encrypt sensitive data at rest and in transit
- Use HTTPS for all communications
- Implement proper error handling without information leakage
- Regular security audits and dependency updates

### Framework-Specific Security

#### Python/Django

- Use Django's built-in security features
- Enable CSRF protection
- Use Django ORM to prevent SQL injection
- Implement proper user authentication

#### React

- Sanitize user inputs to prevent XSS
- Use HTTPS and secure cookies
- Implement Content Security Policy (CSP)
- Validate data on both client and server

#### Java/Spring

- Use Spring Security for authentication/authorization
- Implement input validation and sanitization
- Use prepared statements for database queries
- Enable HTTPS and secure headers

## Performance Guidelines

### General Optimization

- Profile before optimizing
- Focus on algorithmic improvements first
- Minimize I/O operations
- Use appropriate data structures for the task

### Python Performance

- Use list comprehensions and generator expressions
- Leverage built-in functions and libraries (NumPy, Pandas)
- Consider asyncio for I/O-bound operations
- Use caching mechanisms (lru_cache, Redis)

### React Performance

- Use React.memo for component memoization
- Implement code splitting and lazy loading
- Optimize bundle size with tree shaking and Tailwind purging
- Use useCallback and useMemo hooks appropriately
- Minimize re-renders with proper state management
- Configure Tailwind JIT mode and purge unused styles
- Use component classes instead of long utility strings

### Java Performance

- Use appropriate collections (ArrayList vs LinkedList)
- Implement proper memory management
- Use StringBuilder for string concatenation
- Consider parallel processing with streams
- Optimize database queries and use connection pooling

## Code Review Checklist

### Functionality

- [ ] Code meets requirements and specifications
- [ ] Edge cases are handled appropriately
- [ ] Error handling is implemented properly
- [ ] Unit tests are included and passing

### Quality

- [ ] Code follows established style guidelines
- [ ] Functions are single-purpose and appropriately sized
- [ ] Variable names are descriptive and meaningful
- [ ] Code is DRY (Don't Repeat Yourself)

### Security

- [ ] Input validation is implemented
- [ ] Sensitive data is properly protected
- [ ] Authentication and authorization are correct
- [ ] Dependencies are up-to-date and secure

### Performance

- [ ] No obvious performance bottlenecks
- [ ] Appropriate algorithms and data structures used
- [ ] Database queries are optimized
- [ ] Memory usage is reasonable
- [ ] Tailwind classes are optimized (component classes vs utilities)
- [ ] Bundle size is monitored and controlled

## Directory Structure & Project Scaffolding

### Python Project Structure (Clean Architecture)

```
project_name/
├── README.md
├── requirements.txt
├── requirements-dev.txt
├── setup.py
├── .env.example
├── .gitignore
├── .pre-commit-config.yaml
├── pytest.ini
├── mypy.ini
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── cd.yml
├── docs/
│   ├── api/
│   ├── architecture/
│   └── user_guide/
├── scripts/
│   ├── setup.sh
│   ├── test.sh
│   └── deploy.sh
├── src/
│   └── project_name/
│       ├── __init__.py
│       ├── main.py
│       ├── config/
│       │   ├── __init__.py
│       │   ├── settings.py
│       │   └── database.py
│       ├── domain/
│       │   ├── __init__.py
│       │   ├── entities/
│       │   │   ├── __init__.py
│       │   │   ├── user.py
│       │   │   └── product.py
│       │   ├── repositories/
│       │   │   ├── __init__.py
│       │   │   ├── base.py
│       │   │   ├── user_repository.py
│       │   │   └── product_repository.py
│       │   ├── services/
│       │   │   ├── __init__.py
│       │   │   ├── user_service.py
│       │   │   └── product_service.py
│       │   └── exceptions/
│       │       ├── __init__.py
│       │       └── custom_exceptions.py
│       ├── application/
│       │   ├── __init__.py
│       │   ├── use_cases/
│       │   │   ├── __init__.py
│       │   │   ├── user_use_cases.py
│       │   │   └── product_use_cases.py
│       │   ├── dto/
│       │   │   ├── __init__.py
│       │   │   ├── user_dto.py
│       │   │   └── product_dto.py
│       │   └── interfaces/
│       │       ├── __init__.py
│       │       └── repositories.py
│       ├── infrastructure/
│       │   ├── __init__.py
│       │   ├── database/
│       │   │   ├── __init__.py
│       │   │   ├── models/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── user_model.py
│       │   │   │   └── product_model.py
│       │   │   ├── repositories/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── user_repository_impl.py
│       │   │   │   └── product_repository_impl.py
│       │   │   └── migrations/
│       │   ├── external_services/
│       │   │   ├── __init__.py
│       │   │   ├── email_service.py
│       │   │   └── payment_service.py
│       │   └── security/
│       │       ├── __init__.py
│       │       ├── authentication.py
│       │       └── authorization.py
│       ├── presentation/
│       │   ├── __init__.py
│       │   ├── api/
│       │   │   ├── __init__.py
│       │   │   ├── v1/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── endpoints/
│       │   │   │   │   ├── __init__.py
│       │   │   │   │   ├── users.py
│       │   │   │   │   └── products.py
│       │   │   │   ├── dependencies.py
│       │   │   │   └── middleware.py
│       │   │   └── schemas/
│       │   │       ├── __init__.py
│       │   │       ├── user_schemas.py
│       │   │       └── product_schemas.py
│       │   ├── cli/
│       │   │   ├── __init__.py
│       │   │   └── commands.py
│       │   └── web/
│       │       ├── __init__.py
│       │       ├── static/
│       │       └── templates/
│       └── shared/
│           ├── __init__.py
│           ├── utils/
│           │   ├── __init__.py
│           │   ├── helpers.py
│           │   ├── validators.py
│           │   └── formatters.py
│           ├── constants/
│           │   ├── __init__.py
│           │   └── app_constants.py
│           └── types/
│               ├── __init__.py
│               └── custom_types.py
├── tests/
│   ├── __init__.py
│   ├── conftest.py
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── presentation/
│   ├── integration/
│   │   ├── __init__.py
│   │   ├── test_database.py
│   │   └── test_api.py
│   ├── e2e/
│   │   ├── __init__.py
│   │   └── test_user_journey.py
│   └── fixtures/
│       ├── __init__.py
│       └── sample_data.py
└── docker/
    ├── Dockerfile
    ├── docker-compose.yml
    ├── docker-compose.dev.yml
    └── nginx.conf
```

### React Project Structure (Feature-Based + Atomic Design)

```
react-app/
├── README.md
├── package.json
├── package-lock.json
├── .env
├── .env.local
├── .gitignore
├── .eslintrc.js
├── .prettierrc
├── tsconfig.json
├── jest.config.js
├── cypress.json
├── tailwind.config.js
├── postcss.config.js
├── public/
│   ├── index.html
│   ├── favicon.ico
│   ├── manifest.json
│   ├── robots.txt
│   └── assets/
│       ├── images/
│       ├── icons/
│       └── fonts/
├── src/
│   ├── index.tsx
│   ├── App.tsx
│   ├── App.test.tsx
│   ├── App.css
│   ├── index.css
│   ├── setupTests.ts
│   ├── react-app-env.d.ts
│   ├── components/
│   │   ├── ui/
│   │   │   ├── atoms/
│   │   │   │   ├── Button/
│   │   │   │   │   ├── index.ts
│   │   │   │   │   ├── Button.tsx
│   │   │   │   │   ├── Button.test.tsx
│   │   │   │   │   └── Button.stories.tsx
│   │   │   │   ├── Input/
│   │   │   │   ├── Label/
│   │   │   │   ├── Icon/
│   │   │   │   └── index.ts
│   │   │   ├── molecules/
│   │   │   │   ├── FormField/
│   │   │   │   ├── SearchBox/
│   │   │   │   ├── Card/
│   │   │   │   ├── Modal/
│   │   │   │   └── index.ts
│   │   │   ├── organisms/
│   │   │   │   ├── Header/
│   │   │   │   ├── Sidebar/
│   │   │   │   ├── Footer/
│   │   │   │   ├── Navigation/
│   │   │   │   └── index.ts
│   │   │   └── index.ts
│   │   ├── layout/
│   │   │   ├── MainLayout/
│   │   │   ├── AuthLayout/
│   │   │   ├── DashboardLayout/
│   │   │   └── index.ts
│   │   └── common/
│   │       ├── ErrorBoundary/
│   │       ├── LoadingSpinner/
│   │       ├── ProtectedRoute/
│   │       └── index.ts
│   ├── features/
│   │   ├── authentication/
│   │   │   ├── components/
│   │   │   │   ├── LoginForm/
│   │   │   │   ├── SignupForm/
│   │   │   │   ├── ForgotPassword/
│   │   │   │   └── index.ts
│   │   │   ├── hooks/
│   │   │   │   ├── useAuth.ts
│   │   │   │   ├── useLogin.ts
│   │   │   │   └── index.ts
│   │   │   ├── services/
│   │   │   │   ├── authApi.ts
│   │   │   │   └── index.ts
│   │   │   ├── store/
│   │   │   │   ├── authSlice.ts
│   │   │   │   └── index.ts
│   │   │   ├── types/
│   │   │   │   ├── auth.types.ts
│   │   │   │   └── index.ts
│   │   │   └── utils/
│   │   │       ├── validation.ts
│   │   │       └── index.ts
│   │   ├── dashboard/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   ├── types/
│   │   │   └── utils/
│   │   ├── user-management/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   ├── types/
│   │   │   └── utils/
│   │   └── index.ts
│   ├── pages/
│   │   ├── HomePage/
│   │   │   ├── index.ts
│   │   │   ├── HomePage.tsx
│   │   │   └── HomePage.test.tsx
│   │   ├── LoginPage/
│   │   ├── DashboardPage/
│   │   ├── NotFoundPage/
│   │   └── index.ts
│   ├── hooks/
│   │   ├── useApi.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useDebounce.ts
│   │   ├── usePagination.ts
│   │   └── index.ts
│   ├── services/
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   ├── endpoints.ts
│   │   │   ├── interceptors.ts
│   │   │   └── index.ts
│   │   ├── storage/
│   │   │   ├── localStorage.ts
│   │   │   ├── sessionStorage.ts
│   │   │   └── index.ts
│   │   └── external/
│   │       ├── analytics.ts
│   │       └── index.ts
│   ├── store/
│   │   ├── index.ts
│   │   ├── rootReducer.ts
│   │   ├── middleware.ts
│   │   └── slices/
│   │       ├── appSlice.ts
│   │       └── index.ts
│   ├── utils/
│   │   ├── constants/
│   │   │   ├── api.ts
│   │   │   ├── routes.ts
│   │   │   ├── app.ts
│   │   │   └── index.ts
│   │   ├── helpers/
│   │   │   ├── format.ts
│   │   │   ├── validation.ts
│   │   │   ├── date.ts
│   │   │   └── index.ts
│   │   ├── types/
│   │   │   ├── global.types.ts
│   │   │   ├── api.types.ts
│   │   │   └── index.ts
│   │   └── test/
│   │       ├── test-utils.tsx
│   │       ├── mocks.ts
│   │       └── index.ts
│   ├── styles/
│   │   ├── globals.css
│   │   ├── tailwind.css
│   │   ├── components.css
│   │   └── utilities.css
│   └── assets/
│       ├── images/
│       ├── icons/
│       └── fonts/
├── tests/
│   ├── e2e/
│   │   ├── cypress/
│   │   │   ├── fixtures/
│   │   │   ├── integration/
│   │   │   ├── plugins/
│   │   │   └── support/
│   │   └── playwright/
│   └── __mocks__/
├── docs/
│   ├── components/
│   ├── features/
│   └── deployment/
├── .storybook/
│   ├── main.js
│   ├── preview.js
│   └── manager.js
└── build/
```

### Directory Structure Guidelines

#### Python Best Practices

- **Domain Layer**: Core business logic, entities, and business rules
- **Application Layer**: Use cases and application-specific business rules
- **Infrastructure Layer**: External concerns (database, APIs, file system)
- **Presentation Layer**: User interface logic (API endpoints, CLI, web)
- **Shared**: Common utilities and constants used across layers
- **Tests**: Mirror source structure with unit, integration, and e2e tests

#### React Best Practices

- **Feature-Based Organization**: Group related functionality together
- **Atomic Design**: Organize UI components by complexity (atoms → molecules → organisms)
- **Separation of Concerns**: Separate components, hooks, services, and state management
- **Co-location**: Keep related files close to where they're used
- **Index Files**: Use barrel exports for clean imports

#### Common Principles for Both

- **Single Responsibility**: Each folder/file has one clear purpose
- **Dependency Direction**: Inner layers don't depend on outer layers
- **Testability**: Structure supports easy testing at all levels
- **Scalability**: Structure grows naturally as project expands

## Lightweight Tailwind CSS Setup for React

### Installation and Configuration

#### Package Installation

```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

#### Tailwind Configuration (tailwind.config.js)

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./src/**/*.{js,jsx,ts,tsx}", "./public/index.html"],
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#eff6ff",
          500: "#3b82f6",
          900: "#1e3a8a",
        },
      },
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
      },
      spacing: {
        18: "4.5rem",
        88: "22rem",
      },
    },
  },
  plugins: [require("@tailwindcss/forms"), require("@tailwindcss/typography")],
  // Enable JIT mode for smaller bundle sizes
  mode: "jit",
  // Purge unused styles in production
  purge: {
    enabled: process.env.NODE_ENV === "production",
    content: ["./src/**/*.{js,jsx,ts,tsx}"],
    options: {
      safelist: ["bg-red-500", "text-green-600"], // Keep specific classes
    },
  },
};
```

#### PostCSS Configuration (postcss.config.js)

```javascript
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

#### Base Styles (src/styles/tailwind.css)

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom component classes */
@layer components {
  .btn-primary {
    @apply bg-primary-500 hover:bg-primary-600 text-white font-medium py-2 px-4 rounded-lg transition-colors duration-200;
  }

  .card {
    @apply bg-white rounded-lg shadow-md border border-gray-200 p-6;
  }

  .form-input {
    @apply w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-primary-500 focus:border-transparent;
  }
}

/* Custom utilities */
@layer utilities {
  .text-balance {
    text-wrap: balance;
  }

  .scrollbar-hide {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }

  .scrollbar-hide::-webkit-scrollbar {
    display: none;
  }
}
```

### Lightweight Tailwind Best Practices

#### 1. Component-First Approach

```tsx
// ✅ Good: Extract repeated patterns into component classes
const Button = ({ variant = "primary", children, ...props }) => {
  const baseClasses =
    "font-medium py-2 px-4 rounded-lg transition-colors duration-200";
  const variantClasses = {
    primary: "bg-primary-500 hover:bg-primary-600 text-white",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-800",
    outline: "border-2 border-primary-500 text-primary-500 hover:bg-primary-50",
  };

  return (
    <button className={`${baseClasses} ${variantClasses[variant]}`} {...props}>
      {children}
    </button>
  );
};

// ❌ Avoid: Long className strings everywhere
<button className="bg-blue-500 hover:bg-blue-600 text-white font-medium py-2 px-4 rounded-lg transition-colors duration-200">
  Click me
</button>;
```

#### 2. Use Tailwind's @apply Directive for Complex Components

```css
/* ✅ Good: Complex components in CSS */
.data-table {
  @apply w-full border-collapse bg-white shadow-sm rounded-lg overflow-hidden;
}

.data-table th {
  @apply bg-gray-50 px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider border-b border-gray-200;
}

.data-table td {
  @apply px-6 py-4 whitespace-nowrap text-sm text-gray-900 border-b border-gray-200;
}
```

#### 3. Optimize Bundle Size

```javascript
// tailwind.config.js - Production optimizations
module.exports = {
  // Only include colors you actually use
  theme: {
    colors: {
      transparent: "transparent",
      current: "currentColor",
      white: "#ffffff",
      black: "#000000",
      gray: {
        50: "#f9fafb",
        100: "#f3f4f6",
        200: "#e5e7eb",
        // ... only include needed shades
      },
      primary: {
        // Your brand colors only
      },
    },
    // Limit spacing scale
    spacing: {
      0: "0px",
      1: "0.25rem",
      2: "0.5rem",
      3: "0.75rem",
      4: "1rem",
      6: "1.5rem",
      8: "2rem",
      12: "3rem",
      16: "4rem",
      24: "6rem",
    },
  },

  // Disable unused utilities
  corePlugins: {
    float: false,
    clear: false,
    skew: false,
  },
};
```

#### 4. Performance Optimizations

**Dynamic Class Loading:**

```tsx
// ✅ Good: Use template literals for dynamic classes
const Alert = ({ type, children }) => {
  const alertClasses = {
    success: "bg-green-50 border-green-200 text-green-800",
    error: "bg-red-50 border-red-200 text-red-800",
    warning: "bg-yellow-50 border-yellow-200 text-yellow-800",
  };

  return (
    <div className={`p-4 rounded-md border ${alertClasses[type]}`}>
      {children}
    </div>
  );
};

// ❌ Avoid: Conditional classes that might be purged
const Alert = ({ type, children }) => (
  <div className={type === "success" ? "bg-green-50" : "bg-red-50"}>
    {children}
  </div>
);
```

**Class Composition Utility:**

```tsx
// Utility for conditional classes
import clsx from "clsx";

const Button = ({ variant, size, disabled, className, ...props }) => {
  return (
    <button
      className={clsx(
        // Base styles
        "font-medium rounded-lg transition-colors duration-200",

        // Variant styles
        {
          "bg-primary-500 hover:bg-primary-600 text-white":
            variant === "primary",
          "bg-gray-200 hover:bg-gray-300 text-gray-800":
            variant === "secondary",
        },

        // Size styles
        {
          "py-2 px-4 text-sm": size === "sm",
          "py-3 px-6 text-base": size === "md",
          "py-4 px-8 text-lg": size === "lg",
        },

        // State styles
        {
          "opacity-50 cursor-not-allowed": disabled,
        },

        // Custom classes
        className
      )}
      disabled={disabled}
      {...props}
    />
  );
};
```

#### 5. Responsive Design Patterns

```tsx
// ✅ Mobile-first responsive design
const ResponsiveGrid = () => (
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 p-4">
    <div className="col-span-1 lg:col-span-2">
      <h2 className="text-xl md:text-2xl lg:text-3xl font-bold mb-4">
        Responsive Heading
      </h2>
      <p className="text-sm md:text-base text-gray-600">
        Content that scales appropriately
      </p>
    </div>
  </div>
);
```

#### 6. Dark Mode Support

```css
/* Add to tailwind.config.js */
module.exports = {
  darkmode: "class",
    // or 'media'
    // ... rest of config
;
}
```

```tsx
// Dark mode component example
const Card = ({ children }) => (
  <div className="bg-white dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded-lg p-6">
    <h3 className="text-gray-900 dark:text-white text-lg font-medium">
      Card Title
    </h3>
    <p className="text-gray-600 dark:text-gray-300 mt-2">{children}</p>
  </div>
);
```

### Tailwind Development Workflow

#### 1. Design System Setup

- Define color palette in `tailwind.config.js`
- Create component classes for repeated patterns
- Establish spacing and typography scales
- Set up design tokens for consistency

#### 2. Component Development

- Start with Tailwind utilities for rapid prototyping
- Extract common patterns into component classes
- Use `@apply` for complex components
- Keep utility classes for one-off styling

#### 3. Production Optimization

- Enable JIT mode for faster builds
- Configure purging for smaller bundles
- Remove unused core plugins
- Audit bundle size regularly

#### 4. Maintenance

- Regularly update Tailwind for performance improvements
- Review and clean up unused component classes
- Monitor bundle size impact of new utilities
- Keep design system documentation updated

## Development Workflow

### Before Writing Code

1. Review requirements thoroughly
2. Check official documentation for best practices
3. Plan architecture and data flow
4. Consider security implications

### During Development

1. Write clean, readable code
2. Implement security measures from the start
3. Write tests alongside code
4. Profile performance-critical sections

### Before Deployment

1. Run comprehensive testing suite
2. Perform security audit
3. Optimize performance bottlenecks
4. Review code with team members

## Continuous Learning

- Regularly review official documentation updates
- Follow security advisories for used frameworks
- Stay updated with performance best practices
- Participate in code reviews and knowledge sharing

## Emergency Response

### Security Incidents

1. Immediately assess scope of breach
2. Implement containment measures
3. Update affected systems and dependencies
4. Document incident and lessons learned

### Performance Issues

1. Identify bottlenecks using profiling tools
2. Implement targeted optimizations
3. Monitor impact of changes
4. Document performance improvements

---

*Last Updated: 7/15/2025
*Review and update this document regularly to maintain relevance with evolving best practices.\*
