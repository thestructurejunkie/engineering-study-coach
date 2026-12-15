# Engineering Study Coach

### Most engineering students who struggle aren't bad at engineering. They're bad at being lectured.

**A free Claude coach that starts with the machine, not the textbook.** Built for hands-on, visual students who understand a pump the second they see one, switch off at a page of equations, hate being told how to study, and never see the deadline coming until it's tomorrow.

Made by [The Structure Junkie](https://thestructurejunkie.com). Free. Works in the Claude app and Claude Code.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z716KI87)

[![Leave a review](https://img.shields.io/badge/%E2%98%85%20Leave%20a%20review-2da44e?style=for-the-badge)](https://github.com/thestructurejunkie/engineering-study-coach/issues/new?template=review.yml)

---

## Why it works when tutoring didn't

**It doesn't explain. It makes you prove it.**
Every topic opens with a challenge question. Nail it and you skip ahead. Miss it and that's your mission. No lectures, no walls of text, one step at a time.

**It doesn't wait for you to get organised. It does the organising.**
It finds your deadlines, maps every module by where the marks are, builds your week, and checks in when you've gone quiet. The structure is the coach's job, not yours.

**It doesn't do your thinking. It makes you better at it.**
It never writes graded work. You solve it, you explain it back, you earn the rank. The goal is a competent engineer, not someone who can prompt their way through an exam.

**It doesn't wait for you to show up. It comes and finds you.**
Twice a week it checks in: what's done, what's slipping, a quick test to prove it. Gone quiet for a week? It notices. Exams close? It switches to exam mode. Accountability, without a parent asking "have you studied yet?" [Set up your check-ins →](#accountability-the-coach-checks-in-on-you)

---

## What it can do

**Understand any topic**
- Real-machine diagrams first, then the formula, then interactive visuals with sliders and live readouts
- Mechanics, thermodynamics, fluid mechanics, heat transfer, materials, electrical, ship stability and propulsion
- Engineering maths tied to real use: algebra, trigonometry, calculus
- Industry maps: where every concept shows up in marine, automotive, power, HVAC, aerospace and renewables

**Practise like it counts**
- Prove-it questions with built-in traps and a one-letter confidence check (N / P / G)
- Spot-check tests, boss questions and ranks: Cadet, Engineer, Chief, Ninja
- Past-paper analysis: which topics come up, how many marks, shown as a heatmap
- Exam question routine, timing per question, and the common mistakes named before you make them

**Plan without planning**
- Deadline radar and weighted topic maps for every module
- `/study-schedule`: your week built around lectures and labs, ready for your calendar
- `/study-checkin`: the coach checks in twice a week so you don't drift
- `/progress-report`: a short weekly report the student can send to a parent or tutor

**Labs, drawings and the real world**
- Lab briefs before, results and report structure after
- Technical drawing checks: projection, views, dimensions, line types, title block
- Study methods that actually work: active recall, spaced repetition, Feynman technique, Cornell notes

**Built for how you actually learn**
- Neurodivergent-friendly: clear, literal and predictable on request, one idea per message
- Talks like a sharp senior engineer, not a teacher
- Pre-flight focus routine: water, phone away, 45/10 timer, focus music

Includes a full marine engineering reference pack and study guides based on free MIT OpenCourseWare courses.

---

## Install

**Easiest: one click.** It's in the official Claude directory.

[![Get it in the Claude directory](https://img.shields.io/badge/Get%20it%20in%20the%20Claude%20directory-D97757?style=for-the-badge)](https://claude.ai/customize/plugins/id/86ec27a1-7b70-48be-bbce-1ccb05dc07ba%40anthropic-plugin-directory?via=directory)

**Never used GitHub? Watch it first.** Pick Claude, ChatGPT or Codex and press Play. It walks you through every click.

[![▶ Watch the 2-minute walkthrough](https://img.shields.io/badge/%E2%96%B6%20Watch%20the%202--minute%20walkthrough-1f6feb?style=for-the-badge)](https://claude.ai/artifact/3g5VrfBeKQTfcAHv6vvcug)

**In the Claude app (desktop or web):**
1. Go to **Plugins**, click **Add**, then **Add marketplace**.
2. Enter: `thestructurejunkie/engineering-study-coach`
3. Install **Engineering Study Coach** from the list.

**In Claude Code:**
```
/plugin install engineering-study-coach --marketplace thestructurejunkie/engineering-study-coach
```

Then just ask Claude about your course.

### Using Codex or ChatGPT?

The coaching works there too, because Codex and ChatGPT read the same skill format. A few extras are Claude-only: the interactive sliders and diagrams, the scheduled check-ins and the slash commands. Everything else (the method, the prove-it questions, the study plans and the reference packs) comes with it.

**In Codex (CLI, IDE extension or app):**
1. Download this project: click the green **Code** button above, then **Download ZIP**, and unzip it.
2. Copy the folder `plugins/engineering-study-coach/skills/engineering-study-coach` into your personal skills folder: `~/.agents/skills/` (create it if it isn't there).
3. Restart Codex, then type `$` or `/skills` to find **engineering-study-coach**, or just ask about your course.

**In ChatGPT, the easy way (works on most plans): a Project**
1. Download this project: click the green **Code** button above, then **Download ZIP**, and unzip it.
2. In ChatGPT, create a **New project** and call it "Engineering Study Coach".
3. Add files to the project: upload `plugins/engineering-study-coach/skills/engineering-study-coach/SKILL.md` and every file in the `references` folder next to it (including the `mit-ocw` folder).
4. In the project's instructions, paste:
   ```
   You are my Engineering Study Coach. Follow SKILL.md in this project's files as your instructions in every chat, and use the other files in this project whenever they help.
   ```
5. Start a new chat inside the project and ask about your course.

**In ChatGPT Work (coaching instructions only):**
This route gives you the method and the prompts, but not the extra files: the marine engineering reference pack, the study guides and the templates.

1. Type `@skill-creator`.
2. Paste the contents of [`SKILL.md`](plugins/engineering-study-coach/skills/engineering-study-coach/SKILL.md) and ask it to create the skill from that.
3. Find it under **Skills** in the sidebar, then ask about your course.

---

## The method: how it teaches

Every topic follows the same pattern, so the student always knows what's coming:

| Step | What happens | Why |
|---|---|---|
| 1. Real machine first | A diagram of the actual system: an engine, a pump, a hull | Visual learners anchor on something physical |
| 2. The rule | One formula, with units, in plain words | Theory lands once there's a picture to hang it on |
| 3. Play with it | An interactive visual with sliders and live readouts | Changing a number and watching the system react builds intuition |
| 4. Worked example | One example, step by step | Shows the pattern before asking for it |
| 5. Your turn | A similar problem, hints before answers | Learning happens in the doing |
| 6. Explain it back | One sentence, as if briefing a crew member | Exposes gaps, builds confidence |
| 7. Where it's used | A map linking the idea to real industries and jobs | Answers "why do I need this?" |
| 8. The plan | Next sessions, streaks, exam countdown | Study is trained like the gym: little and often |

It never writes graded work for the student. It coaches; the student does the work.

### Built for 18 to 25 year olds who think they already know it
- **Talks like a peer**, a sharp senior engineer a few years ahead: direct, dry humour, never patronising, never cringe.
- **Challenges instead of babysitting:** "Most first years get this wrong. Let's see if you do." "Want the ninja version?"
- **Prove-it start:** a challenge question first. Nail it and you skip ahead; miss it and that's your mission.
- **Quick confidence taps:** Nailed it / Pretty sure / Guessing, or just type N, P or G with your answer ("2 turns N"), explained once, because confident and wrong is what costs marks.
- **Ranks per topic:** Cadet → Engineer → Chief → Ninja, plus streaks and boss questions.
- **One step at a time:** it asks, waits and climbs. Hints before answers, and it keeps going until you've solved one yourself.
- **Autistic-friendly:** clear, literal and predictable when the student prefers it.
- **No walls of text:** one idea per message, shown in a visual, an example or a real-world story.
- **Teach-back as a flex:** "Brief the chief engineer in 30 seconds." Being able to explain it clearly is what wins interviews and impresses lecturers.
- **Prove-it questions:** short, sharp questions with a trap built in, plus a quick confidence tap. One to open every topic, three to close it.
- **Spot-check tests:** "Have you been studying or just thinking about it? Let's find out." Mixed questions across everything so far, a scorecard, rank updates and a boss question.
- **It leads:** it suggests the next topic itself instead of asking open questions.
- **Hooks for "nah, I don't need that":** insider knowledge, pro-level mistakes and boss questions, never fake statistics.

### Pre-flight, every session
Water, phone away, a 45/10 focus timer, tap-ready focus music (Deep Focus, lofi, Brain Food, video game soundtracks, brown noise), then today's mission in one line. One message, then straight into it. Say "skip" to skip.

### Labs, projects and a tidy study space
Lab briefs before, help with results after, project milestones with dates, technical drawing checks (projection, views, dimensions, line types, title block), and a suggested set-up: one pinned Project per year (for example "MTU Marine Eng - Year 1") with timetable, exam dates and lab sheets, and one chat per job ("Thermo - gas laws", "Lab - heat exchanger", "Drawing - pump bracket").

### Everything in one place, so you don't drift off to YouTube
- **Resources shown in the chat:** real photos, diagrams and the key idea from the best sources, with at most one link per lesson, each with a mission ("watch 4 minutes, come back and tell me where the heat goes").
- **Curated resource pack:** the best YouTube engineers (The Efficient Engineer, Lesics, Animagraffs, Practical Engineering, Chief MAKOi and more), reference sites, free tools (Desmos, Falstad, Onshape, Anki) and professional bodies (IMarEST, Engineers Ireland).
- **Deadline radar:** the coach finds and tracks deadlines itself, breaks each module into a weighted topic map, and plans backwards: test in 2 days = triage, lab in 5 = sprint, exam in 3 weeks = build.
- **Study schedule:** type `/study-schedule` and it builds your week around lectures and labs as a visual grid, with a mission in every block, ready for your calendar.
- **Weekly progress report:** type `/progress-report` and every Sunday the coach writes a short report (topics, N/P/G scores, wins, what's due) for the student to copy to a parent or tutor. The student sees it first and decides what to send.
- **Fuel, sleep and movement:** short, practical reminders that keep the engine running. No diet talk.
- **Prompt library:** copy-ready prompts for understanding, testing, study materials, labs, drawings and planning.

### Built-in study strategy
- **Curriculum + past papers:** maps every topic in the module, analyses the student's past papers for how often each topic comes up and how many marks it carries, and shows it as a heatmap. Study time goes where the marks are.
- **The competence ladder:** every topic climbs five rungs: learn it, explore every angle, test it, recall it from memory, teach it. A topic is only done when the student can teach it. Based on the four stages of competence.
- **Study method reminders:** one technique per session, tied to the topic: Cornell notes, active recall, spaced repetition, the Feynman technique, interleaving, error logs.
- **Why it matters, first:** big topics become a visual topic tree, and every concept comes with its purpose, a real scenario and what it unlocks next.
- **Question breakdown:** a routine for every exam question: command word, marks, given, find, picture, plan, solve, check.
- **Common mistakes and confusions:** the traps for each topic (heat vs temperature, gauge vs absolute pressure, kW vs kWh...), named before practice and then tested.
- **Timing:** each practice question gets an exam time budget plus estimated times for an average and a strong student, and the student is timed.
- **Ready-made prompts:** so students know exactly what to ask ("Make me a Cornell sheet for heat exchangers", "Teach-back: you play a confused cadet").

---

## Examples

### 1. Mechanics: torque
> **Student:** I don't get torque. Exam in 2 weeks.
>
> **Coach:** You're loosening a stuck wheel nut. Do you push near the nut or at the end of the wrench? The end, obviously. That's torque: same push, longer lever, more turning force.
> **T = F × r** (newton-metres).
> Worked example: 200 N on a 0.4 m wrench = 80 Nm.
> Your turn: a valve bolt needs 300 Nm and the wrench is 0.5 m. How much force?
> *(Student multiplies by mistake.)* Close, but you know the torque and need the force, so turn it round: F = T ÷ r.
> ✅ 600 N. Torque basics unlocked. Streak: 1.

### 2. Thermodynamics: engine cooling water (interactive)
> **Student:** What's Q = mcΔT actually for?
>
> **Coach:** *(Shows a diagram: cold water into a diesel engine, hot water out.)* It tells you how much heat the cooling water carries away.
> *(Interactive visual: sliders for water flow and temperature rise, live readouts for heat removed and outlet temperature, and an "engineer on watch" panel that goes from Normal to Watch it to Alarm.)*
> Drag the flow down. What happens to the outlet temperature? Why would the engineer on watch worry?

### 3. Where it's used: industry map
> **Coach:** The same formula runs through:
> - **Marine:** engine jacket cooling
> - **Automotive:** radiator sizing
> - **Power plants:** condenser cooling
> - **HVAC:** chilled water loops
> - **Data centres:** server liquid cooling
> - **Food and farming:** milk pasteurising
>
> *(Each one is clickable for a real-world example with real numbers.)*

### 4. Naval architecture: ship stability
> **Student:** Why does GM matter?
>
> **Coach:** *(Shows a cross-section of a ship heeling over, with K, B, G and M marked.)* G is where the weight acts, M is the point the buoyancy swings around. If M is above G, the ship pushes itself back upright.
> **GM = KB + BM − KG**
> *(Interactive: move a weight up the deck, or slacken a tank, and watch GM shrink and the righting arm weaken.)*
> Practical check: you're transferring fuel between tanks on watch. Why does the deck officer need to know?

### 5. Study plan, gym style
> | Day | Session (45 min) |
> |---|---|
> | Mon | Torque basics and 5 problems |
> | Wed | Torque on gears and shafts |
> | Fri | Past-paper questions on torque |
> | Next Mon | Review from memory, no notes |
>
> Streak: 3 🔥. Topics rated green, amber or red, with most time on red.

---

## Accountability: the coach checks in on you
The coach can come to you when you've gone quiet or exams are close.

**Easiest:** type `/study-checkin` in Claude (or just say yes when the coach offers). It asks for your exam date and times, then sets the check-ins up for you.

**Or set it up yourself (2 minutes):**
1. In Claude, open **Scheduled** in the left sidebar and create a new scheduled task.
2. Name it "Study check-in".
3. Pick a schedule, for example Sunday and Wednesday at 19:30.
4. Paste this as the instruction, with your own exam date:
   > Use the engineering-study-coach skill in check-in mode. My exams start on [DATE]. Check how my studying is going, give me the right nudge and test me.

It then sends the right nudge: exam mode when exams are close, a "where have you been?" spot check after a quiet spell, or a quick test and the next topic when you're on track.

## What's inside
Everything lives in `plugins/engineering-study-coach/`:
- `skills/engineering-study-coach/SKILL.md`: the coaching method
- `references/marine-engineering.md`: a marine engineering course map (based on the MTU/NMCI BEng in Cork, Ireland), year 1 subjects, sea year and Certificate of Competency path
- `references/resources.md`: creators, sites, tools, apps and professional bodies
- `references/study-schedule.md`, `fuel-and-movement.md`, `prompt-library.md`
- `templates/project-setup.md`: copy-paste set-up for your study Project
- `commands/progress-report.md`
- `commands/study-checkin.md` and `commands/study-schedule.md`
- `references/mit-ocw/`: study guides with key formulas and links to free MIT OpenCourseWare courses (thermodynamics, heat transfer, ship stability, propulsion)

## Make it match your own course
Add your own lecture notes, module handbooks and textbooks to a **private Claude Project** and use the coach there. Your material stays private and the coach gets exact. Don't add them to a public copy of this plugin.

## Credits and licence
- Created by **The Structure Junkie**: the coaching method, visual and interactive approach, industry maps and course map.
- `references/mit-ocw/` is based on MIT OpenCourseWare materials (https://ocw.mit.edu). MIT does not endorse this plugin.
- Textbooks are named for reference only. No copyrighted textbook or university lecture content is included.
- Licence: **CC BY-NC-SA 4.0**. Free to use, share and adapt for non-commercial purposes, with credit, under the same licence. Full legal code: [creativecommons.org/licenses/by-nc-sa/4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode)

## Course links
The coach names these courses and resources. Here are the links.

**MIT OpenCourseWare and MITx (free)**
- [MIT OCW 16.050 Thermal Energy](https://ocw.mit.edu/courses/16-050-thermal-energy-fall-2002/): thermodynamics, engine cycles, steam plant
- [MIT OCW 2.051 Introduction to Heat Transfer](https://ocw.mit.edu/courses/mechanical-engineering/2-051-introduction-to-heat-transfer-fall-2015/syllabus)
- [MIT OCW 2.700 Principles of Naval Architecture](https://ocw.mit.edu/courses/2-700-principles-of-naval-architecture-fall-2014): ship stability, hydrostatics, hull strength
- [MIT OCW 2.019 Design of Ocean Systems](https://ocw.mit.edu/courses/2-019-design-of-ocean-systems-spring-2011/)
- [MIT OCW 2.611 Marine Power and Propulsion](https://ocw.mit.edu/courses/2-611-marine-power-and-propulsion-fall-2006/resources/)
- [MIT 13.021 Marine Hydrodynamics (archived)](https://dspace.mit.edu/handle/1721.1/36351)
- [MITx 2.005.1x Thermal-Fluids Engineering 1](https://learn.mit.edu/courses/course-v1:MITxT+2.005.1x) (free to audit)

**Reference sites**
- [Wärtsilä Encyclopedia of Marine and Energy Technology](https://www.wartsila.com/encyclopedia)
- [Marine Insight](https://www.marineinsight.com)
- [The Engineering ToolBox](https://www.engineeringtoolbox.com)
- [HyperPhysics](http://hyperphysics.phy-astr.gsu.edu)
- [All About Circuits](https://www.allaboutcircuits.com)
- [Paul's Online Math Notes](https://tutorial.math.lamar.edu)

**MTU / NMCI (Cork)**
- [MT764 BEng in Marine Engineering](https://www.mtu.ie/courses/mt764/) · [MTU module catalogue](https://mtu.akarisoftware.com) · [MTU past exam papers](https://library.cit.ie/supports/examination-papers) (MTU login needed)

## Tell me how it went

- **Star this repo** (top right of the page) if it helped. It's how other students find it.
- **[Leave a review](https://github.com/thestructurejunkie/engineering-study-coach/issues/new?template=review.yml):** two minutes, a star rating, and a box to tick if I may quote you.
- **[Share how it went](https://github.com/thestructurejunkie/engineering-study-coach/discussions/categories/show-and-tell):** passed the exam, finally got thermodynamics, built a study streak? Tell everyone in Discussions.
- **[Ask a question](https://github.com/thestructurejunkie/engineering-study-coach/discussions/categories/q-a)** or **[tell me something didn't work](https://github.com/thestructurejunkie/engineering-study-coach/issues/new?template=problem.yml)**.

## Privacy
Engineering Study Coach contains only instructions and reference text that tell Claude how to coach. It has no code that runs on its own, no connectors and no outside services.

- **Data it collects:** none. It doesn't collect, store, sell or send personal data, and The Structure Junkie receives nothing from people who use it.
- **Your conversations:** handled by Anthropic under [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy). The coach doesn't send anything anywhere else.
- **Check-ins:** if you ask for study check-ins, the coach creates a scheduled task in your own Claude account, only with your yes. You can change or delete it any time.
- **Age:** made for university and college students aged 18 and over.
- **Reviews and Discussions:** anything you post on this page is public, under GitHub's own terms.
- **Questions:** [info@thestructurejunkie.com](mailto:info@thestructurejunkie.com)

Want a coach like this for your own subject, team or students? [The Structure Junkie](https://thestructurejunkie.com) builds custom Claude skills.
