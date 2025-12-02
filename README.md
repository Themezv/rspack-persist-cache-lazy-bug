# Repository for reproducing cache problems with Rspack

## Setup

```bash
pnpm install
```

## Steps for reproducing the problem

1. Run the dev server in the app

```bash
cd apps/app && pnpm run dev
```

2. Open the app in the browser at <http://localhost:8080> (it's required to compile lazy import of Page1 component)
3. Stop the dev server (Ctrl+C)
4. Run the dev server again and check the console

```bash
cd apps/app && pnpm run dev
```

## Current behavior

Second build (with persistent cache) failed with warning

```
WARNING in ./src/page1/Page1.tsx 7:34-44
  ⚠ ESModulesLinkingWarning: export 'ComponentA' (imported as 'ComponentA') was not found in '@workspace/modules/src/moduleA' (possible exports: someFunction)
   ╭─[7:34]
 5 │         children: [
 6 │             "Page1 ",
 7 │             /*#__PURE__*/ _jsxDEV(ComponentA, {}, void 0, false, {
   ·                                   ──────────
 8 │                 fileName: "<path-to-your-project>/cache-problems-rspack/apps/app/src/page1/Page1.tsx",
 9 │                 lineNumber: 7,
   ╰────


Rspack compiled with 1 warning in 24 ms
```

Also application is not working correctly. `Uncaught runtime errors`

## Expected behavior

Second build (with persistent cache) should succeed without warnings.
Application should work without errors.
