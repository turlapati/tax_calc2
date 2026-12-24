# Advanced Post-Tax Income Calculator

A React + TypeScript web application that calculates the gross pre-tax income required to achieve a desired post-tax income, considering federal, state, and local taxes across all US states.

## Features

- Calculate required gross income for multiple scenarios (up to 4)
- Compare different work/residence state combinations
- Federal income tax (2027, 2026, and 2025 brackets selectable)
- State income tax (all 50 states + DC)
- City and county income tax (NYC, Philadelphia, Maryland & Indiana counties, Portland Metro/Multnomah, Ohio/Michigan/Kentucky cities, etc.)
- FICA taxes (Social Security & Medicare)
- State Disability Insurance & Paid Family Leave (SDI/PFML)
- Pre-tax benefit deductions (401k, HSA, FSA, health insurance, etc.)
- Multiple filing statuses (Single, Married Filing Jointly, etc.)

## Quick Start

```bash
cd web
npm install
npm run dev
```

## Additional Features

- Visual comparison charts (stacked bar + pie)
- Export results (CSV/PDF)
- Share scenarios via URL
- Preset scenario templates
- Dark/light theme (dark by default)
- Keyboard shortcuts (Ctrl+Enter to calculate, Ctrl+N to add scenario)
- Currency input formatting

## Tech Stack

- **Framework**: React 19 + TypeScript
- **Build Tool**: Vite 7
- **Styling**: Tailwind CSS v4
- **Charts**: Recharts
- **Icons**: Lucide React
- **Validation**: Zod
- **Testing**: Vitest + Testing Library

## Development

```bash
cd web
npm install
npm run dev         # Start dev server
npm run build       # Build for production
npm run preview     # Preview production build
npm run test        # Run tests (watch mode)
npm run test:run    # Run tests (single run)
npm run lint        # Run ESLint
```

## Deployment

### Cloudflare Workers (Recommended)

The app deploys as a static SPA using Cloudflare Workers Static Assets.

#### Git-based deployment (Cloudflare Dashboard)

1. Push this repository to GitHub/GitLab
2. Go to [Cloudflare Workers & Pages](https://dash.cloudflare.com/)
3. Create a new Worker and connect your repository
4. Configure build settings:
   - **Root directory:** `web`
   - **Build command:** `npm run build`
   - **Deploy command:** `npx wrangler deploy`
5. Deploy

#### Manual deployment (Wrangler CLI)

```bash
cd web
npm install
npm run build
npx wrangler deploy
```

The `wrangler.toml` configures SPA routing (serves `index.html` for unmatched routes). Configure your custom subdomain in the **Cloudflare Dashboard** (*Workers & Pages → Settings → Domains & Routes → Custom Domain*) rather than committing domain names or credentials to the repository.

### Environment Variables (Optional)

| Variable | Description |
|----------|-------------|
| `VITE_TAX_DATA_URL` | Remote URL for fetching tax data (falls back to bundled data) |

## Project Structure

```
TaxCalc/
├── docs/
│   └── next-steps.md       # Deployment & tax-data maintenance roadmap
├── web/                    # React application
│   ├── src/
│   │   ├── components/     # UI components
│   │   ├── hooks/          # React hooks
│   │   ├── services/       # Business logic
│   │   ├── schemas/        # Zod validation schemas
│   │   ├── types/          # TypeScript types
│   │   └── data/           # Tax data JSON (2027, 2026 & 2025)
│   ├── _headers            # Cloudflare security headers
│   ├── _redirects          # SPA routing config
│   └── wrangler.toml       # Cloudflare config
├── product-requirements.md # Full PRD
└── README.md
```

## Tax Data

Tax brackets and rates default to the **2027** tax year (with **2026** and **2025** selectable on the main page). The data includes:

- Federal tax brackets for all filing statuses (2027 IRS Rev. Proc. 2026-35; 2026 IRS Rev. Proc. 2025-32; 2025)
- State income tax rates for all 50 states + DC
- City and county income tax rates (NYC, Philadelphia, Maryland & Indiana counties, Portland Metro/Multnomah, OH/MI/KY/MO/DE/AL localities)
- FICA rates and Social Security wage bases (2027: $192,300; 2026: $184,500)
- SDI/PFML employee payroll tax rates (CA, CO, CT, DE, HI, MA, MD [2027+], ME, MN, NJ, NY, OR, RI, WA)

### Updating Tax Data

1. Edit `web/src/data/tax-data-2027.json` (or add a new `tax-data-<year>.json` and register it in `web/src/services/taxDataService.ts`)
2. Run `npm run test:run`, rebuild, and deploy

### Remote Updates (Optional)

1. Host JSON files on a CDN / R2 bucket (e.g., `https://cdn.example.com/tax-data-2027.json`)
2. Set environment variable: `VITE_TAX_DATA_URL=https://cdn.example.com`
3. App will fetch, Zod-validate, and cache remote data with 24-hour expiry (falling back to bundled JSON on error)

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+Enter` / `Cmd+Enter` | Calculate all scenarios |
| `Ctrl+N` / `Cmd+N` | Add new scenario |

## Disclaimer

This calculator provides estimates based on simplified tax rules. It does not include all possible deductions, credits, or special circumstances. Consult a qualified tax professional for accurate tax advice.

## License

MIT
