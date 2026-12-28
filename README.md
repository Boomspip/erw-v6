# ERW V6 — front door

Open: https://boomspip.github.io/erw-v6/

This page loads the V6 app from Apps Script (project `APPSCRIPT-V6-script`,
`doGet ?shell=1`) and shows it as a normal page, so the tablet camera can
scan QR codes. Since about 2026-12-12 Google's Apps Script iframe blocks the
camera on the `/exec` link.

All code, data and sheets stay in Apps Script. Server calls
(`google.script.run`) go to the same deployment's `doPost({ rpc, args })`.
The loader preserves the device-width viewport from the shell. It caches only
the shell HTML under `erw.v6.shell.v4`. Drafts and preferences use separate keys.

Desktop layout rules are in APPSCRIPT-V6-script/Desktop.html. They apply at
1024 CSS pixels and above. Narrow windows use the existing mobile layout.
On wide screens the toolbar offers Classic and Desktop views. The default
is Desktop. The selection is stored in `erw.v6.desktopLayout.v1` in this browser.
