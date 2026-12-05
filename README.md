# Night Town

A Werewolf/Mafia party game for phones. One narrator runs the game, and everyone else plays on their own phone. No accounts, no timers.

- Open the site, tap **Start a room** (narrator), and share the 4-letter code or link.
- Theme and role names live in the `THEME` / `ROLES` config at the top of the script in `index.html`.
- Live state uses Firebase Realtime Database (`FIREBASE_CONFIG` in `index.html`). With no config, the page runs in a demo mode that syncs tabs on one device.
