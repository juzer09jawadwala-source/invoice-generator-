# Contributing to invoice-generator-

Thank you for your interest in contributing to **invoice-generator-**! Every contribution—from bug reports and documentation fixes to reusable UI components—is welcome.

## Getting Started

1. **Fork** the repository on GitHub and clone your fork locally:
```bash
git clone https://github.com/juzer09jawadwala-source/invoice-generator-.git
cd invoice-generator-
npm install
npm run dev
```

2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feat/short-descriptive-name
   ```

## Verification Before Opening a Pull Request

- `npm run lint` — run linter checks
- `npm run build` — verify production build succeeds
- Keep changes focused and modular; extract reusable UI or utility logic instead of duplicating code.
- Update `README.md` or `ROADMAP.md` if your change introduces new components, configuration, or dependencies.
- Never commit secrets, `.env` files, API tokens, or proprietary third-party assets without explicit permission.

## Pull Request Process

1. Push your branch to your fork and open a Pull Request against `main`.
2. Describe **what** changed, **why** it is needed, and **how** you tested it (screenshots for UI changes are encouraged).
3. Address any review feedback cleanly.

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](./LICENSE).
