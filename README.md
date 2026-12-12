# AI Learning Portfolio — Lorenzo Torres Berrios

**ICOM5015 Artificial Intelligence · University of Puerto Rico, Mayagüez · Fall 2026**<br>
Computer Engineering · Class of 2027

**Live site:** https://LorenzoTorresBerrios.github.io

This repository hosts my AI learning portfolio for ICOM5015. It presents selected coursework as evidence of what I learned this semester, organized around the course's four learning outcomes and their ABET Student Outcomes. It also reflects on how my understanding of AI and my use of generative AI changed during the course.

## What the portfolio contains

The site is a single page with a navigation bar that stays at the top. It is organized into three parts.

### 1. Overview
| Section | Content |
| --- | --- |
| About Me | Background, interests (cloud computing, IoT and embedded systems), what I expected to learn, and the competencies most relevant to my goals |
| My Learning Journey | A timeline of four turning points in the course, an early misconception compared with what I understand now, and how four abilities evolved |

### 2. Course outcomes
| Course outcome | ABET | Evidence |
| --- | --- | --- |
| CO1 · AI Understanding and Application | SO1 | Programming Assignment Chapter 3 – Search: robot path planning with polygonal obstacles (AIMA Problems 3.7 and 3.9): visibility-graph formulation and comparison of A\*, uniform-cost, breadth-first and depth-first search. Local Search (AIMA Exercise 4.4) as an additional topic |
| CO2 · AI Application Design | SO2 | Programming Assignment Chapter 5 – Adversarial AI in Games: a Monte Carlo agent for the card game Briscas, with requirements, PEAS analysis, alternatives, a 360-game evaluation and trade-offs |
| CO3 · Literature-Informed Learning | SO7 | Group essay and debate "Is Artificial Intelligence Real Intelligence—Made by Humans?" and my individual essay comparing generative AI with the printing press |
| CO4 · Technical Communication | SO3 | Formal technical report and video "Programming Assignment 1: Is Python Really Slow? It Depends!" |

Each artifact includes the problem, approach, results, limitations, my individual contribution and a Gen AI disclosure.

### 3. Reflection
| Section | Content |
| --- | --- |
| Use of Gen AI | A log of AI tools used, how each output was checked, and how my use moved from instrumental to dialogic |
| Reflection and Growth | An unsuccessful attempt and its correction, feedback I acted on, difficulties, remaining limitations and my contribution to team work |
| Professional Outlook | My career direction and two learning goals with ways to measure progress |
| ABET Self-Assessment | Evidence and a reflection on my performance for SO1, SO2, SO7 and SO3 |

## Evidence and privacy

The page links to the project videos (YouTube) and to view-only PDF versions of the notebooks, reports and essays on Google Drive, which anyone with the link can open. This repository itself contains only the website and this README: no grades or personal data.

## Group work

Most programming assignments and the debate were completed by Group A:
Armando J Moreno Perez, Fabian S Rodriguez Ortega, Mitchell Romero Alvarez and Lorenzo Torres Berrios.
The portfolio states my individual contribution to each project.

## Website structure

### Repository files
```
LorenzoTorresBerrios.github.io/
├── index.html   # The entire portfolio: content, styles (CSS) and menu script
└── README.md    # This file
```

### Page layout
```
index.html
├── Top bar (sticky)        Name, course and links to every section
├── Intro                   Name, program, university and course
├── Overview
│   ├── #about              About Me
│   └── #growth             My Learning Journey (timeline, misconception, abilities)
├── Course outcomes
│   ├── #co1                AI Understanding and Application (CO1 → SO1)
│   ├── #co2                AI Application Design (CO2 → SO2)
│   ├── #co3                Literature-Informed Learning (CO3 → SO7)
│   └── #co4                Technical Communication (CO4 → SO3)
├── Reflection
│   ├── #genai              Use of Gen AI
│   ├── #lessons            Reflection and Growth
│   ├── #outlook            Professional Outlook
│   └── #abet               ABET Self-Assessment
├── Footer                  Course, restricted-evidence note, sources, collaborators, Gen AI disclosure
└── Back-to-top button      Appears after scrolling (on long pages and phones)
```

Each section can be linked directly by adding its ID to the address, for example `https://LorenzoTorresBerrios.github.io/#co2`.

Each course-outcome section follows the same pattern:
1. **Outcome label** (for example, CO1 → ABET SO1)
2. **Project title**, date, team and my part
3. **Evidence buttons:** video, notebook or essay (PDF)
4. **Fields:** problem, approach, results, limitations, my contribution and Gen AI disclosure

## How the site is built

- A single self-contained `index.html` file: HTML and CSS, with a small amount of JavaScript for the menu.
- No frameworks or build step; fonts are loaded from Google Fonts (Source Serif 4 and Source Sans 3).
- Responsive layout for phones, tablets and large monitors.
- Published with GitHub Pages from the `main` branch, root folder.

To update the site, edit `index.html` and commit the change; GitHub Pages republishes it automatically.

## Gen AI disclosure

Claude (Anthropic) was used in December 2026 to help structure the portfolio, build the website template and draft text from my project files. I checked every number against my notebooks and reports and revised the wording. The AI tools used in each project are disclosed in the portfolio.

## References

Course textbook: S. Russell and P. Norvig, *Artificial Intelligence: A Modern Approach*. Code examples use the [aima-python](https://github.com/aimacode/aima-python) repository. The full references for each project and essay are listed in the corresponding notebooks and essays.
