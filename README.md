<div align="center">

<img src="docs/assets/banner.png" alt="Gym Tracker for Beginners: UX case study" width="100%">

<br>

**[▶ Try the high-fidelity prototype](https://www.figma.com/proto/bhNfGr7xLD83PZFy8pxLTc/Gym-Tracker-App-for-Beginners-%E2%80%93-Assignment-3--Adonay-Gebrewold-?node-id=1-79&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A79&show-proto-sidebar=1)**
&nbsp;·&nbsp; [Figma file](https://www.figma.com/design/bhNfGr7xLD83PZFy8pxLTc)
&nbsp;·&nbsp; [Take the usability test](https://t.maze.co/625322984)
<br>
[Assignment 1 (PDF)](docs/research/Assignment_1_Research_and_Personas.pdf)
&nbsp;·&nbsp; [Assignment 2 (PDF)](docs/design/Assignment_2_Process_Flows_and_Wireframes.pdf)
&nbsp;·&nbsp; [Assignment 3 (PDF)](docs/prototype/Assignment_3_Prototype_and_Evaluation.pdf)

<sub>User Interface and Interaction Design · Faculty of Informatics and Digital Technologies, University of Rijeka · 2026</sub>

</div>

---

## The problem

I go to the gym, but for a long time I wasn't consistent. I had no plan, I didn't know what to train, and most apps either just recorded what I did or asked for money before they helped.

The data says I'm not alone. Fitness apps keep only **about 3 to 8% of their users after 30 days**, and most people quit in the first weeks, long before a habit forms.

So this project asks one question:

> **What would a gym app look like if it were built for the first six months, not for people who already know what they're doing?**

<br>

<div align="center">
<img src="docs/assets/prototype.gif" alt="Click-through of the prototype: welcome, onboarding, today, logging a set, progress" width="420">
<br>
<sub>A beginner's first session in the Assignment 2 wireframes, from the welcome screen to the progress tab. <a href="https://www.figma.com/proto/vxiGwUDEIOBVLBz524HMcT/Gym-Tracker-Assignment-2?node-id=10-245&starting-point-node-id=10-245&scaling=scale-down">Click through the wireframes in Figma →</a></sub>
</div>

<br>

## How it came together

<img src="docs/assets/process.png" alt="Process: market, audit, survey, personas, flows, wireframes, prototype" width="100%">

| | Assignment | What's inside |
|---|---|---|
| 🔎 | **[1. Research and personas](docs/research/Assignment_1_Research_and_Personas.pdf)** | Market analysis, a competitive audit of Hevy, Strong and Fitbod, a 15-person survey, and 3 personas |
| 🧭 | **[2. Process flows and wireframes](docs/design/Assignment_2_Process_Flows_and_Wireframes.pdf)** | 5 process flows with every failure path, 40 wireframes, a Nielsen heuristic check, and a Figma click-through |
| 🎨 | **[3. High-fidelity prototype and testing](docs/prototype/Assignment_3_Prototype_and_Evaluation.pdf)** | 40 high-fidelity screens from one design system, a linked Figma prototype, a remote usability test in Maze, SUS, a heuristic and contrast check, and a v2 of the screens with problems |

---

## 🔎 Assignment 1: Research

### What the survey said

I surveyed 15 people about how they train, what they track and what annoys them in gym apps. Four numbers shaped everything that came after:

<img src="docs/assets/stats.png" alt="Key survey findings" width="100%">

### What I saw in other apps

I installed the three apps a beginner would most likely find, made new accounts, and went through the first launch myself.

<img src="docs/assets/competitors.png" alt="Competitive audit of Hevy, Strong and Fitbod with my own screenshots" width="100%">

The gap wasn't "no guidance anywhere". It was that **no free app starts from today's workout** and supports the habit in plain language.

### Who I'm designing for

The survey answers grouped into three clear patterns. Ivana comes first: hers is the largest beginner group, and her problem (staying consistent) is exactly what the retention data points to.

<img src="docs/assets/personas.png" alt="Personas: Ivana, Dawit and Marco" width="100%">

<sub>Personas are illustrative composites. The counts come from the survey.</sub>

---

## 🧭 Assignment 2: Process flows and wireframes

### The big picture

Every flow meets at one screen: **Today (A4)**. A new user reaches it through onboarding, a returning user lands on it, and every other flow starts there and comes back.

<div align="center">
<img src="docs/design/process-flows/overview.png" alt="How the five flows connect through Today" width="85%">
</div>

### Rules I kept to in every screen

- **One main action per screen.** The dark button at the bottom, where the thumb is.
- **Plain words.** If a gym word can't be avoided (set, rep, rest), it's explained in one line on the same screen.
- **No dead ends.** Every failure path ends somewhere useful. No screen only says "Error".
- **Nothing is lost by accident.** Finishing early saves the workout, discarding asks twice.
- **No ads, and nothing in the free core is locked.**
- **A calm tone.** Missed days never use guilt, red crosses or "you lost your streak".

### The five flows

Each flow has a process diagram, the main path as wireframes, and its branches: what happens when things go wrong. Open any flow to see it.

<details>
<summary><b>Flow 1 · Overall app flow</b> &nbsp;<sub>A1–A7 · welcome, log in, Today, week plan, profile</sub></summary>

<br>

The map of the app. It checks whether you're logged in, sends new users to onboarding and returning users straight to Today, and covers a wrong password, a forgotten password and an accidental log-out.

<img src="docs/design/process-flows/flow1.png" alt="Flow 1 process flow" width="60%">

<img src="docs/design/wireframes/flow1_main.png" alt="Flow 1 wireframes, main path" width="100%">
<img src="docs/design/wireframes/flow1_branches.png" alt="Flow 1 wireframes, branches" width="100%">

</details>

<details>
<summary><b>Flow 2 · Onboarding and first plan</b> &nbsp;<sub>O1–O9 · six short questions to a finished plan</sub></summary>

<br>

Six short questions turn a new user into someone with a ready plan: goal, experience, guided or own plan, training days, where you train, and a reminder time. **No paywall and no account are needed** before the first workout. Marco can skip the guided parts.

<img src="docs/design/process-flows/flow2.png" alt="Flow 2 process flow" width="60%">

<img src="docs/design/wireframes/flow2_main.png" alt="Flow 2 wireframes, main path" width="100%">
<img src="docs/design/wireframes/flow2_branches.png" alt="Flow 2 wireframes, branches" width="100%">

</details>

<details>
<summary><b>Flow 3 · Today's workout and logging</b> &nbsp;<sub>W1–W8 · overview, log a set, rest, summary</sub></summary>

<br>

The flow people use most. Each exercise shows last time's weight, and a 15-second clip with steps for anyone unsure, like Dawit. A busy machine can be swapped, and finishing early still saves the session.

<img src="docs/design/process-flows/flow3.png" alt="Flow 3 process flow" width="60%">

<img src="docs/design/wireframes/flow3_main.png" alt="Flow 3 wireframes, main path" width="100%">
<img src="docs/design/wireframes/flow3_branches.png" alt="Flow 3 wireframes, branches" width="100%">

</details>

<details>
<summary><b>Flow 4 · Staying on track</b> &nbsp;<sub>H1–H9 · reminders, missed workouts, weekly streak</sub></summary>

<br>

Built for Ivana. Her quote was "I start strong on Monday, then miss two sessions and just stop", so **the streak counts weeks, not days**. A missed workout leads to a calm way back, a lighter week if needed, and a "welcome back" screen instead of a broken streak.

<img src="docs/design/process-flows/flow4.png" alt="Flow 4 process flow" width="60%">

<img src="docs/design/wireframes/flow4_main.png" alt="Flow 4 wireframes, main path" width="100%">
<img src="docs/design/wireframes/flow4_branches.png" alt="Flow 4 wireframes, branches" width="100%">

</details>

<details>
<summary><b>Flow 5 · Progress and next steps</b> &nbsp;<sub>P1–P7 · charts, history, weekly check-in, optional Plus</sub></summary>

<br>

Built mostly for Marco. A progress tab with exercise charts and history, a weekly check-in ("How did it feel?") that can suggest a small change to the plan, and what happens when a plan is finished. The optional Plus tier is here, and the free core never depends on it.

<img src="docs/design/process-flows/flow5a.png" alt="Flow 5 process flow, part 1" width="60%">
<img src="docs/design/process-flows/flow5b.png" alt="Flow 5 process flow, part 2" width="45%">

<img src="docs/design/wireframes/flow5_main.png" alt="Flow 5 wireframes, main path" width="100%">
<img src="docs/design/wireframes/flow5_branches.png" alt="Flow 5 wireframes, branches" width="100%">

</details>

### All 40 screens

<img src="docs/assets/gallery.png" alt="All 40 wireframe screens" width="100%">

Every screen has an ID (**A** app, **O** onboarding, **W** workout, **H** habit, **P** progress). The same ID appears in the flow diagram, on the wireframe, in the report's screen directory and in Figma, so any screen can be traced back to a finding from the research.

### In Figma

| | Link |
|---|---|
| ▶️ **Clickable prototype**: 121 links, 5 starting points | [Open prototype](https://www.figma.com/proto/vxiGwUDEIOBVLBz524HMcT/Gym-Tracker-Assignment-2?node-id=10-245&starting-point-node-id=10-245&scaling=scale-down) |
| 🧭 **Process flows**: overview and all five flows | [Open in Figma](https://www.figma.com/design/vxiGwUDEIOBVLBz524HMcT/Gym-Tracker-Assignment-2?node-id=10-2) |
| 📱 **Wireframes**: all 40 screens, one section per flow | [Open in Figma](https://www.figma.com/design/vxiGwUDEIOBVLBz524HMcT/Gym-Tracker-Assignment-2?node-id=10-3) |
| 🗺️ **Whole project**: each flow next to its wireframes | [Open in Figma](https://www.figma.com/design/vxiGwUDEIOBVLBz524HMcT/Gym-Tracker-Assignment-2?node-id=0-1) |

## 🎨 Assignment 3: High-fidelity prototype and testing

### From wireframes to real screens

I kept everything from Assignment 2: the same five flows, the same 40 screens and the same screen IDs. First I designed four screens in high fidelity to decide the look, then turned the colours, text styles and repeated parts into a small design system (18 colour styles, 12 text styles, 12 components) and built every other screen from it.

<img src="docs/assets/hifi-gallery.png" alt="All 40 high-fidelity screens" width="100%">

<details>
<summary><b>The five flows in high fidelity</b></summary>

<br>

<img src="docs/prototype/mockups/flow1.png" alt="Flow 1 mockups" width="100%">
<img src="docs/prototype/mockups/flow2.png" alt="Flow 2 mockups" width="100%">
<img src="docs/prototype/mockups/flow3.png" alt="Flow 3 mockups" width="100%">
<img src="docs/prototype/mockups/flow4.png" alt="Flow 4 mockups" width="100%">
<img src="docs/prototype/mockups/flow5.png" alt="Flow 5 mockups" width="100%">

</details>

### How I tested it

An unmoderated remote test in **Maze**: eight tasks taken from the personas, an ease question after each task, and the System Usability Scale (SUS) at the end. I shared the link in a student group. 13 people opened it, **8 started the tasks and 6 finished everything**. The test is still open: [try it yourself](https://t.maze.co/625322984).

### What it showed

| | Result |
|---|---|
| ✅ Task success | **92%** (48 of 52 tasks) |
| 🙂 Average ease | **6.3 / 7** |
| 📊 SUS score | **86.7** (the average app scores about 68) |

<img src="docs/assets/results-tasks.png" alt="Success rate and ease per task" width="100%">
<img src="docs/assets/results-sus.png" alt="SUS score per participant" width="100%">

The screens themselves worked: once people found the right screen, they knew what to do. The real problems were all about **finding the way**. The clearest one was on the account screen (O8), where most people created an account even though they didn't have to.

<img src="docs/assets/clicks-o8.png" alt="Where participants tapped on the account screen O8" width="55%">

### What I changed (v2)

Every problem got a severity rating, and the serious ones got a new version of the screen, linked into the prototype:

- **O8 and W8:** starting is now the main action ("Start my first week", no account needed). Signing up moved to its own screen (O8b), and saving progress is offered again on W8, after the first workout.
- **W3:** the video card is now the way to "How to do it", Finish moved to the top bar, and Swap is a real button.
- **P1:** the exercises are at the top, with a hint and a chevron on every row, so they look tappable.
- **A5:** the Plan tab shows the reminder time, one tap away from the reminder settings.

<img src="docs/assets/before-after-o8.png" alt="O8 before and after testing" width="70%">
<img src="docs/assets/before-after-w3.png" alt="W3 before and after testing" width="48%">

I also checked the design against Nielsen's ten heuristics and the WCAG 2.1 contrast rules. Two text colours (small orange links and the light grey hints) were too light, so I fixed them in the design system, which updated every screen at once.

---

## Roadmap

This repo grows the way a real product does: research first, then design, then a working app, then the polished UI.

| Phase | What | Status |
|---|---|---|
| 1 | **Research**: market, competitive audit, survey, personas (Assignment 1) | ✅ Done |
| 2 | **Design**: 5 process flows, 40 wireframes, Figma click-through (Assignment 2) | ✅ Done |
| 3 | **Backend**: Django REST Framework + PostgreSQL, one module per flow | ⏳ Next |
| 4 | **Frontend**: React + TypeScript app, built in wireframe style first | ⏳ Planned |
| 5 | **Ship**: live demo, end-to-end tests that click through the 5 flows | ⏳ Planned |
| 6 | **High-fidelity UI** from Assignment 3, with the usability-test fixes | 🎨 Designed in Figma, ⏳ to build |

## What the test answered

The questions I left open in Assignment 2, and what the test said:

- **Do beginners find How to do it on the exercise screen?** Mostly, but not easily. That's why W3 changed in v2.
- **Does a weekly streak feel fair?** Everyone found the missed-workout path and nobody asked for a daily streak, but real use over several weeks would show more.
- **Do people answer "How did it feel?" often enough?** and **Is the Plus price acceptable?** A prototype can't answer these, so they stay open for the real app.

## What I learned

- **Start from the failure paths.** Asking "what if this goes wrong?" at every step produced many of the 40 screens, and they're the ones that decide whether a beginner comes back.
- **A small survey still changes decisions.** "5 of 7 beginners" is not statistics, but it was enough to move the whole app around one home screen and a weekly streak.
- **Watch what people do, not only what they say.** The comments were very positive, but the tap data showed where people got lost.
- **Tracing beats arguing.** Giving every screen an ID linked to a finding made every design choice easy to explain.

## Repository

```
├── docs/
│   ├── research/        Assignment 1 report (PDF + Word)
│   ├── design/          Assignment 2 report, flow diagrams (SVG + PNG), wireframe boards
│   ├── prototype/       Assignment 3 report (PDF + Word), high-fidelity mockups per flow
│   └── assets/          Images used in this README, plus every screen as its own PNG
├── backend/             Django REST API          (coming in phase 3)
└── frontend/            React + TypeScript app   (coming in phase 4)
```

---

<div align="center">

**Adonay Samson Gebrewold**
<br>
<sub>Computer Science student, University of Messina · exchange at the University of Rijeka</sub>
<br>
<sub>Course: User Interface and Interaction Design · Prof. Sanja Čandrlić · TA Ivona Franković Lučić</sub>

</div>
