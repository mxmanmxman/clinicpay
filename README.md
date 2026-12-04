# Clinic Pay — Offline iPhone PWA

Offline-first iPhone PWA built with the same Velvet / Dark / Light UI & UX as `71 HOME` (`Neighbor_Bills_PWA`), pre-loaded with all historical deposits, maintenance, and quarterly installments from `Blank_12.numbers`.

## Included Data (Pre-filled & Fully Editable)
- **360 Clinic**: Down payment (`US$6,250`), 1st–11th Installments (`32,344` each with exact dates from `2024-04-26` to `2026-10-28`), Maintenance (`75,468`), plus upcoming 12th Installment (`2027-01-28`).
- **Jazibya Clinic**: 4 Down payment entries (`US$919.50` + `3 × US$500` with exact dates), 1st–11th Installments (`52,098` / `52,092` with exact dates, preserving the blank 6th row), plus upcoming 12th Installment (`2027-01-28`).

## How to Install on iPhone (Offline Mode)
1. Host the `Clinic_Installments_PWA` folder (for example, drag & drop `Clinic_Installments_PWA` or `Clinic_Installments_PWA.zip` onto [Netlify Drop](https://app.netlify.com/drop) or deploy to Vercel/GitHub Pages).
2. Open the HTTPS link once in **Safari** on your iPhone.
3. Tap **Share (`□↑`) → Add to Home Screen**.
4. Open **Clinic Pay** from your Home Screen. The Service Worker (`sw.js`) caches all assets so it works **100% offline** (even in Airplane Mode), with all edits saved locally in `localStorage` and exportable via **Settings → Export Backup (JSON)**.
