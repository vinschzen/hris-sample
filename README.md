# Sisip HR

A demo of a modular HRIS for Indonesian companies. Switch any of the 15 modules on or off, and the menu, approvals and payslips follow.

It is a static page: no build step, no server and no account. All companies and people are made up.

**[Open the live demo](https://hris-sample-omega.vercel.app)**

## Guide

How the whole thing works, in 10 illustrated pages, with a ten-minute tour to follow along:

- [English guide (PDF)](docs/Sisip-HR-guide-en.pdf)
- [Panduan Bahasa Indonesia (PDF)](docs/Sisip-HR-panduan-id.pdf)

[![Three pages from the guide](docs/preview.jpg)](docs/Sisip-HR-guide-en.pdf)

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000.

To put it online with GitHub Pages, go to Settings, Pages, and deploy from the `main` branch, root folder.

## What is in it

- **Hire:** recruitment, onboarding
- **Work:** roster, attendance, leave, employee relations, WhatsApp messages
- **Pay:** payroll, expenses, compensation, benefits
- **Grow:** goals, training, succession, surveys
- **Indonesian payroll:** PTKP status, PPh 21 with TER A, B and C, the December recalculation, THR, and BPMP and BPA1 files for Coretax
- **Sheet view:** every module as a spreadsheet, with Excel and CSV export and import
- **Switch over:** bring in a staff list from Excel and compare old and new take-home pay
- English and Indonesian, light and dark

## Limits

- Data is stored in the browser (`localStorage`). There is no backend, login or real access control.
- Clock-in uses a simulated phone and does not read real GPS.
- WhatsApp messages open in your own WhatsApp. Nothing is sent automatically.
- The Coretax field order follows open copies of the November 2024 DJP templates. Test one file before relying on it.
- Tax rules can change. Do not use this to run a real payroll without checking it.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole app: markup, styles and script |
| `fflate.js` | [fflate](https://github.com/101arrowz/fflate) 0.8.2, for reading and writing `.xlsx` and `.zip` files (MIT, see `licenses/fflate.txt`) |
| `docs/` | The guide, in English and Indonesian |
| `faces/` | AI-generated portraits from [faker-js/assets-person-portrait](https://github.com/faker-js/assets-person-portrait) (CC0) |
