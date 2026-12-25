# Gym: a workout companion with a 3D figure

A phone app for someone who trains by a fixed plan. It answers three questions in the gym: what to do now, how to do it right, and whether it is working.
One 3D figure ties it together: it performs the exercise, shows which muscles work, and lights up with the week's load.

> The working repository is private. The plan, weights and body data on the screenshots are made up. The interface is in Ukrainian.

| Today | Logging a set | Rest |
|---|---|---|
| ![Today: muscle readiness and the start button](docs/screens/today.png) | ![Logging a set: weight and reps](docs/screens/set.png) | ![Rest timer](docs/screens/rest.png) |

## What it does

- **Today**: which muscles have recovered and what is planned. "Tired" removes one set from each exercise; "In pain" removes the exercises that load that spot.
- **Workout**: weight and reps are filled in from last time, one tap saves the set and starts the rest timer. If a machine is busy, the exercise moves to later.
- **Technique**: 15 animated exercises with camera angles, cues for each phase of the movement and highlighted muscles.
- **Progress**: sets per muscle against a weekly target, a calendar with missed days, membership costs.
- **Body and food**: weight trend, waist, and meals typed as plain text, like "200 g chicken, 2 eggs".

| Technique | Week | Calendar |
|---|---|---|
| ![Seated row with highlighted back muscles](docs/screens/exercise.png) | ![Sets per muscle this week](docs/screens/week.png) | ![Workout calendar](docs/screens/calendar.png) |

## Advice you can check

Every suggestion comes from a rule the user can read, and the user decides.

- All sets at the top of the rep range: suggest the smallest weight step. Otherwise the weight stays.
- A muscle counts as recovered 48 hours after training. This is a simplification, not a measurement, and the project docs say so.
- No calorie target for weight loss for people under 18 or already underweight; the app explains why.
- If the food parser does not know a product, it asks instead of guessing.

| Plan | Body | Food |
|---|---|---|
| ![Workout plan](docs/screens/plan.png) | ![Weight trend](docs/screens/body.png) | ![Food log](docs/screens/food.png) |

## How it is built

```mermaid
flowchart LR
  subgraph Phone
    UI[Screens] --> R[Rules<br/>pure functions]
    UI --> S3[3D scene<br/>three.js]
    UI --> L[(Local storage)]
    SW[Service worker<br/>offline cache]
  end
  L -- changed fields only --> API[Python server]
  API --> DB[(SQLite)]
```

- **Front end**: plain JavaScript modules built into a single HTML file of about 120 KB. The 3D scene loads separately, so the log works even if it does not.
- **Server**: Python standard library and SQLite, no dependencies. One container with a read-only file system, no extra privileges and a 128 MB memory limit.
- **Offline first**: sets are saved on the phone and sent when the connection returns. After a workout the app reads the data back from the server before it says "saved on the server".

## Problems worth telling about

**Sets that disappeared.** The phone used to send the whole day at once, so a second device with an older copy could erase newer sets.
Now it sends only the changed fields and the server merges them in one transaction. An older server rejects this request instead of damaging the day.

**The update that broke the phone.** After a release, an old service worker kept redirecting the phone to an address that did not exist: no 3D, no images.
On a desktop it all worked. The app now lives at a single address, and a test installs older versions from git history and upgrades each one to the current build.

**Muscles on a moving body.** The free anatomical model has accurate muscles but no skeleton to animate. The free human model has a skeleton but no muscles.
I mapped each point of the moving body to the nearest muscle in the anatomical model, so the highlight follows the skin as the figure moves.

## Testing

Unit tests cover the rules, storage and server. End-to-end tests run full workouts in Chrome against the real server with a temporary database:
lost connection, a workout logged for another day, a database restored from backup, upgrades from old versions, and screens from 320 px wide.

## Status

A web app (PWA) in early use by one person. The next step is a native iPhone app.

## Stack

JavaScript · three.js · Python · SQLite · Docker · PWA

## Credits

- Anatomy: [BodyParts3D](https://lifesciencedb.jp/bp3d/), © The Database Center for Life Science, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), via [Somakine](https://github.com/ivershuo/somakine), modified.
- Body model: [MakeHuman](https://github.com/makehumancommunity/makehuman), CC0.
- 3D engine: [three.js](https://threejs.org/), MIT.
