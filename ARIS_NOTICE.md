# Aris - based on AnythingLLM Mobile (official Android repo)

This fork is based on the real upstream project
Mintplex-Labs/anythingllm-mobile at commit
47ab4a4b6fed3bfda802b034efba73c9f10a8e29.

- License: GPL-3.0. The LICENSE file is preserved identical to upstream.
- The main Mintplex-Labs/anything-llm repo is a desktop/web/Node server
  project; this Android app is the separate official mobile repo above.
- What changed here (visible/build only):
  - Visible app name AnythingLLM -> Aris (app.json, strings.xml incl. debug variant)
  - Quick-actions label "Ask with AnythingLLM" -> "Ask with Aris"
  - versionCode 94 -> 95, versionName 1.4.0 -> 1.4.0-aris1
  - react block: debuggableVariants is empty when FORCE_BUNDLING is set,
    so the debug APK ships its JS bundle and runs standalone (no Metro)
  - Added .github/workflows/aris-build.yml (arm64 debug APK via Actions)
- What did NOT change: internal package com.anythingllm (debug builds add
  the upstream .dev suffix), app code, features and behavior.
- No API key, account or credit is embedded. Provider keys are entered
  only on the device, by an adult. No fake offline AI answers.
