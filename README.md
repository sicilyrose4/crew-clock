# Crew Clock

A shared team alarm. The coach sets one alarm, every player's phone rings, and everyone sees who's up.

- Live: https://sicilyrose4.github.io/crew-clock/
- Design: Figma "S-Bring People Together", section "Crew Clock — App flow"
- Single file (`index.html`). Phones sync live over public MQTT brokers (retained messages), no sign-in server.
- Roles: coach (creates the team and alarms), player (rings, swipes "I'm up"), parent or staff (follows along, never rings).
- Rings while the page is open, with a browser notification as backup.
