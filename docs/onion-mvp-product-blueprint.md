# AgroLogic Pro Onion MVP Blueprint

This document converts the wireframe into an implementation-ready MVP blueprint for the **first crop: Onion**.

## Product Direction (recommended)

- **Platform:** Mobile-first responsive web app (PWA), then desktop enhancements.
- **First crop:** Onion (120-day default lifecycle, configurable).
- **Primary user:** Consultant (can serve farmers with guided presets).

---

## 1) Exact Screen List

### A. Core navigation
1. **Landing / Home**
   - CTA: Create New Programme
   - Recent programmes list
   - Bottom nav: Home, Fertilizer, Spray, Reports, More

2. **Programme Wizard (5-step flow)**
   - Step 1: Farm & Location
   - Step 2: Crop Details
   - Step 3: Soil Report Input
   - Step 4: Programme Preferences
   - Step 5: Review + Generate

3. **Programme Dashboard**
   - Tabs: Overview, Fertigation, Foliar, Spray, Totals, Warnings

4. **Reports & Export**
   - PDF exports
   - Excel/CSV exports
   - Procurement sheet

5. **Settings (phase 2)**
   - Crop master
   - Fertilizer composition
   - Regional rules

### B. Detailed screen inventory

| Screen ID | Screen Name | Key Components |
|---|---|---|
| S01 | Home | New Programme button, recent list, bottom nav |
| S02 | Wizard Step 1 | Farm name, country, zone, soil type, irrigation, protected cultivation |
| S03 | Wizard Step 2 | Crop, variety, duration, spacing, population, target yield |
| S04 | Wizard Step 3 | pH, EC, OC, NPKCaMgS, Zn/Fe/B manual fields |
| S05 | Wizard Step 4 | Fertilizer type, foliar, organic, stress mgmt, IPM level |
| S06 | Wizard Step 5 Review | Input summary, edit links, Generate action |
| S07 | Dashboard Overview | Soil status cards, key decision rules applied |
| S08 | Dashboard Fertigation | Stage-wise schedule table + EC/pH targets |
| S09 | Dashboard Foliar | Day-wise foliar actions |
| S10 | Dashboard Spray | Stage-wise risk + IPM action list |
| S11 | Dashboard Totals | Total quantities + purchase list generator |
| S12 | Dashboard Warnings | Compatibility + safety advisories |
| S13 | Reports | Export options + generation logs |

---

## 2) Database Tables (MVP)

> SQL-like structure (agnostic to PostgreSQL/MySQL). IDs may be UUID.

### users
- id (pk)
- full_name
- email (unique)
- role (`farmer`, `consultant`, `enterprise_admin`)
- created_at
- updated_at

### farms
- id (pk)
- user_id (fk -> users.id)
- farm_name
- country
- agro_zone
- soil_type
- irrigation_type
- protected_cultivation (boolean)
- created_at
- updated_at

### crops
- id (pk)
- crop_name
- default_duration_days
- active

### crop_varieties
- id (pk)
- crop_id (fk -> crops.id)
- variety_name
- spacing_default
- population_default_per_acre

### programmes
- id (pk)
- farm_id (fk -> farms.id)
- crop_id (fk -> crops.id)
- crop_variety_id (fk -> crop_varieties.id)
- duration_days
- spacing
- plant_population_per_acre
- target_yield_level (`average`, `high`, `export`)
- status (`draft`, `generated`, `archived`)
- generated_at
- created_at
- updated_at

### soil_reports
- id (pk)
- programme_id (fk -> programmes.id)
- ph
- ec_ds_m
- organic_carbon_pct
- n_kg_ha
- p_kg_ha
- k_kg_ha
- ca_kg_ha
- mg_kg_ha
- s_kg_ha
- zn_ppm
- fe_ppm
- b_ppm
- source (`manual`, `lab_import`)
- created_at

### programme_preferences
- id (pk)
- programme_id (fk -> programmes.id)
- fertilizer_type (`water_soluble`, `granular`, `mixed`)
- include_foliar (boolean)
- include_organic (`no`, `optional`, `yes`)
- include_stress_management (boolean)
- ipm_level (`basic`, `advanced`)
- created_at
- updated_at

### fertigation_schedule
- id (pk)
- programme_id (fk -> programmes.id)
- stage_name
- day_start
- day_end
- fertilizer_name
- dose_kg_per_acre_per_week
- target_ec_ds_m
- target_solution_ph_min
- target_solution_ph_max
- sort_order

### foliar_schedule
- id (pk)
- programme_id (fk -> programmes.id)
- day_number
- recommendation_text
- dosage_text
- notes
- sort_order

### spray_schedule
- id (pk)
- programme_id (fk -> programmes.id)
- stage_name
- risk_type (`pest`, `disease`)
- risk_name
- risk_level (`low`, `medium`, `high`)
- action_text
- interval_days_text
- sort_order

### programme_totals
- id (pk)
- programme_id (fk -> programmes.id)
- input_name
- total_qty_kg_per_acre

### warnings
- id (pk)
- programme_id (fk -> programmes.id)
- severity (`info`, `warning`, `critical`)
- message
- rule_code
- created_at

### exports
- id (pk)
- programme_id (fk -> programmes.id)
- export_type (`fertigation_pdf`, `spray_pdf`, `monthly_summary`, `procurement_sheet`, `excel`)
- file_url
- status (`queued`, `ready`, `failed`)
- created_at

---

## 3) Calculation Flow Diagram (text)

```text
[User Inputs Wizard]
   ├─ Step 1 Farm context
   ├─ Step 2 Crop context (Onion + variety + duration)
   ├─ Step 3 Soil metrics
   └─ Step 4 Preferences
            |
            v
[Validation Layer]
   ├─ Required fields
   ├─ Numeric ranges (pH, EC, nutrients)
   └─ Unit normalization
            |
            v
[Rule Engine]
   ├─ Soil status classification (Low/Medium/High)
   ├─ Nutrient adjustment factors (e.g., reduce P if medium/high)
   ├─ Crop-stage nutrient demand curve (Onion day bands)
   ├─ Preference filters (water soluble only, foliar on/off)
   └─ Safety checks (mix incompatibility, pH alerts)
            |
            v
[Programme Generator]
   ├─ Build fertigation rows by stage/day range
   ├─ Build foliar calendar by critical days
   ├─ Build IPM spray actions by risk window
   ├─ Compute totals per input
   └─ Generate warnings/advisories
            |
            v
[Output Layer]
   ├─ Dashboard tabs
   ├─ Procurement list
   └─ PDF/Excel exports
```

---

## 4) Onion MVP Rule Pack (starter)

1. If soil P = medium/high, reduce MAP contribution by 20–30%.
2. If Zn < threshold, inject Zn foliar spray around day 30.
3. Keep solution pH target 5.8–6.2 where fertigation is used.
4. Add warning: avoid incompatible calcium + sulphate tank mixes.
5. Mark advisory when heat stress likely: reduce EC spikes and split doses.

---

## 5) Delivery Sequence

1. Build S01–S06 (wizard + generation endpoint stub).
2. Implement rule engine v1 (overview + fertigation + warnings).
3. Add foliar and spray modules.
4. Add totals and procurement generator.
5. Add export services (PDF first, Excel second).

