# MageSuite_PwaInstantPurchase

## Overview

- Module: `MageSuite_PwaInstantPurchase`
- Namespace: `MageSuite\PwaInstantPurchase`
- Package: `creativestyle/magesuite-pwa-instant-purchase`
- GitLab repo: `magesuite/magesuite-pwa-instant-purchase`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_Pwa`: the mixed-in `MageSuite_Pwa/js/pwa-a2hs-guide` component
  - `MageSuite_InstantPurchase`: the `instant-purchase` customer-data section checked by the mixin

## Summary

Frontend-only glue between MageSuite PWA and Instant Purchase: a RequireJS mixin on the PWA "add to home screen" guide of the checkout success page replaces the iOS, Android and desktop headers with "Re-order products in 4 clicks." when the `instant-purchase` customer-data section reports availability. It has no PHP code, configuration or layout.

## Features

### 1. Instant purchase wording in the A2HS guide

- Entry: `view/frontend/requirejs-config.js` mixin for `MageSuite_Pwa/js/pwa-a2hs-guide` → `view/frontend/web/js/pwa-a2hs-guide-ext.js`
- Logic:
  - changes `headerIOS`, `headerAndroid`, `headerDesktop` defaults only when `customerData.get('instant-purchase')()` has an `available` property
  - the property only has to exist; its value (true/false) is not checked, and payment methods for instant purchase still need to be configured in the admin
- Gotchas:
  - the check runs once when the mixin module loads, so it depends on the section being already in local storage at that moment
  - `magesuite-instant-purchase` registers its own mixin on the same component (`MageSuite_InstantPurchase/js/pwa-a2hs-guide-ext.js`) that sets the same wording unconditionally; with both modules enabled the condition here has no effect

## Known inaccuracies

- `etc/changelog.xml` lists only the 1.0.0 init entry

## Tests

- None
