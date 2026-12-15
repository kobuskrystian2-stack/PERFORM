# PERFORM · Personal Training Manager

A mobile-first personal training PWA with anonymous Supabase authentication and cloud storage.

## Run

Static website: serve the repository directory over HTTPS (for example via Vercel). The browser imports the pinned Supabase JavaScript client from jsDelivr.

## Cloud and privacy

- Supabase project `hwlnmtnothgbtkhjiizu` (Frankfurt).
- Only the **public** publishable API key is used in the client. Never commit service-role or secret keys.
- Supabase Anonymous Sign-Ins must be enabled.
- Per-user RLS on the public tables is required; anonymous sign-ins create users of the PostgreSQL `authenticated` role.
- Anonymous accounts are **device/browser-bound**. Clearing site data or switching devices may permanently lose access to the profile. Export JSON backups regularly. JSON import is not implemented yet.
- Browser requires internet connection for reads and writes.

## Features in 1.0

Exercises, recurring plans, calendar sessions, active workout logging, individual sets, workout history and progress, recovery, body measurements, goals, JSON/CSV export. Designed primarily for mobile.

## Limits

Cloud data synchronization across devices requires a future account-linking feature. Photos, workout timer and advanced analytics are not implemented yet. Do not remove users in Supabase Auth to troubleshoot missing data.
