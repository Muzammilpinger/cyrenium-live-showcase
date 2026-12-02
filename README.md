# Cyrenium Live | Engineering case study

I built a self-hosted meeting platform for a client that needed scheduling and video inside an existing application. A host could schedule a recurring session, manage the room, and review attendance and recordings afterward. The client application kept ownership of user accounts and business rules.

![Fictional host dashboard illustrating scheduling, attendance, and recording](assets/host-dashboard.svg)

*Portfolio mockup with fictional data. Open [the demo dashboard](demo.html) locally to explore the example.*

## What I built

| Area | Implementation |
| --- | --- |
| Scheduling | One-off and recurring meetings, host conflict checks, individual occurrence edits, time zone handling across daylight saving, and calendar exports |
| Live rooms | LiveKit audio and video, screen sharing, chat, prejoin device controls, and host moderation |
| Access | Short-lived, role-scoped room credentials and replay protection for join assertions |
| Attendance | Reconnect-aware attendance intervals that roll up into a per-person report |
| Recording | Server-side LiveKit Egress, private object storage, and signed playback |
| Integration | Signed webhooks with retries and deduplication, OpenAPI, and reusable SDKs |

## Three design decisions

1. **Separate scheduling from media.** A TypeScript API owned meeting schedules and permissions. LiveKit handled audio, video, and screen sharing. MongoDB stored meeting and attendance records, and Redis supported short-lived coordination.
2. **Model the series and the occurrence separately.** A weekly session needed to stay at the same local hour when clocks changed. An individual session could still be moved or canceled without rewriting the series.
3. **Give attendance its own lifecycle.** A participant could reconnect several times during one meeting. Recording each connected interval let the report account for reconnects under the same participant.

The integration used React, TypeScript, Express, MongoDB, Redis, LiveKit, coturn, nginx, Docker Compose, and S3-compatible storage.

## Project timeline

The available commit history spans September 9–26, 2026. That gives a little over two weeks of recorded development activity. Total hours and any work outside that window are unverified.

## Further reading

- [Scheduling a recurring video meeting across daylight saving](blog-scheduling.md)
- [What happens after a participant joins the room](blog-room-lifecycle.md)
