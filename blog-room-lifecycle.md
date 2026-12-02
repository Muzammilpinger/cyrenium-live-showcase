# What happens after a participant joins the room

When I built Cyrenium Live, I used LiveKit for real-time media and built the application around it. The surrounding application had to answer questions that sit outside a media connection. Who can enter? What happens when the host disconnects? How do we report attendance and deliver a recording?

The existing application owned customer identity and business rules. The meeting service was responsible for deciding who could enter a room and what role that participant would have. Short-lived, role-scoped credentials tied that permission to the meeting. LiveKit carried the audio, video, and screen sharing once the participant entered.

The difference between leaving and ending a meeting mattered. A host might close a tab by accident and return a minute later. That action should disconnect the host's current session. Ending a meeting is a separate, deliberate action with consequences for everyone in the room.

Attendance also needed to survive interruptions. A participant could join, lose their connection, and rejoin with the same identity. I tracked connected intervals and used them to build a per-person report, so the reconnect could be represented as part of the participant's history in that meeting.

Recordings and integrations had their own lifecycles. LiveKit Egress handled server-side recording, and the application used private object storage and signed playback. Signed outbound webhooks gave the upstream application a way to receive meeting events. Retries and deduplication mattered because delivery can fail and consumers can see the same event more than once.

This project taught me to model the meeting around the actions people actually take. Getting two people into a call was one milestone. Handling the tab close, the reconnect, and the event that needs to be sent again was where the application started to feel complete.
