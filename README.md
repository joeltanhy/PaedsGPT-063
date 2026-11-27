# ESSENCE — The Stolen Spring

An unofficial PaedsGPT P063 side adventure set at Asterfall University. Play as Ren Jorenson in a short, top-down, touch-friendly fantasy RPG. Learn puberty physiology and Tanner staging, then investigate disorders of pubertal timing.

## Play on Android / Samsung

1. Create a public repository at https://github.com/new (for example, `essence-p063`).
2. Upload `index.html` to the repository root using **Add file → Upload files**, then commit. Optionally upload this README and `.nojekyll` as well.
3. In the repository, open **Settings → Pages**. Under Build and deployment choose **Deploy from a branch**, then select `main` and `/ (root)`. Save.
4. When GitHub reports the site is published, open the displayed URL in Chrome or Samsung Internet, usually `https://YOUR-USERNAME.github.io/essence-p063/`.
5. Optional: use the browser menu to add the site to your home screen. You do not need an APK, a server, an API key, or npm.

The entire game is in `index.html`. Open it directly in a desktop browser or serve it using `python -m http.server 8000` for local testing. Internet access is not required for the game logic or artwork after the HTML is loaded; external clinical links require internet. This version does not install a service worker and therefore cannot guarantee offline reopening of the hosted site.

## Controls

- Touch: hold the direction pad to move; tap Interact near your mentor. Tap Fireball, Snowball or Barrier in combat.
- Desktop: WASD or arrow keys, E to interact, 1 for Fireball, 2 for Snowball, 3 for Barrier, Esc to pause.
- Fireball deals heavy damage; Snowball slows guardians; Barrier temporarily blocks damage. Mana replenishes automatically. Spells auto-aim. Dodge glowing danger circles and projectiles.
- Each encounter begins with an interactive lesson and knowledge trial. Correct first-attempt answers boost spell damage. Incorrect answers include feedback and a retry.
- Checkpoints save to browser localStorage after each victory and relationship choice. The save is local to that browser and site; clearing browser data removes it. Unfinished encounters restart at the previous checkpoint.
- The Grimoire includes lesson notes, review questions and answers, and flags questions missed on the first attempt.

## Curriculum

Block 1/2 — HPG axis and adrenarche; normal pubertal timing and Tanner stages; pubertal sequence, growth and bone age.

Block 2/2 — central vs peripheral precocious puberty; delayed puberty and primary/central causes; clinical assessment, investigations and specialist-directed management.

Six guardian battles and 21 knowledge challenges. Romantic dialogue choices affect Mira's ending. All romantic characters are adults. The game is a standalone side story, not a modification of the original ESSENCE game.

## Clinical references

- [Pediatric Endocrine Society: suspected delayed puberty](https://pedsendo.org/clinical-resource/child-with-suspected-delayed-puberty/)
- [Pediatric Endocrine Society: suspected sexual precocity](https://pedsendo.org/clinical-resource/child-with-suspected-sexual-precocity/)
- [Endocrine Society: Central Precocious Puberty guideline (2026)](https://www.endocrine.org/clinical-practice-guidelines/central-precocious-puberty)
- [Perth Children's Hospital: puberty concerns in girls](https://www.pch.health.wa.gov.au/For-health-professionals/Referrals-and-Advice/Pre-referral-Guidelines/Puberty-concerns-in-girls)

For learning and revision only; use local protocols and clinical supervision for real patients.
