<html><head></head><body><h1>Toasty Travel Tools Wiki</h1>
<p><strong>Toasty Travel Tools</strong> is an Android app for booking campsites through lotteries. Anyone can browse campsites, join a campsite's lottery and, if they win, claim a spot. Anyone can also list their own campsite and manage it: edit it, run lotteries, see bookings and message guests. Admins get extra moderation tools.</p>
<p>Think <em>Airbnb for browsing, Instagram for ownership</em>: there are no separate modes. Everyone uses the same app, and owner tools appear on the campsites you listed.</p>
<p>Built for <strong>CMPUT 301 (Fall 2026)</strong> by team <strong>Toasty</strong>.</p>
<hr>
<h2>Wiki contents</h2>
<h3>Design</h3>

Page | What's in it
-- | --
[[CRC cards]] | Class-Responsibility-Collaborator cards for the main classes
[[UML Diagram]] | Original UML class diagram
[[UML Final Product]] | UML class diagram of the final app


<hr>
<h2>Quick links</h2>
<ul>
<li><a href="https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools">Repository</a></li>
<li><a href="https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/issues">Issues</a></li>
<li><a href="https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/pulls">Pull requests</a></li>
<li><a href="https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/projects">Projects board</a></li>
<li><a href="https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/actions">CI runs</a></li>
</ul>
<p><em>Licensed under the Apache License 2.0.</em></p></body></html># Toasty Travel Tools Wiki

**Toasty Travel Tools** is an Android app for booking campsites through lotteries. Anyone can browse campsites, join a campsite's lottery and, if they win, claim a spot. Anyone can also list their own campsite and manage it: edit it, run lotteries, see bookings and message guests. Admins get extra moderation tools.

Think *Airbnb for browsing, Instagram for ownership*: there are no separate modes. Everyone uses the same app, and owner tools appear on the campsites you listed.

Built for **CMPUT 301 (Fall 2026)** by team **Toasty**.

---

## Wiki contents

### Design
| Page | What's in it |
|---|---|
| [[CRC cards]] | Class-Responsibility-Collaborator cards for the main classes |
| [[UML Diagram]] | Original UML class diagram |
| [[UML Final Product]] | UML class diagram of the final app |

### Storyboards & UI mockups
| Page | What's in it |
|---|---|
| [[Storyboards and UI mockups User ‐ Final Checkpoint]] | Guest/user flows for the final checkpoint |
| [[Storyboards and UI mockups User]] | Guest/user flows |
| [[Storyboards and UI mockups Owners]] | Campsite owner flows |
| [[Storyboards and UI mockups Admin]] | Admin moderation flows |
| [[Storyboards and UI mockups User (OLD)]] | Earlier version of the user flows, kept for reference |

### Process
| Page | What's in it |
|---|---|
| [[Meeting Minutes]] | Notes and decisions from team meetings |
| [[Part 3 AI Usage]] | How AI tools were used during Part 3 |

---

## Features at a glance

- **Explore** – every campsite is listed on launch. Search by name, description, location or tag, or filter by location, date, guests and tags.
- **Campsite details** – photos, rating, max guests, description and reviews. Join or leave an active lottery, and rate campsites you've stayed at.
- **Lotteries** – winners are drawn automatically when registration ends. Winners pick their dates in Reservations (or decline) and get a notification if notifications are on.
- **Reservations** – active and past stays; cancel, download a CSV confirmation, and message the owner.
- **List a campsite** – from Explore or Profile; you become the campsite's owner.
- **Owner tools** – Edit, Delete, Create lottery and View bookings on campsites you own.
- **Profile** – your info and photo, notification setting, My campsites, and bookings for your campsites (with guest messaging).
- **Admin tools** – manage campsites, user profiles, uploaded images and reviews.

---

## Tech stack

| | |
|---|---|
| Language | Kotlin 2.2 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Backend | Firebase Cloud Firestore & Firebase Storage |
| Images | Coil |
| Build | Gradle (Kotlin DSL), Android Gradle Plugin 9.4 |
| Android | minSdk 24, targetSdk 37 |

---

## Quick start

**Requirements:** a recent Android Studio, JDK 17, and an emulator or device on Android 7.0 (API 24)+.

1. Clone the repo and open the **`ToastyTravelTools/`** folder in Android Studio (that folder is the Gradle project, not the repo root).
2. Let Gradle sync.
3. Run the `app` configuration on an emulator or device.

```bash
cd ToastyTravelTools
./gradlew assembleDebug               # build the debug APK
./gradlew installDebug                # install on a connected device/emulator
./gradlew testDebugUnitTest           # unit tests
./gradlew connectedDebugAndroidTest   # Compose UI tests (needs emulator/device)
```

Full setup, architecture, Firestore schema and navigation routes are documented in the [[README](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools#readme)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools#readme).

---

## How it works (in brief)

- **Identity** – no login. A user is identified by their device's `ANDROID_ID` (`deviceId`), and their profile is stored at `entrants/{deviceId}`.
- **Ownership** – a campsite belongs to you when `campsite.ownerId == deviceId`.
- **Admins** – a profile is an admin when `entrants/{deviceId}.role` is `"admin"`, set manually in the Firebase console.
- **Architecture** – `model/` (data classes), `controller/` (Firestore/Storage repositories), `view/` (Compose screens, navigation, theme and shared components).
- **CI** – GitHub Actions builds the debug APK and runs unit tests on every push to `main` and on pull requests.

---

## Team Toasty

| GitHub |
|---|
| [[EshaanKalra](https://github.com/EshaanKalra)](https://github.com/EshaanKalra) |
| [[boscochann](https://github.com/boscochann)](https://github.com/boscochann) |
| [[jjk5](https://github.com/jjk5)](https://github.com/jjk5) |
| [[jxec](https://github.com/jxec)](https://github.com/jxec) |
| [[Benjamin-He123](https://github.com/Benjamin-He123)](https://github.com/Benjamin-He123) |
| [[llasitha](https://github.com/llasitha)](https://github.com/llasitha) |

---

## Quick links

- [[Repository](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools)
- [[Issues](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/issues)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/issues)
- [[Pull requests](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/pulls)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/pulls)
- [[Projects board](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/projects)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/projects)
- [[CI runs](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/actions)](https://github.com/CMPUT-301-toasty/CMPUT301F26Toasty-Travel-Tools/actions)

*Licensed under the Apache License 2.0.*