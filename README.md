# FitBuddies 🏋️‍♂️

A lightweight, mobile-first fitness habit app built specifically for beginners. FitBuddies helps users build consistency through short workouts, zero-guilt comebacks, celebratory memes, and friendly accountability.

 **Live Demo:** : (https://hudakhan27.github.io/fitbuddies/)

---

##  What the App Does
- **Beginner-Friendly Setup:** Onboarding lets users pick their preferred daily duration (including a 3-minute micro-workout option) and workout location (`Home`, etc.).
- **Workout Timer & Logging:** Guided start-to-finish workout session that logs active days locally in the browser (`localStorage`).
- **Badges & Milestones:** Unlocks achievement badges as users hit consistency milestones.
- **Weekly Demo Squad Board:** Simulates competing and cheering on a weekly leaderboard ranked by **active days** rather than raw intensity.
- **Referral System:** Generates a unique invite code (`FITXXXX`) so users can invite friends and track referrals.

---

##  How to Run
No build tools, dependencies, or backend setup required.

1. **Via GitHub Pages:** Open the live link directly in any mobile or desktop browser.
2. **Locally:**
   - Clone or download this repository as a ZIP and extract it.
   - Double-click `index.html` to open it in any modern browser.

---

## Demo Features (Friends & Referral)
- **Demo Squad:** Pre-populated squad members allow testing weekly leaderboard rankings and sending cheers without needing a live multi-user server.
- **Referral Code:** Each user gets an auto-generated code stored in `localStorage` (`key: fitbuddies1`) to simulate referral tracking and joining a squad.

---

##  Credits
- **Typography:** [Manrope](https://fonts.google.com/specimen/Manrope) via Google Fonts.
- **Memes:** Embedded base64 reaction memes used as post-workout rewards (`MEMES` object in `index.html`).
