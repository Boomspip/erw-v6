# ERW V6 — front door

Open: https://boomspip.github.io/erw-v6/

This page loads the V6 app from Apps Script (project `APPSCRIPT-V6-script`,
`doGet ?shell=1`) and shows it as a normal page, so the tablet camera can
scan QR codes. Since about 2026-12-12 Google's Apps Script iframe blocks the
camera on the `/exec` link.

All code, data and sheets stay in Apps Script. Server calls
(`google.script.run`) go to the same deployment's `doPost({ rpc, args })`.
Only this one file lives here; it holds no data.
