# 🩺 NBME Tinder — IMG Residency Match Predictor

> Swipe on residency programs. See your real match odds. Build your list.

---

## What is this?

NBME Tinder is a free tool built specifically for **International Medical Graduates (IMGs)** navigating the US residency match. Instead of manually cross-referencing spreadsheets, you swipe through programs — Tinder-style — and the app calculates your match compatibility in real time based on your profile.

No account. No login. No data leaves your browser.

---

## Features

- **Match scoring** — Every program gets a compatibility score based on your Step 1, Step 2 CK, USCE, visa status, graduation year, and publications
- **Hard gates** — Programs that auto-reject your profile (visa mismatch, below Step minimums) are flagged immediately
- **Specialty filter** — Swipe within Internal Medicine, Psychiatry, Family Medicine, Neurology, and more
- **1,400+ programs** — Community, university, and academic programs across all IMG-friendly specialties
- **Results dashboard** — All, Liked, Super Liked, and Passed views with match percentages
- **Apply tracker** — Mark programs for ERAS with a running cost estimate
- **Program notes** — Add private notes to any program
- **Detail view** — Full program breakdown: Step minimums, visa sponsorship, USCE requirements, slots, tier
- **Save & sync** — Auto-saves to your browser. Export/import as JSON to move between devices
- **Search** — Instant search across all 1,400+ programs
- **Flag data** — Report incorrect program info to help keep the database accurate

---

## Who is this for?

- IMGs preparing for the **2025–2026 ERAS/NRMP match cycle**
- Applicants in **IM, FM, Psychiatry, Pediatrics, Neurology, Pathology, PM&R**, and more
- Anyone who wants a fast, honest read on where they stand — without paying for a consultant

---

## How to use it

1. Open the app and enter your profile (Step scores, USCE, visa, specialty)
2. Swipe right (👍 Like), left (✕ Pass), or up (⭐ Super Like) on programs
3. Check your results — sorted by match score
4. Mark programs you plan to apply to and track your ERAS budget
5. Export your list or save it for later

---

## Tech

Single-file HTML/CSS/JS app. No framework, no build step, no backend, no dependencies beyond Google Fonts.

- Works offline after first load
- All data stored in `localStorage` — private to your browser
- Deploy anywhere that serves static HTML

---

## Self-hosting / Contributing

```bash
git clone https://github.com/yourusername/nbme-tinder.git
cd nbme-tinder
# Open index.html in any browser — no build needed
```

Pull requests welcome for:
- Program data corrections
- New programs or specialties
- UI/UX improvements

---

## ⚠️ Disclaimer

**NBME Tinder is an independent tool and is not affiliated with, endorsed by, or connected to:**
- The National Board of Medical Examiners (NBME)
- The National Resident Matching Program (NRMP)
- ERAS / AAMC
- Any residency program listed in the app

Match scores are **estimates** based on publicly reported program benchmarks and historical NRMP data trends. They are not official predictions and should not be treated as guarantees of interview invitations or match outcomes.

Program data (Step minimums, visa sponsorship, USCE requirements) is based on the **2024 match cycle** and may have changed. Always verify directly with programs before applying.

Use this tool as a directional guide — not a substitute for your own research or professional advising.

---

## License

MIT License — free to use, modify, and distribute. See [LICENSE](LICENSE) for details.

---

*Built for the IMG community. If this helped you match, share it with someone who needs it.*
