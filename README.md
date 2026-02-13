# React TypeScript Template Frontend

Production-ready React + TypeScript starter with strictest possible configuration, Vite, and 2026 best practices.

## Tech Stack

core[4]{package,version,purpose}:
  React,^19.2.3,UI library with latest features
  TypeScript,~5.9.3,Type-safe development
  Vite,^7.3.1,Lightning-fast build tool
  pnpm,10.11.0,Efficient package manager

tooling[3]{tool,version,role}:
  Biome,^2.3.12,Linting & formatting
  Turbo,^2.7.6,Build orchestration
  @vitejs/plugin-react,^5.1.2,React Fast Refresh

## Features

- **Ultra-Strict TypeScript** - Maximum type safety with all strict flags enabled
- **Modern React 19** - Latest React features and concurrent rendering
- **Biome Toolchain** - Fast, comprehensive linting and formatting (replaces ESLint + Prettier)
- **Turbo Monorepo Ready** - Optimized caching for multi-package workflows
- **Zero Config** - Works out of the box with sensible defaults
- **Performance First** - Optimized bundle size and runtime performance

## TypeScript Configuration

strictFlags[7]:
  strict,noUnusedLocals,noUnusedParameters,erasableSyntaxOnly,noFallthroughCasesInSwitch,noUncheckedSideEffectImports,noUncheckedIndexedAccess

compiler[5]{option,value}:
  target,ES2022
  module,ESNext
  moduleResolution,bundler
  jsx,react-jsx
  verbatimModuleSyntax,true

## Biome Rules

enabled[8]{category,rules}:
  complexity,15 cognitive limit + no forEach/void + use flatMap/optional chain
  correctness,no undefined vars + exhaustive deps + hooks at top
  performance,no barrel files + no namespace imports + no accumulating spread
  security,no dangerouslySetInnerHTML + no global eval
  style,no default export + use const + named conventions + PascalCase types
  suspicious,no explicit any + no console (except warn/error) + triple equals
  a11y,ARIA props + valid autocomplete + no static element interactions
  nursery,explicit types + sorted classes

## Getting Started

```bash
# Install dependencies
pnpm install

# Start dev server (with verification)
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview
```

## Scripts

commands[6]{script,action}:
  dev,Run type check + lint + dev server
  build,TypeScript build + Vite production bundle
  preview,Serve production build locally
  typecheck,Run TypeScript compiler without emit
  lint,Check code with Biome
  lint:fix,Auto-fix linting issues
  verify,Run build + typecheck + lint via Turbo

## Project Structure

```
react-typescript-template-frontend/
├── src/
│   ├── App.tsx           # Root component
│   └── main.tsx          # Application entry point
├── biome.json            # Biome configuration (linting + formatting)
├── tsconfig.json         # TypeScript project references
├── tsconfig.app.json     # App-specific TS config
├── tsconfig.node.json    # Node/build TS config
├── turbo.json            # Turbo build configuration
├── vite.config.ts        # Vite bundler config
└── package.json          # Dependencies and scripts
```

## Biome Configuration Highlights

formatting[3]{setting,value}:
  indentStyle,space
  indentWidth,2
  lineWidth,120

javascript[3]{setting,value}:
  quoteStyle,double
  semicolons,always
  trailingCommas,es5

## Development Guidelines

### Code Style
- Use functional components with hooks (no class components)
- Leverage TypeScript's type inference (avoid unnecessary annotations)
- Follow Biome's naming conventions (camelCase for vars/funcs, PascalCase for types)
- No default exports (improves refactoring and tree-shaking)

### Type Safety
- Enable `noUncheckedIndexedAccess` for safe array/object access
- Use `ReactNode` for component return types
- Null-check DOM elements before use
- Leverage discriminated unions for complex state

### Performance
- Avoid barrel file imports (use direct imports)
- No namespace imports (breaks tree-shaking)
- Use React 19's automatic batching
- Lazy load routes and heavy components

## Turbo Build Caching

cacheInputs[3]{task,tracked}:
  build,src/** + tsconfig files
  typecheck,src/** + tsconfig files
  lint,src/** + biome.json

outputs[1]{task,generated}:
  build,dist/**

## Browser Support

Targets ES2022+ with modern browser features. Minimum browser versions:

browsers[5]{name,version}:
  Chrome,≥90
  Firefox,≥88
  Safari,≥14
  Edge,≥90
  Opera,≥76

## License

MIT

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Customization

### Adding Routing
```bash
pnpm add @tanstack/react-router
```

### Adding State Management
```bash
pnpm add zustand  # or jotai, valtio
```

### Adding UI Library
```bash
pnpm add @radix-ui/react-* class-variance-authority
```

### Adding Form Handling
```bash
pnpm add react-hook-form zod
```

## Resources

- [React 19 Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [Vite Guide](https://vite.dev/guide)
- [Biome Documentation](https://biomejs.dev)
- [Turbo Documentation](https://turbo.build/repo/docs)

---

**Built with ❤️ using modern web technologies**
