# Momken React SDK

**React, Next.js, React Router, and TanStack Router bindings for Momken Platform.**

Momken React SDK is the client integration layer for embedding Momken authentication, account management, multi-tenancy, notifications, agents, API identity, and webhooks into React applications.

This repository is derived from [Wacht React SDK](https://github.com/wacht-platform/react-sdk). The upstream SDK package names remain intact during the compatibility phase; migration to Momken package names will be coordinated with the Console and Frontend API.

## Packages

The upstream workspace includes shared types, a React component and hook core, and adapters for Next.js, React Router, and TanStack Router. Keep package boundaries and framework adapters intact during the Momken migration.

## Development

```bash
pnpm install
pnpm build
```

## Attribution and license

Derived from **Wacht React SDK**. Preserve upstream notices and identify Momken modifications.

Licensed under **Apache License 2.0**. See [LICENSE.md](./LICENSE.md).
