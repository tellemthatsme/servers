# CRUSH.md

Build/lint/test
- Install: pnpm install | npm install
- Build: pnpm build | npm run build
- Lint/format: pnpm lint | pnpm format
- Typecheck: pnpm typecheck
- Test: pnpm test | watch: pnpm test:watch
- Single test: pnpm vitest run **/*.test.* -t "name" | pnpm jest <file>.test.ts -t "name"

Code style
- Imports: ESM; builtin, external, internal, relative
- Style: Prettier; 2-space; semicolons; trailing commas
- Types: strict TS; avoid any; guards; explicit exports
- Naming: camelCase, PascalCase, UPPER_SNAKE; files kebab-case
- Errors/async: throw with cause; no swallowing; handle rejections
- Add .crush/ to .gitignore
