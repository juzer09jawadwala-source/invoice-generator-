# Development Roadmap — invoice-generator-

This roadmap outlines the planned milestones for **invoice-generator-** (Vite + React Application).

## Phase 1: Open-Source Readiness (Completed / In Progress)
- [x] Add [MIT License](./LICENSE) for original project code
- [x] Add [CONTRIBUTING.md](./CONTRIBUTING.md) contributor workflow
- [x] Document local installation steps and component usage in [README.md](./README.md)

## Phase 2: Modularity & Component Extraction
- [ ] Extract core UI primitives (`src/components/AppShell.tsx`, `src/components/ClientsView.tsx`, `src/components/Dashboard.tsx`) into documented standalone examples
- [ ] Add unit and visual regression tests for interactive components
- [ ] Standardize environment variable documentation (`.env.example`) where external services are used

## Phase 3: Quality, Accessibility & Performance
- [ ] Audit keyboard navigation, ARIA labels, and color contrast across interactive views
- [ ] Optimize media/asset loading and bundle size budgets
- [ ] Add GitHub Actions CI workflow for linting and production build verification

## Phase 4: Community & Releases
- [ ] Tag semantic version releases (`v1.0.0`) with changelogs
- [ ] Curate `good first issue` labels for external contributors

---

Have a suggestion? Open an issue or check [CONTRIBUTING.md](./CONTRIBUTING.md) to propose a milestone.
