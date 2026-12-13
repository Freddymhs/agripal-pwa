# Concept

<!-- impeccable:product-schema 1 -->

## Platform

web (PWA)

## Users

Small-scale active farmers (1–10 ha) in Chile's arid north (Arica, Tarapacá). Also: agricultural technicians and INDAP advisors. Users make daily field decisions without digital tools — water how much, what to plant, when to harvest, whether it's profitable.

## Product Purpose

AgriPlan PWA gives farmers a real-time operational cockpit: water balance per zone, ROI projections per crop, automated alerts (water critical, replant due, salt wash, waterlog risk), and harvest/inputs logging. The farmer stops planning "a ojo" and has numbers tied to their specific terrain, water source, and market prices.

Success = farmer reduces water waste, picks crops based on real profitability, and catches problems before they become losses.

## Positioning

The only Chilean agricultural tool that combines ODEPA real market prices + calibrated irrigation (ET0/Kc for Arica) + ROI in CLP in one place. International competitors (Granular, Climate FieldView) are complex and expensive — AgriPlan wins by being the simplest tool that works correctly for 1–10 ha in arid zones.

## Operating Context

- **Field use** on mobile while walking the terrain — harsh sun, one hand often occupied
- **Infrequent connectivity** in rural areas; service worker caches assets only, data requires connection
- **Literacy variance** among end users; Spanish-only, large touch targets, high contrast
- **Decision moments**: morning field walk, planning season, after weather events

## Capabilities & Constraints

### Confirmed functionality

- Interactive terrain map (PixiJS + SVG): draw terrain, cultivation zones, pond, plants with auto-grid
- Water dashboard (`/agua`): daily consumption (Kc, ET0, soil type), 12-month planner
- Automated alerts: water <7 days, replant pending, salt wash (30 days), waterlog risk
- Economy ROI dashboard (`/economia`): ROI per crop, investment, 4-year projected income in CLP
- Advanced economy (section inside `/economia`): cost/kg, break-even, contribution margin, payback period
- Scenario comparator (section inside `/economia`): up to 3 crops side-by-side
- Pest risk (`/datos/plagas`): evaluation by temperature + growth stage, 4-level severity
- Soil analysis (`/terrenos/suelo`): pH, CE, boron, organic matter; quality score per crop-terrain match
- Crop catalog (`/datos/catalogo`): 25+ crops calibrated for Arica, Kc per stage, customizable per project
- Multi-pond water sources with capacity, quality, cost/m³
- Harvest logging with dates and yields
- Inputs log: fertilizers and pesticides per project
- PDF reports: all data exportable
- User guide (`/guia`): 10-step onboarding
- Billing: 6-month trial → 9,990 CLP/month via MercadoPago
- Auth: Supabase email/password

### Technical constraints

- **No offline data**: Dexie/IndexedDB removed. Service worker only for UI assets. All data goes to Supabase directly.
- **PWA target**: installable, works offline for UI shell
- **No direct API calls**: PWA reads Supabase only; API (NestJS) writes to the same Supabase instance separately
- **Shared Supabase instance** with API: `clima_actual` and `precios_actual` written by API cron, read by PWA
- **Terrain pilot**: -18.3651, -70.0429 — Pampa elevated above Valle de Azapa, Arica, ~1086m elevation, desert plateau climate

### Data architecture

- Global tables (seed, read by all users): `clima_actual`, `precios_actual`, `precios_actual_config`, `mercado_detalle`, `variedades_base`, `catalogo_base`, `insumos_base`, `enmiendas_base`, `tecnicas_base`, `fuentes_agua_base`
- Per-user/per-project tables (copied on project creation via triggers): `proyectos`, `terrenos`, `zonas`, `plantas`, `catalogo_cultivos`, `insumos_catalogo`, `enmiendas_proyecto`, `tecnicas_proyecto`, `fuentes_agua_proyecto`, `sesiones_riego`, `cosechas`, `alertas`, `suscripciones`
- **ID bridge rule**: always use `cultivo.cultivo_base_id` (TEXT) to join with `precios_actual.cultivo_id` — never use the UUID `cultivo.id`

## Brand Commitments

- **Name**: AgriPlan
- **Tagline**: "Deja de plantar a ojo"
- **Language**: Spanish only
- **Geographic focus**: norte de Chile (Arica, Tarapacá)
- **Color**: green-dominant (implied by agricola domain — specific palette not locked)

## Evidence on Hand

- Landing page at `/` — marketing copy, CTA, feature highlights
- Full app at `/app` — authenticated dashboard shell
- User guide at `/guia` — 10-step onboarding
- Public marketing pages: `/arica`, `/tarapaca`, `/comparativa`, `/norte-chile`
- Billing flow: `/billing/subscribe`, `/billing/success`, `/billing/failure`, `/billing/manage`, `/billing/pending`
- Auth: `/auth/login`, `/auth/registro`
- 25 crops in seed data with real prices and market intelligence
- ODEPA price sync every 6h via shared API → Supabase
- Real ET0/Kc calibrated for Arica coordinates

## Product Principles

1. **Simplicity as competitive advantage** — farmers won't use complex tools. Every feature must be operable in under 3 clicks from the main dashboard.
2. **Local truth over global averages** — calculations use Arica-specific ET0, Kc, and soil data, not FAO generic values.
3. **Numbers drive decisions** — every screen shows a metric that changes an action. No decorative data.
4. **Reliability before richness** — if data is stale or unavailable, show the last known value and flag it. Never show a blank state where a useful fallback exists.
5. **Farmer context, not tech context** — UI uses farming vocabulary, not technical jargon. "Litros por semana" not "volumen de riego".

## Accessibility & Inclusion

- Large touch targets (min 44×44 px) for field use with one hand
- High contrast for outdoor/sunlight readability
- Spanish-first UI; no English-only labels
- Input fields with explicit placeholders and labels
- Semantic HTML in form-heavy pages
