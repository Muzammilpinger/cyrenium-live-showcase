# Scheduling a recurring video meeting across daylight saving

I built Cyrenium Live as a self-hosted meeting platform for an existing client application. One deceptively hard part was making a recurring meeting behave the way the host expected.

Imagine a host schedules a weekly training session for 10 a.m. in a time zone that observes daylight saving. After the clocks change, the host still expects it to start at 10 a.m. Applying a seven-day interval to an initial UTC timestamp would shift the local start time by an hour. The recurrence needs the local time and the named time zone, and each occurrence needs a concrete timestamp.

I modeled the series separately from its occurrences. The series describes the pattern. The occurrences give the application concrete sessions to display, join, check for conflicts, or cancel. When a host moves one Tuesday session to Wednesday, that particular session changes while subsequent Tuesdays follow the original series.

Calendar integration makes those distinctions visible outside the application. A calendar feed needs to carry enough information for a calendar client to recognize the same event on later updates, interpret the time zone, and handle exceptions and cancellations. Stable event IDs and calendar revisions are useful here because updates should attach to events the calendar already knows about.

The lesson I took from this work was to write down what the host means before choosing how to store it. “Every Tuesday at 10 a.m. here” gives the system different information from “repeat every 168 hours.” Once that distinction was explicit, the data model, conflict checks, and calendar export had a clear rule to follow.
