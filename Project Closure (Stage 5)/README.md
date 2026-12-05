# Kaboom! Final Project Report

**Team:** Shahd · Gheed · Noura · Lama  
**Date:** December 5, 2026

## Table of contents

- [Project overview](#project-overview)
- [Results summary](#results-summary)
- [Technical recap](#technical-recap)
- [Challenges](#challenges)
- [Lessons learned](#lessons-learned)
- [Team retrospective highlights](#team-retrospective-highlights)
- [Conclusion and future recommendations](#conclusion-and-future-recommendations)

## Project overview

Kaboom! pairs Sparky, a desktop robot, with a mobile app to help students stay focused during study sessions. Sparky watches the user through a camera, reacts with facial expressions, and completed sessions earn XP and coins.

**The problem.** Students lose focus to phones and distractions, and timer apps are easy to ignore. A physical companion that reacts in real time makes focus visible and gives a reason to finish a session.

**How it works.**

1. The user starts a focus session in the Flutter app and picks a target duration.
2. The robot, a Raspberry Pi 4 with a camera, uses computer vision to read face presence, eye state and head orientation.
3. Those signals become one of three states: `FOCUSED`, `DISTRACTED` or `AWAY`.
4. The robot's small front screen shows a matching facial expression; when the backend sets its explosion flag, the robot shows its signature "exploded" face.
5. Completed sessions earn XP or coins, spent in the shop on clothes and accessories for the robot.

**Team.** Four members:

| Member | Role |
| --- | --- |
| Shahd | Frontend and computer vision |
| Gheed | Frontend and robot hardware |
| Noura | Backend and database |
| Lama | Backend and testing |

## Results summary

**The MVP achieved 16 of the 19 features planned in the Project Charter (84%).**

The team delivered a working three-part system: a Spring Boot backend, a Flutter app and a Raspberry Pi robot running focus detection. The table compares the MVP scope set in planning with what shipped.

| MVP goal | Delivered as | Status |
| --- | --- | --- |
| User accounts | Register and login endpoints under `/api/v1` | ✅ Delivered |
| Focus sessions | Start a session with a target duration from the app | ✅ Delivered |
| Focus detection | CV on the Pi: face presence, eye state, head orientation to `FOCUSED` / `DISTRACTED` / `AWAY` | ✅ Delivered |
| Real-time robot link | Pi sends focus-state events over WebSocket, moved to STOMP | ✅ Delivered |
| Robot expressions | Faces on the front screen, including the exploded face | ✅ Delivered |
| Rewards | XP and coins for completed sessions | ✅ Delivered |
| Shop and customization | Products, purchases, admin product management | ✅ Delivered |
| Robot body | 3D-printed enclosure with front screen and camera | 🟡 Partial |
| API documentation | Swagger UI via springdoc, global error handling with HTTP statuses | ✅ Delivered |
| Automated tests | JUnit + Testcontainers (MySQL) suite over auth, users, purchases, sessions, shop admin | ✅ Delivered |

## Technical recap

All traffic runs through one Spring Boot backend: the Flutter app uses REST, and the robot uses STOMP over WebSocket for real-time focus events. The app and the robot never talk directly; the backend relays everything.

```mermaid
flowchart LR
    App["Flutter mobile app<br/>Login and profile<br/>Start focus sessions<br/>XP, coins and rewards<br/>Shop for robot items"]
    Backend["Spring Boot backend<br/>REST API at /api/v1<br/>Auth: register, login<br/>Focus sessions<br/>Shop, purchases, admin<br/>STOMP message broker<br/>Global error handling<br/>Swagger docs (springdoc)"]
    Robot["Sparky: Raspberry Pi 4<br/>Camera + computer vision<br/>FOCUSED / DISTRACTED / AWAY<br/>Screen: facial expressions"]
    DB[("MySQL database")]

    App <-->|"REST / HTTPS"| Backend
    Backend <-->|"STOMP / WebSocket"| Robot
    Backend --> DB
```

**Key design decisions**

| Decision | Why |
| --- | --- |
| Spring Boot REST API, JSON over HTTPS, base path `/api/v1` | Chosen partly to learn a new stack; versioned path keeps room for changes |
| Robot talks only to the backend | One source of truth for sessions and rewards; the app and robot stay independent |
| STOMP over WebSocket for robot events | Structured, topic-based real-time messages instead of raw socket frames |
| Global exception handling | Every client gets consistent error bodies and correct HTTP status codes |
| Swagger (springdoc) | Live API contract shared by the app and robot developers |
| JUnit + Testcontainers (MySQL) | Integration tests against a real database, repeatable on any machine |

## Challenges

The hardest problems sat at the boundaries between the three parts of the system, not inside any one of them.

| Challenge | Impact | How the team handled it |
| --- | --- | --- |
| Real-time messaging between robot and backend | Raw WebSocket messages had no routing or structure, so focus events were hard to direct to the right session | Switched to STOMP over WebSocket for topic-based, structured messaging |
| Turning CV signals into reliable states | Blinks, glances and lighting changes can flip a user between `FOCUSED` and `DISTRACTED` | The robot only switches to `DISTRACTED` or `AWAY` after the signal lasts a few seconds, so blinks and quick glances are ignored |
| Three clients, one API | The Flutter app, the Pi and the admin flows all depend on the same `/api/v1` contract | Swagger (springdoc) docs as the shared contract, plus consistent error responses through global exception handling |
| Testing against a real database | Mocks hid bugs in queries and transactions | JUnit integration tests running on a real MySQL instance through Testcontainers |
| Hardware on a student timeline | Robot body design and printing started late; only the face existed in Figma | Kept the MVP body simple: a static 3D-printed shell, no moving parts |

## Lessons learned

The biggest lesson: agree on the interfaces between parts early, because that is where an IoT project breaks.

### Technical

- Integration tests on a real database catch what unit tests with mocks miss, and Testcontainers makes them repeatable on any machine.
- API documentation is a team tool, not paperwork: Swagger let the mobile and robot work proceed without waiting on the backend developers.
- Computer vision needs tuning against real users in real lighting, not just a demo setup.

### Process

- Hardware has long lead times. Design and print the physical parts early, in parallel with software.
- A small, firm MVP scope (a static robot rather than a moving one) is what made a working demo possible.
- Weekly sprints kept the work organized: each week started with a clear set of tasks, so everyone knew what to deliver before the next sprint.

### Teamwork

- Work was split across the stack, two people per side: Shahd and Gheed shared the Flutter frontend, with Shahd also building the computer vision and Gheed the robot hardware; Noura and Lama shared the backend, with Noura owning the database and Lama the testing. Decisions were made together in sprint meetings, and a WhatsApp group kept everyone in touch between them.

## Team retrospective highlights

| Went well | Didn't go well | Try next time |
| --- | --- | --- |
| Clear split between backend, app and robot work | Late start on hardware | Hardware spike in week 1 |
| Swagger kept everyone on the same API | | |
| Fun identity: stickers, exploded face | | |

### Action items for future projects

- [ ] Start hardware design and 3D printing in week 1, alongside the software (Gheed)
- [ ] Agree on API endpoints and the robot messaging protocol before coding starts (Noura and Lama)
- [ ] Test computer vision with real users and lighting early, not just before the demo (Shahd)

### Team performance

- **Delivery against plan:** Good. We delivered the core loop of sessions, focus detection, robot reactions and rewards, though hardware started later than planned.
- **Collaboration:** Strong. Splitting the work two people per side of the stack meant no part depended on one person.
- **Communication:** Strong. Sprint meetings for decisions and a WhatsApp group in between kept everyone in sync.

## Conclusion and future recommendations

Kaboom! shows that a low-cost robot, a mobile app and a well-documented backend can turn focus into something visible and rewarding. The MVP proves the full loop: start a session, detect focus, react on the robot, and reward the user.

### Recommended next steps

1. Improve detection accuracy with smoothing over time and per-user calibration.
2. Add session history and focus analytics in the app, such as focus time per day and most common distractions.
3. Run a short user study with students to measure whether the robot actually extends focus time.
4. Refine the robot body for durability and easier assembly.
5. Add social features, such as shared focus sessions or friend leaderboards.
6. Make robot setup easier: the app will share the phone's Wi-Fi details with Sparky over Bluetooth, so the robot connects to the network by itself.
