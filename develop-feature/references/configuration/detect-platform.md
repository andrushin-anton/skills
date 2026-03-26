# Procedure: Platform Detection

The platform is determined by the task, not by the module — most modules contain both backend and frontend code.

## Detection Rules

| Platform | How to detect |
|---|---|
| mobile | Task affects mobile-specific directories, native code (iOS/Android), or mobile app modules |
| frontend | Task affects JS/TS in `src/`, `components/`, `pages/`; UI components; client-side code |
| backend | Task affects server-side code, API routes, models, services, database layer |

## Multiple Platforms

A single module may contain code for multiple platforms. Determine the platform by **what exactly is changing within the task**, not by the module as a whole.

## If Ambiguous

Ask the developer.
