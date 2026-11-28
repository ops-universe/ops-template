# Website starter

React + Vite, no browser secrets. Run `npm install` to generate the website lockfile, then `npm run build`. Once committed, use `npm ci` for reproducible installs. Set VITE_BASE_PATH to `/repo-name/` for project Pages or `/` for custom domains. This is a single-page starter, not the final SEO/prerendered design system. The CI website job requires a successful build; reproducibility remains pending until a lockfile is committed.


The website imports shared ops-ui components and palette registry at immutable Git commit 734f6485affea44e962a64d06fd7571ba48d43d7. Set `.ops/project.json` palette to a registered project ID. npm installation requires access to the public GitHub repository. The npm-generated website lockfile is committed; CI uses npm ci and an audit gate. No npm publication required.

Dependency security: CI fails on high or critical npm audit findings. This is a dependency advisory check, not a full security certification.

Canonical products use the shared `@ops-universe/ui/brand` renderer for theme-aware logo variants, pinned to the same immutable UI revision as the product palettes. Non-catalog starter identity retains its text-only hero. No runtime network requests for brand assets.
