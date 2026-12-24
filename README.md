# Soccer Shot Tracker

Desktop application (Python, OpenCV) that watches a video of a soccer shooting session and reports every shot: goal or miss, where it crossed the goal, and how fast it was.

**Private source, public write-up.** This repository describes what the application does, how it works and what was measured. The source code is in a private repository. Proprietary software, see [ownership and permitted use](#ownership-and-permitted-use).

Version 3.10.0 · Python, OpenCV, NumPy · Windows and macOS · Jump to: [Measured results](#measured-results) · [How it works](#how-it-works) · [Limits](#limits) · [Demonstration](#source-code-and-demonstration)

![One real shot: the ball path in red from the kick to the goal and the detected finish as a green ring](docs/images/shot.jpg)

*One shot from a real 19-shot session: ball path (red) and detected finish (green ring), as the application drew them.*

**Result.** Scored against 369 shots I labelled by hand in 29 videos, with the starting ball clicked: 338 outcomes (92%) exactly right, and speed within a median 11.8% of my labelled speed. 27 of the 29 videos were also used to tune the analysis, so this is an in-sample result. On the 2 videos held out from tuning (25 shots), 22 of 25 outcomes were right (88%), a small sample. One facility, one iPhone, my own labels, not checked by anyone else. Details in [Measured results](#measured-results).

**What this shows**

- **Camera calibration.** Four clicked goal corners map the picture onto the goal plane, so in or out and placement are decided in metres. The phone's lens model was fitted to four tape measurements.
- **Measurement and validation.** Hand-labelled ground truth, a held-out set, and the in-sample limit stated next to every result.
- **Acceptance testing.** A pass/fail benchmark gate runs before any analysis change is accepted, backed by an automated test suite.

**My part.** I set the requirements, recorded and labelled every video, measured the facility and decide what ships. Five other coaches use it.

## Why I built it

I coach soccer and I am a mechanical engineering graduate. Players and coaches usually judge a shooting session by feel. I wanted numbers: how many shots went in, where they went, how hard they were hit, and how that changes from session to session. All it should need is a phone on a tripod.

## What it does

1. **You pick a video** recorded on a phone or camera, click the four corners of the goal and, if you can, click the ball before the first shot. Without that click the application estimates where the ball starts, and it finds fewer kicks (see [Measured results](#measured-results)).
2. **The application finds the kicks**, follows the ball and decides the outcome: goal or off target, and whether the ball hit a post or the crossbar (woodwork). A woodwork shot still counts as a goal or a miss, so the results show it as "woodwork - goal" or "woodwork - miss".
3. **You get the results**: a shot table, a map of the goal with every shot on it, the picture of each shot, a speed estimate and a PDF report for the player.
4. **The coach reviews.** The screen opens on the shots the application is least sure about, so checking a session takes minutes.

![Setup screen: the four goal corners clicked on the first frame and the estimated starting ball](docs/images/setup.png)

*Setup: the four goal corners are clicked, and the application estimates where the starting ball is.*

![Results screen for one real 19-shot session: each shot with its outcome, placement on the goal and speed, all marked for review](docs/images/results.png)

*Results screen for the same 19-shot session: automatic proposals before coach review.*

| Report for the player | Placement and coaching priorities |
|---|---|
| ![First page of the PDF session report: totals, conversion, average speed and a shot placement map](docs/images/report.png) | ![Second page of the PDF report: goal zones, speed per shot and training priorities](docs/images/report_breakdown.png) |

All screens and report pages are real output from one real session of mine (19 shots), analyzed automatically by version 3.10.0 and not corrected by hand.

There are three ways to analyze a recorded video: **Fully Automatic Analysis**, **Assisted review** (the application proposes, the coach corrects) and **Manual selection** (the coach marks everything; this is how I label ground truth). The home screen also has two **Live** modes: **Live Shot Tracker (new)**, which gives goal or miss 2 to 3 seconds after each kick, and the older **Live Real-Time Shot Tracker**. Both are experimental, see [Limits](#limits).

## How it works

```mermaid
flowchart TD
    A[Video from a phone] --> S[Sound track<br/>peaks]
    A --> B[Goal calibration<br/>four corners give the goal plane]
    B --> P[Camera position and starting ball<br/>from corners, distance and lens model, or a click]
    P --> M[Picture<br/>ball launch movement]
    S --> C[Kick detection<br/>sound and picture must agree]
    M --> C
    C --> D[Ball tracking<br/>from the kick to the goal]
    D --> W[Woodwork check<br/>break in the path and impact sound]
    S -.-> W
    W --> E[Outcome<br/>goal or miss]
    E --> F[Placement and speed<br/>position on the goal, distance over flight time]
    F --> G[Results screen and PDF report]
    G --> H[Coach review]
    classDef scored fill:#dbeafe,stroke:#2563eb,color:#191919
    class C,E,F scored
```

Shaded: the stages scored against my hand labels (kicks found, outcome, speed).

The steps below are in the order a video passes through them.

1. **Goal calibration.** The four clicked corners and the real goal size (7.32 × 2.44 m, or a measured goal) map positions in the picture onto the face of the goal. *Why:* in or out and placement are then decided in metres on the goal, not in pixels.
2. **Camera position.** From the goal corners, the shooting distance entered on the setup screen and a lens model of the phone (1x or 0.5x), the application estimates where the camera stands and where the starting ball should be. *Why:* the ball can then be found without a click.
3. **Kick detection.** Peaks in the sound track and the ball's launch movement in the picture are found separately and have to agree. *Why:* sound alone hears other bangs and the picture alone sees players moving; together they remove most false kicks.
4. **Ball tracking.** From each kick, the ball is followed frame by frame in the area between the shooter and the goal. Only positions that continue the same path and look like the same ball are kept. *Why:* it stops the track jumping to the kicker, a spare ball or the net.
5. **Woodwork.** Near a post or the crossbar, a break in the ball's path (a sudden slowdown or bounce back) and the sound of the impact are checked together. *Why:* post and crossbar shots are the easiest to get wrong, and one cue alone is not reliable.
6. **Outcome.** Goal or miss comes from where the ball first hits something near the goal and where it comes to rest, not only from the ball appearing inside the goal outline. *Why:* in a flat picture, a ball that goes wide can still look as if it is inside the goal.
7. **Placement and speed.** The point where the ball reaches the goal gives the zone. Speed is the shooting distance divided by the flight time. *Why:* the coach wants both, but the speed is an average and an estimate, not a radar reading.

## Measured results

I labelled 369 shots by hand in 29 videos (kick frame, outcome, placement, speed) and the application is scored against those labels on every change. The speed label is computed from my labels, not measured with a radar, so the speed row compares two estimates.

27 of the 29 videos (344 of the 369 shots) were also used to tune the analysis. The tables below are therefore an in-sample result (in-sample: the same videos were used to tune the analysis): they show how well the analysis fits the videos it was tuned on, not how it will do on new footage. The other two videos (25 shots) are held out and never used for tuning.

![Bar chart of outcomes exactly right. Ball clicked: older 80%, current 92%. No click: older 49%, current 82%. Held-out videos, ball clicked, current: 22 of 25, 88%, small sample](docs/images/benchmark.svg)

*Drawn from the tables below. Measured on 2026-11-18 against my own labels.*

**Starting ball clicked** (29 videos, 369 labelled shots)

| | Older analysis | Current analysis (3.10.0) |
|---|---|---|
| Kicks found | 359 | 367 |
| False kicks | 0 | 1 |
| Outcome exactly right | 294 (80%) | 338 (92%) |
| Speed, median difference to my labelled speed | 21.6% | 11.8% |

**No click at all** (same 369 shots; the application estimates where the ball starts)

| | Older analysis | Current analysis (3.10.0) |
|---|---|---|
| Kicks found | 224 | 328 |
| False kicks | 20 | 4 |
| Outcome exactly right | 180 (49%) | 301 (82%) |

**Held out from tuning** (2 videos, 25 shots, starting ball clicked, current analysis): 25 of 25 kicks found, 22 of 25 outcomes right (88%). 25 shots is a small sample.

All numbers are for the **Experimental analysis** setting, which the **Facility test** box on the setup screen also switches on. "Older analysis" is that setting without the New outcome engine; "current" is with it.

**Lens fit.** I fitted the phone's lens model to four tape measurements (tripod to the near post). Before the fit, the camera-distance estimate was 6-10% short on all four; after it, it is within 1% of the same four. That shows how well the fit matches the data it was made from. It has not been checked on new tape measurements.

## Limits

- Measured on my own computer against my own labels, on 2026-11-18. Nobody else has checked them.
- In-sample: 27 of the 29 videos were used for tuning. The only held-out result is 25 shots.
- All videos are from one indoor facility, filmed with an iPhone. Accuracy at other facilities, outdoors or with other cameras is not known.
- Speed is the shooting distance divided by the flight time: an average and an estimate, not a radar reading. The speed label is computed the same way from my labels.
- 31 of the 369 shots are still wrong with the current analysis, mostly goal and miss mixed up on shots near the posts. That is why the review step exists.
- The lens fit was checked only on the four measurements it was fitted to.
- The two Live modes have only been tested on recorded files, never on a real phone or microphone, and are not part of these numbers.

## Engineering approach

- **Ground truth.** Every change is checked against the 369 labelled shots before it is accepted.
- **A benchmark gate.** A new analysis option starts switched off. One command runs the benchmark without and with it and prints PASS or FAIL. It fails if:
  - any kick found without the new option is lost with it,
  - false kicks go up in any group of videos,
  - correct outcomes go down in any group,
  - any video errors or has a result on one side only.

  A verdict belongs to one committed version of the code. Options that do not pass stay off. Failed ideas are recorded too, with their numbers.
- **How a change is accepted.** An option that passes the gate can join the Experimental analysis. It becomes a default only when I decide. Before a release the full test suite runs and the release package is built and checked.
- **Automated tests.** Counted in the private repository on 2026-11-30: 953 tests in 91 files, covering the recorded-video analyzer, review and PDF report (68 files), the desktop screens, start-up and packaging (21), and small checks that run anywhere (2). The last full run on my computer passed all 953.
- **Continuous integration** is set up to run the tests on Ubuntu, Windows and macOS with Python 3.12, and on Windows with Python 3.14; on Linux the screen tests run on a virtual display, on Windows and macOS the double-click start files are checked too, and a separate job builds the release package. It is not running at the moment, so the latest results are from my own computer.
- **Stack.** About 31,000 lines of Python using OpenCV, NumPy, Pillow, ReportLab and Tk. No cloud service: the video never leaves the computer.

## Using it

1. Double-click the start file on Windows or macOS. The first start sets itself up; no commands to type.

   ![Home screen: analyze a recorded video, two experimental Live modes, and the list of recent sessions](docs/images/home.png)

   *Home screen. The Live modes are experimental and tested only on recorded files.*

2. Choose **Analyze a video**, click **Select video**, click the four goal corners, then **Confirm goal**. Click the starting ball if you can, then **Analyze video**.
3. Read the results on screen or open the PDF report. Earlier sessions are listed under **Recent sessions** on the home screen: **Open selected session** opens one again and **Open results folder** shows the saved files.

It runs on Windows and macOS with Python 3.11 to 3.14.

## Source code and demonstration

The source code is private. For a walkthrough of the code, a demonstration or access for review, contact [Andres Delascio on LinkedIn](https://www.linkedin.com/in/andres-delascio-6b577220a).

## Ownership and permitted use

Soccer Shot Tracker is developed by Andres Delascio for AD Training Co.
Original project software and documentation are proprietary. Viewing this repository
or a project demonstration does not grant permission to copy, modify, redistribute,
sell, or commercially use these materials. Written permission is required except
where applicable law permits otherwise. See [the proprietary notice](LICENSE).

Third-party components retain their own licences. Athlete recordings and personal
data remain subject to their owners' rights and applicable permissions.
For licensing or collaboration inquiries, contact [Andres Delascio on LinkedIn](https://www.linkedin.com/in/andres-delascio-6b577220a).
