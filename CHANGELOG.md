# react-hook-action

## 1.0.2

### Patch Changes

- 4e35e94: Fix type declarations export for CommonJS resolution by including `.d.cts` files and referencing them under the `require` export condition.
- 7e0b4c9: Destructure `options` in `useAction` to satisfy `react-hooks/exhaustive-deps` and enable `eslint-plugin-react` and `eslint-plugin-react-hooks` checks.

## 1.0.1

### Patch Changes

- 975fb73: Fixed an issue where the `dist` directory was missing from the published package by adding `pnpm build` to the `prepublishOnly` script.

## 1.0.0

### Major Changes

- 15e06a8: This is the first major release.
