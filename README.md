# Genie Xpert CRM

React + TypeScript + Vite + Supabase CRM for Genie Xpert.

## Source upload (one-time)
Upload the provided `crm-source-bundle.zip` to the repository root using **Add file → Upload files**. A GitHub Actions workflow will safely extract the source files into the root and commit them. You do not need to unzip or combine files manually.

## Netlify
- Build command: `npm run build`
- Publish directory: `dist`
- Node.js: 22
- Environment variables:
  - `VITE_SUPABASE_URL`
  - `VITE_SUPABASE_ANON_KEY` (Supabase publishable/anon key only)

Never put a Supabase service-role or secret key in this frontend repository or Netlify frontend variables.

## Current status
The CRM source package is not yet fully installed or production-build verified. Do not publish until Netlify's deploy log shows a successful production build and the customer-save smoke test succeeds.
