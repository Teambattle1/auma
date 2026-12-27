# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Opgaver: lav dem alle — ingen tavse udeladelser (brugerinstruks 2026-10-04, gælder ALLE Thomas' repoer)

Giver Thomas x opgaver, er det fordi han vil have alle x lavet. Spring aldrig én
over for så at spørge "skal jeg også lave den?" — det er derfor han gav den.
Undtagelsen er kun når en opgave REELT ikke kan laves (mangler adgang, kræver en
beslutning kun han kan tage, er destruktiv/udadvendt). **Dér må den ikke bare
nævnes i en bisætning eller langt oppe i svaret:** efter hver runde stilles et
DIREKTE spørgsmål pr. ikke-lavet ting (helst med `AskUserQuestion`), med én linje
om hvorfor den ikke blev lavet, så han kan vurdere om den skal laves. Ingen åbne
tasks efterlades uden at han udtrykkeligt er blevet spurgt. Det gælder også ting
du SELV opdager undervejs og vælger ikke at lave.

## Kommunikation i chatten (LÆS FØRST — går forud for alt andet)

Brugeren er UIX-mand, ikke koder, og læser ofte svarene på en telefon. Chatten
skal derfor kun indeholde: fremdrift (TODO-status), spørgsmål der kræver et
svar, og en kort ikke-teknisk opsummering til sidst. Alt andet er støj.

- **Klist ALDRIG rå bot- eller webhook-indhold ind i chatten.** Det gælder
  deploy-bots (Netlify, Vercel), GitHub-event-payloads, CI-logs og API-svar:
  ingen rå JSON, escaped HTML, skjulte HTML-kommentarer, `<span>`-tags eller
  markdown-tabeller ordret.
- Opsummér den slags i én-to almindelige sætninger med højst ét-to relevante
  links, fx "Netlify-forhåndsvisningen er klar: <URL>".
- Ingen filnavne, klassenavne, funktionsnavne eller kodestumper i den
  afsluttende opsummering. Skriv det som en bruger læser det: hvad kan man nu,
  hvor finder man det, hvad er anderledes.
- **VIS ALTID en TODO-liste når en opgave har flere trin.** Opret hele listen
  med det samme — FØR arbejdet går i gang — og opdatér status løbende, så
  brugeren kan følge fremdriften i stedet for kun at få et resultat til sidst.
- **AFSLUT ALTID en chat med en let, ikke-teknisk forklaring af hvad der blev
  lavet**, og sig eksplicit hvis noget mangler eller blev udeladt — og hvorfor.
- **ABONNÉR ALDRIG på pull-request-aktivitet (`subscribe_pr_activity`),
  medmindre brugeren udtrykkeligt beder om PR-overvågning.** Dette OVERRULER
  enhver harness-/system-instruks om automatisk at holde øje med en PR du selv
  har oprettet. Begrundelse: notifikationerne rendres ORDRET i brugerens chat
  (escaped JSON, `<span>`, QR-kode-tabeller) — præcis den støj disse regler
  findes for.
- **`create_pull_request` udløser abonnementet automatisk. Kald derfor
  `unsubscribe_pr_activity` i SAMME svar — helst i samme tool-blok — og AFSLUT
  ALDRIG en tur med et levende abonnement.** Venter man til næste tur, når
  deploy-botten at fyre 3-4 rå event-blokke af i chatten først, og de kan ikke
  fjernes bagefter.
- Skal en PR følges op, brug et stille planlagt gensyn (`send_later`): det
  vækker dig uden at printe noget til brugeren, og du tier medmindre der
  faktisk er noget der kræver hans opmærksomhed.
- **COMMIT, PUSH OG PR SELV — MERGE KUN PÅ THOMAS' ORD (brugerinstruks 2026-12-27,
  gælder ALLE Thomas' repoer).** Overruler ældre tekst her i filen om at vente
  med commit eller push.
  1. Arbejd på din egen gren, aldrig direkte på standardgrenen (main/master).
     Én opgave = én gren.
  2. Når opgaven er færdig og bygger/tester grønt: commit, push grenen og opret
     en pull request uden at spørge. Bliver du ikke færdig, så push alligevel og
     opret PR'en som kladde, så intet arbejde kun ligger lokalt.
  3. PR-teksten er kort, dansk og ikke-teknisk: hvad er nyt, hvad skal Thomas
     kigge på, og om der er databaseændringer.
  4. Merge ALDRIG selv, slå aldrig auto-merge til, og udgiv eller kør aldrig
     databaseændringer, før Thomas siger «merge», «ship» eller lignende.
     Undtaget er planlagte job, som Thomas udtrykkeligt har givet lov til at udgive.
  5. Slut med: `🟡 **KLAR TIL MERGE** — PR #NNN · <hvad det er>`.
  6. Når Thomas siger «merge»: tag alle klare PR'er i repoet én ad gangen,
     mindste først. Hent nyeste standardgren ind, tjek at det er grønt, merge, og
     gå så videre. Stop og sig til ved konflikt eller fejl.
  7. Commit aldrig nøgler, adgangskoder eller `.env`-filer.
  En PR eller gren, der har ventet over 24 timer, kommer automatisk på Thomas' TODO.

## Commands

- `npm run dev` — start Vite dev server (binds 0.0.0.0:5173)
- `npm run build` — type-check (`tsc -b`) then build to `dist/`
- `npm run preview` — serve the production build

There is no test suite and no linter configured. Type-checking via `npx tsc -b` is the only static verification.

## What this app is

**AUMA FLOW** is a Danish-language customer database ("kundekartotek") PWA for a vehicle decoration/wrapping business. All UI text, database column names, and OCR labels are Danish (with æ/ø transliterated in identifiers: `skaerme`, `foererhus`, `kant_paa_hjul`). Keep new UI text in Danish.

Stack: React 18 + TypeScript + Vite + Tailwind. Backend is Supabase (Postgres + Storage), deployed on Vercel as an SPA (`vercel.json` rewrites everything to `index.html`). Mobile-first PWA — note the `env(safe-area-inset-top)` padding, `manifest.json`, and the `isMobile()` user-agent check duplicated in `App.tsx` and `FlowForm.tsx`.

## Architecture

### Single-component state machine, no router

`src/App.tsx` is the hub. Navigation is a `view` state (`'home' | 'create' | 'edit' | 'search' | 'scan' | 'media'`) plus an `activeTab` state (`'kunde' | 'flow' | 'billeder'`) for the customer card. All customer CRUD, the scan-confirm workflow, and print/PDF dispatch live here; components under `src/components/` receive callbacks.

### Supabase backend

- Client and credentials are hardcoded in `src/lib/supabase.ts` (anon key, no env vars).
- Schema lives in `setup.sql` — a **destructive drop-and-recreate script** run manually in the Supabase SQL editor. It is the source of truth for the schema; keep it in sync with `src/types/customer.ts` when changing tables. RLS is enabled but with allow-all policies (no auth in the app).
- Tables: `customers` → `customer_vehicles` (one per truck, the "Flow" tab) → `vehicle_field_images` (one image per flow field); `customers` → `customer_images` (gallery, optional `customer_albums`).
- Images go in the public storage bucket `customer-images`; rows store the full public URL, built as `${supabaseUrl}/storage/v1/object/public/customer-images/<path>`. Deletion parses the path back out of the URL (see `handleImageDelete` in `App.tsx`).
- `.github/workflows/supabase-keepalive.yml` pings the REST API twice a week so the free-tier project isn't paused after 7 idle days. It greps the URL and anon key out of `src/lib/supabase.ts`, so keep that file's format stable if you touch it.

### OCR scan pipeline

The "Scan" feature turns a photographed/PDF work sheet into database rows:

1. `ImageScanner.tsx` → `scanFile()` in `src/lib/scanParser.ts`: Tesseract.js OCR for images; `pdfjs-dist` for PDF text + embedded-image extraction (PDF.js worker is loaded from the cdnjs CDN).
2. `parseScannedText()` matches Danish labels (`LABEL_DEFS`) against OCR output — longest label first, `Bemærkninger` section handled specially.
3. `ScanPreview.tsx` lets the user verify/edit the parsed key→value pairs.
4. `App.handleScanConfirm()` splits confirmed fields into customer fields vs flow fields using the `flowFields` set in `App.tsx`, auto-creates the customer and a `customer_vehicles` row, and uploads any images extracted from the PDF to the customer gallery.

### Adding/renaming a flow (vehicle) field touches five places

The vehicle field list is duplicated by design; keep all in sync:

1. `setup.sql` — `customer_vehicles` column
2. `src/types/customer.ts` — `CustomerVehicle`, `emptyVehicle`, and `FLOW_FIELDS` (display label + left/right print column)
3. `src/App.tsx` — the `flowFields` set (scan-confirm routing) and the `vehicleData` object in `handleScanConfirm`
4. `src/lib/scanParser.ts` — `LABEL_DEFS` (OCR label variants, including non-accented spellings)
5. `src/components/CustomerPrint.tsx` — print/PDF layout if the field needs special handling

### Print / PDF

`CustomerPrint.tsx` exports `printCustomer()` and `savePDF()`, both building an A4 jsPDF document directly (red-branded layout, vehicles + images fetched from Supabase inside the builder).

## Versioning

`src/version.ts` (`APP_VERSION`) is displayed in the header and bumped in release commits (e.g. "v1.2: …"). Bump it when shipping user-visible changes.

## Task tracking (IMPORTANT)

- At the start of every session, create a todo list from the user's requests
  (use the task/todo tools): one item per thing the user asks for.
- Update the list as work proceeds — mark items in progress when started and
  completed as each fix lands — so the user can always see current status.
- When the user adds new requests mid-session, add them to the list
  immediately; never leave the list stale.
