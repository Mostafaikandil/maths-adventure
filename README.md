# Maths Adventure

A free, browser-based maths practice game designed primarily for **Year 3 children (ages 7–8)**, with progressively harder challenges to build confidence, fluency and independent problem-solving.

Maths Adventure combines traditional written arithmetic, times-tables practice and real-world story problems in a colourful, child-friendly game with achievements, encouraging feedback and progress tracking.

## Play

**[Play Maths Adventure](https://mostafaikandil.github.io/maths-adventure/)**

Open the game in any modern browser on a computer, tablet or phone. No installation or personal account is required for normal maths practice.

On a phone or tablet, you can add the website to your Home screen for convenient access:

- **iPhone/iPad (Safari):** Share → Add to Home Screen.
- **Android (Chrome):** Menu → Add to Home screen.

## Learning modules

| Module | Levels | Focus |
|---|---:|---|
| Addition | 4 | Two- and three-digit addition, with and without carrying |
| Subtraction | 4 | Two- and three-digit subtraction, with and without borrowing |
| Mixed arithmetic | 4 | Addition and subtraction presented in the same round |
| Times tables | 5 | Multiplication facts from 1 to 12, with practice and timed challenges |
| Story problems | 5 | Applying maths to everyday situations, including multi-step problems |

### Addition, subtraction and mixed arithmetic

- Four progressively harder levels in each module, from two-digit sums to three-digit calculations involving carrying or borrowing across hundreds.
- 25 randomly generated questions per round, without repeated sums within that round.
- Pass with **20 out of 25** correct answers to unlock the next level.
- Vertical sum layout, similar to written classroom work.
- On-screen keypad with Enter and Backspace. Enter digits from the ones column first, then tens and hundreds.

### Times tables

Build multiplication fluency through five levels that gradually introduce all tables from 1 to 12.

| Level | Tables covered | Questions |
|---|---|---:|
| 1 | 1, 2, 5 and 10 | 20 |
| 2 | Adds 3 and 4 | 25 |
| 3 | Adds 8 | 30 |
| 4 | Adds 6, 7 and 9 | 35 |
| 5 | Adds 11 and 12 | 40 |

Choose a practice mode or an increasingly challenging speed:

| Mode | Time per question |
|---|---|
| 🌱 Practice | No timer |
| 🐢 Turtle | 20 seconds |
| 🐰 Rabbit | 12 seconds |
| 🐆 Cheetah | 8 seconds |

- Score at least **90%** to pass a timed level.
- Pass all five levels at the current speed to unlock the next speed.
- Explore an interactive multiplication reference chart for tables 1–12.
- Revisit difficult facts using **Practise my tricky facts**, which focuses on previous mistakes and timed-out answers.
- Untimed practice is designed for learning and does not award medals or unlock levels.

### Story problems

Five levels develop mathematical reasoning by encouraging children to read, identify relevant information, choose an operation and check their answer.

| Level | Topic | Questions |
|---|---|---:|
| 1 | Add and take away — one-step addition and subtraction stories | 15 |
| 2 | Groups and sharing — multiplication and equal sharing | 15 |
| 3 | Money matters — dollars, cents, prices and change | 15 |
| 4 | Estimate and calculate — rounding followed by exact calculations | 16 |
| 5 | Think it through — two-step problems, number machines, rounding clues and tally charts | 15 |

- Pass with at least **80%** correct answers to unlock the next level.
- Questions are generated from a varied collection of scenarios.
- Visual aids include menus and tally charts.
- Incorrect answers receive a worked explanation, followed by an opportunity to continue.
- The number pad supports decimal answers for money problems.

## Achievements and motivation

- Personal greeting and encouraging feedback after each answer.
- Progress bars, answer streaks, sound effects and celebration animations.
- A personal trophy collection with **32 collectible badges** across the arithmetic, timed multiplication and story-problem challenges.
- Bronze, Silver and Gold medals reward improvement and mastery.
- Independent controls for sound effects and background music.
- Responsive layout with support for the device's light or dark colour preference.

### Medal criteria

| Activity | Bronze | Silver | Gold |
|---|---|---|---|
| Addition, subtraction and mixed | 20–22 / 25 | 23–24 / 25 | 25 / 25 |
| Timed times tables | 90%+ | 95%+ | 100% |
| Story problems | 80%+ | 90%+ | 100% |

## Progress and Parent Area

The game remembers the player's progress, unlocked levels, personal bests and achievements on the current browser.

Unfinished normal rounds can be resumed, or restarted with a fresh set of questions.

The Parent Area provides:

- Best arithmetic scores for each level.
- Recent arithmetic rounds and incorrectly answered sums.
- Times-tables best scores by level and speed, plus difficult multiplication facts.
- Story-problem best scores and recent questions the child found tricky.
- Options to change the player's name, unlock all times-tables speeds and reset local progress.

The Parent Area uses a simple maths question as a child-friendly access gate. It is a convenience feature, not a password or security control.

## Privacy

- No email address or personal account is required to use the standard practice modules.
- Normal learning progress, answers, mistakes and trophy records are saved in the current browser using local storage.
- Clearing browser site data can erase locally saved progress. Progress is not automatically transferred between devices for normal practice.
- An optional, private, invitation-only section uses online services to share limited achievement information with authorised participants. It is not required to use the learning modules.
- Children should use a nickname rather than a full name when using any optional online feature.

## Technical notes

- A single `index.html` file built with HTML, CSS and JavaScript.
- No application framework or build process is required.
- Maths questions are generated in the browser.
- The Web Audio API generates sound effects and background music; no separate audio files are required.
- Standard practice modules use browser local storage. Optional private online functionality uses an external service and requires an internet connection.
- Hosted as a static website on GitHub Pages.

### Run locally

Download or clone the repository and open `index.html` in a modern browser. For normal practice, you can also serve the folder with a local HTTP server:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.

Optional online functionality may be restricted to the authorised published website.

### Updating the game

Replace `index.html` in the repository and commit the change. GitHub Pages will publish the updated version.

## Possible future improvements

- Dedicated division exercises.
- More advanced arithmetic and reasoning topics.
- Optional offline-installable Progressive Web App (PWA) support.

## Curriculum

Maths Adventure is inspired by the Year 3 maths expectations of the national curriculum in England, with progressively harder number, multiplication and problem-solving activities. It is a supplementary practice tool, not an official assessment.

