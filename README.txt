RRJ CScorer - updated PWA package

Deploy: extract this ZIP and upload the CONTENTS of this folder to an HTTPS static host (for example Netlify). Open the HTTPS address in Android Chrome and choose Install app / Add to Home screen. First visit needs internet; after caching, the app shell opens offline.

Changes included in this update:
- Match list no longer shows Undo or Rename controls.
- Completed matches open in read-only locked view; deletion is blocked.
- Innings-end action is shown only when the innings reaches its configured legal-ball limit or 10 wickets; Finish Match appears only after the second innings ends.
- WD remains a recorded delivery but is not a legal over ball; NB with zero bat runs does not add a batter ball, while NB with bat runs does.
- Bowler selection is cleared at the end of each over, making a new bowler selection necessary before the next delivery.
- Bowled/caught/LBW/stumped/hit wicket dismiss the striker automatically; run-out-family dismissals use the selected batter.

Important: This is an updated prototype, not a fully validated production scorer. The dismissed-end selector is present but end-of-dismissal placement/strike restoration is not yet fully implemented. Next-batter selection is still auto-filled rather than a mandatory explicit next-batter prompt. Rain/DLS logic, edge cases (overthrow/byes/run-out strike rules), unlimited durable undo, and exhaustive 100% scenario testing are not complete. Do not use it as an official score record without manual verification and backups.

Data is stored locally in the browser on this device. Export backups regularly. Clearing browser data may erase the tournament.
