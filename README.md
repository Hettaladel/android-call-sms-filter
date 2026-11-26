# Android Call & SMS Filter

> **Source code being recovered from the team archive. Report and description available on request.**

**Date:** Spring 2026 (academic year 2025/2026) · 4th-year engineering (ING 4), module SEM (Mobile Operating Systems), University of Boumerdès (UMBB)
**Supervisor:** Mr. Bitit
**Team:** Adel Hettal, Abderrahmane Ferhat
**Project summary (PDF):** [docs/project-summary.pdf](docs/project-summary.pdf)

Android app that automatically blocks unwanted calls and SMS.

## Features
- **Two filtering modes:** Blacklist (block listed numbers) or Whitelist (allow only listed numbers)
- Incoming calls from blocked numbers are hung up automatically
- Blocked SMS trigger a looping sound alert through a background service
- Screens to add, remove and view numbers in each list, with live counters on the dashboard
- Recognises local and international formats of the same number (`05…` and `+2135…`)
- Lists and the active mode are saved in the app's private storage

## Components
| Component | Role |
|---|---|
| `MainActivity` | Dashboard, mode switch, runtime permissions |
| `BlacklistActivity` / `WhitelistActivity` | Manage each number list (custom `ListView` adapter) |
| `CallReceiver` | Listens for `PHONE_STATE`, ends blocked calls via `TelecomManager` |
| `SmsReceiver` | Listens for `SMS_RECEIVED`, starts the alert service |
| `MyService` | Plays the alert with `MediaPlayer` |
| `NumberManager` | Reads/writes the lists and normalises numbers |

## Stack
Java · XML layouts · Android Studio

## Run it
Instructions will be added together with the source code.
