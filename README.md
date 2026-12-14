# untis-buddy

> **This is just a concept.** There's no code yet and nothing works. This README only describes the idea.

Opening WebUntis every morning just to see if something got cancelled is annoying. untis-buddy is meant to check it for me and my class, and only send a push notification when something actually changes.

## The idea

- A small service runs in the background and checks the timetable on WebUntis about every 15 minutes on school days.
- It compares each check with the last one and notices when a lesson is cancelled, a substitution comes up or a room changes.
- Then it sends a push notification through [ntfy](https://ntfy.sh) to everyone in that class and group.
- In the evening it sends a short message about the next day, but only if something is different from the normal timetable.
- On normal days it stays quiet. No website, no app to open.

## No login for students

Only one WebUntis account (mine) reads the timetables. Everyone else just subscribes in the free ntfy app to the channel for their class and group (X / Y, and Z in 1st grade), by scanning a QR code once.

- untis-buddy doesn't know who's subscribed and stores nothing about students.
- The only secret is my login. It lives in the server settings, never in this repo.
- The channel names have a random part and are only shared through the QR codes, not here.

Before more classes use it, I'll check with the school.

## Planned

1. Log into WebUntis and read my class's timetable for today and tomorrow
2. Detect cancellations, substitutions and room changes
3. Push them through ntfy to the channel of the class and group
4. Groups X / Y / Z: each group only gets what concerns it
5. An evening message for tomorrow, only when something is different
6. More classes, with a QR code per class and group
7. Free hosting, checking about every 15 minutes on school days

## Stack (planned)

Java 21 / Spring Boot, ntfy for the push notifications. Running it should cost nothing.
