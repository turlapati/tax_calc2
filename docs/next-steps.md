# Potential Next Steps & Roadmap

*Captured from the 2027 tax data update, subdomain deployment, and backend data architecture review (December 2026).*

---

## 1. Finish & Merge the `2027` Tax Year Release

### Completed on Branch `2027`
- Added verified 2027 dataset in [`web/src/data/tax-data-2027.json`](../web/src/data/tax-data-2027.json):
  - **Federal (2027):** IRS Rev. Proc. 2026-35 brackets for Single, Married Filing Jointly, Married Filing Separately, and Head of Household.
  - **FICA (2027):** SSA Social Security taxable wage base updated to **$192,300**.
  - **States (50 states + DC):** Enacted 2026/2027 changes including CO graduated brackets (Amendment 87), HI Act 24 (13% top rate), NY Ch. 59 reduced middle brackets, NC (3.49%), IN (2.90%), MS (3.75% over $10k), MT (HB 337), NE (LB 754 / Form 1040N-ES), SC (Act 110), GA (4.99% flat), ID, IA, KS, KY, LA, ME (9.15% surcharge), MD (6.25%/6.5% top brackets), MO, NM, OK, RI (6.99% millionaire surtax), UT, WV, plus fixed DC and CA (13.3% MHSA surtax).
  - **Local (City & County):** Updated Philadelphia (3.735% resident / 3.425% nonresident), added Maryland counties (including Montgomery County's Jan 1, 2027 graduated brackets per Resolution 20-1121, Anne Arundel, Frederick, Baltimore County, Howard, Prince George's, etc.), Indiana counties, Portland / Multnomah County (Metro SHS + PFA), and major OH/MI/KY/PA/NY localities. Removed non-employee-income-tax entries (SF repealed payroll expense tax, Newark employer-paid payroll tax).
  - **SDI / PFML:** Updated CA (1.4% uncapped), NJ (0.48% combined TDI+FLI up to $177,100), NY (0.452% PFL up to $99,957), RI (1.2% up to $100,000), HI ($7.82/wk max), and added mandatory employee PFML states active in 2027 (CO, CT, DE, MA, MD, ME, MN, OR, WA).
- Added a **Tax Year** selector (`2027` default, `2025` preserved) across the calculator, CSV/PDF exports, and disclaimers.
- Verified with Vitest (89 tests passing), ESLint, TypeScript (`tsc -b`), and Vite production build.

### Immediate Release Tasks
- [ ] Open a PR from branch `2027` into `master`.
- [ ] Review live preview (Cloudflare preview URL or custom subdomain) before merging `2027` into `master`.
- [ ] Re-verify 2027 inflation-indexed brackets once published after year-start for states that index retroactively or late (`CA`, `MA`, `MN`, `ND`, `OR`, `VT`, `WI`).

---

## 2. Publishing to a Custom Subdomain (Without Exposing Private Info in Git)

Because this repository is public, **do not commit custom domains, Cloudflare Account/Zone IDs, or API tokens** to `web/wrangler.toml` or any tracked file.

### Option A (Recommended): Dashboard-Managed Custom Domain + Git Deployment
1. Keep `routes` omitted from [`web/wrangler.toml`](../web/wrangler.toml) so `wrangler deploy` never overwrites dashboard-configured domains.
2. In **Cloudflare Dashboard → Workers & Pages → `tax-calc`**:
   - Connect the GitHub repository (`web` root directory, build command `npm run build`, deploy command `npx wrangler deploy`).
   - Go to **Settings → Domains & Routes → Add → Custom Domain** and bind your subdomain (e.g., `tax.example.com`). Cloudflare manages DNS and TLS automatically without storing the domain in git.

### Option B: Environment-Variable-Driven CLI / GitHub Actions Deploy
Wrangler reads `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` strictly from environment variables (never from `wrangler.toml`). If you want CI/CD to manage the custom domain from a secret/variable (`CUSTOM_DOMAIN`) without committing it:
1. Store `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, and `CUSTOM_DOMAIN` in **GitHub Actions Secrets** (or a local gitignored `.env` / shell environment).
2. Generate a temporary, gitignored `wrangler.local.toml` during deployment:
   ```bash
   cd web
   cp wrangler.toml wrangler.local.toml
   printf '\nroutes = [{ pattern = "%s", custom_domain = true }]\n' "$CUSTOM_DOMAIN" >> wrangler.local.toml
   npm ci && npm run build
   npx wrangler deploy -c wrangler.local.toml
   rm -f wrangler.local.toml
   ```

### If Hosted Outside Cloudflare (Netlify / Vercel / DNS-Only)
- Add your custom subdomain in the hosting provider's dashboard and create the required `CNAME` record in your DNS provider. No domain name needs to be committed to this repository.

---

## 3. Keeping Backend Tax Data Up to Date

The frontend already isolates data loading behind [`taxDataService`](../web/src/services/taxDataService.ts) (`VITE_TAX_DATA_URL`, Zod validation via [`TaxDataSchema`](../web/src/schemas/taxData.ts), 24-hour `localStorage` caching, bundled fallback, and a swappable `TaxDataProvider` interface).

### Tier 1 (Recommended): Versioned JSON on CDN/R2 + Automated PR Pipeline
Best balance of zero runtime backend cost, high reliability, and auditability:
- [ ] **Host data separately from the UI bundle:** Publish `tax-data-<year>.json` and a small `manifest.json` (listing available years and data versions) in a Cloudflare R2 bucket or static route (e.g., `https://<your-domain>/data/`) and set `VITE_TAX_DATA_URL` as a build environment variable in your host dashboard.
- [ ] **Add version-aware cache invalidation:** Have `taxDataService` fetch `manifest.json` (short cache TTL) so mid-year rate fixes immediately invalidate older 24-hour `localStorage` entries.
- [ ] **Automate updates via GitHub Actions (avoid blind scraping into production):**
  - Run a scheduled workflow (monthly Oct–Jan, plus a July check for mid-year local changes such as Philadelphia's July 1 rate adjustments and MD/IN county updates).
  - Pull structured upstream parameters from **PolicyEngine US** (`policyengine-us`, open-source YAML rules tracking IRS/state/local statutory updates) or **Tax Foundation** datasets.
  - Transform into `TaxDataSchema` JSON, run `npm run test:run` and a human-readable rate diff check, and open an automated **Pull Request** for quick review before publishing to R2/CDN.

### Tier 2 (Optional): Commercial / Live Tax API via Cloudflare Worker Proxy
Consider only if you need automated coverage of thousands of minor municipal, county, and school-district taxes:
- [ ] Put a lightweight **Cloudflare Worker** proxy in front of **Symmetry Tax Engine**, **Vertex**, or the **PolicyEngine US API** so API keys stay server-side (stored via `wrangler secret put`) and rate lookups are cached in Cloudflare KV / Edge Cache.
- [ ] Implement a custom `TaxDataProvider` and register it via `taxDataService.setProvider(...)`.

### Annual Verification Calendar
| Timing | What to Check |
| :--- | :--- |
| **Oct – Nov** | IRS Rev. Proc. federal brackets, SSA Social Security wage base, state PFML/SDI announcements (CA, NJ, NY, RI, WA, MA, etc.) |
| **Dec** | State DOR withholding booklets and enacted Jan 1 statutory rate cuts/hikes (e.g., GA, NC, IN, NE, MS, MT, CO, HI) |
| **Jun – Jul** | Mid-year local rate changes (Philadelphia July 1 rate schedule, MD/IN county ordinances) |
| **Sep – Oct** | Late-published CPI bracket indexing (CA FTB, MN, OR, WI, VT, ND, MA surtax threshold) |

---

## 4. Product & Engineering Follow-Ups

- [ ] **Persist `taxYear` in shareable URLs:** Include `taxYear` in [`useUrlState.ts`](../web/src/hooks/useUrlState.ts) so shared links preserve whether the comparison was run for 2027 or 2025.
- [ ] **Filing-status-specific state brackets:** Expand `state` in `TaxDataSchema` to optionally support `marriedJointly` / `headOfHousehold` brackets (currently uses single-filer brackets for states).
- [ ] **Optional standard deduction toggle:** Let users toggle between the current simplified gross-bracket mode and standard-deduction-adjusted estimates (federal & state).
- [ ] **Multi-year comparison mode:** Allow comparing the same location across two tax years (e.g., 2025 vs. 2027) side by side.
- [ ] **CI quality gates:** Add a GitHub Actions workflow running `npm run test:run`, `npm run lint`, and `npm run build` on every push and PR.
