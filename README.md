# TYPE LIVE ♡

TYPE LIVE is a pastel Japanese collaborative typing room.

## Current implementation
- Create a room and share its URL (the room ID is in the URL hash).
- Guests opening the URL enter the typing room directly.
- Each participant has their own panel; panel count grows with participants.
- Text edits are sent in real time through PeerJS/WebRTC.
- Profile name and optional avatar image are stored in that browser.

## Important limitation
This first hosted build uses the room creator's browser as the connection host via PeerJS. The creator must keep the room page open; closing it ends the room. It is not a persistent server or durable cloud storage. Do not put sensitive or private information in a room.

## Publish
The GitHub Actions workflow deploys the static site to GitHub Pages after Pages is configured to use GitHub Actions in repository Settings > Pages.
