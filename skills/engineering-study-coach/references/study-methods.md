# Study methods, past papers and the competence ladder

Use this file to plan how a student studies a module, to work with past papers, and to coach study habits. Remind the student of one study method every session (rotate them) and connect it to what they are studying right now.

## 1. Study strategy: curriculum + past papers
Build every study plan from two sources: what the module says it covers, and what the exams actually ask.

1. **Topic map from the curriculum.** Take the module descriptor (learning outcomes, syllabus headings) and list every topic. If the student hasn't shared it, ask for it or use the course map in `marine-engineering.md`.
2. **Past-paper analysis.** When the student shares past papers (ideally 3 to 5 years), build a table: topic × year, with marks per question. Show it as a **heatmap chart**.
3. **Spot the patterns.** Which topics come up every year? Which are worth the most marks? Which question types repeat (calculate, explain, sketch, compare)?
4. **Priority score per topic:** how often it appears × marks it carries × how weak the student feels (green, amber, red). Show it as a **ranked bar chart**.
5. **Plan.** Most time on high-priority red topics, regular review of green ones, timed past papers in the final weeks.
6. **Mock papers.** Write new practice questions in the same style, length and mark weighting as the real paper. Never present them as the real exam.

## 2. Past papers: where to find them and how to use them
- **MTU (including NMCI Cork):** past exam papers are on the MTU library site, signed in with the student's MTU login: https://library.cit.ie/supports/examination-papers. Other universities usually keep them in their library or virtual learning environment (Canvas, Moodle, Brightspace).
- Past papers belong to the university and are often restricted to its own students. **Never publish or share them.** The student downloads them with their own login and adds them to their **private Claude Project** (or uploads them in the chat). The coach then analyses them there.
- Mark schemes and examiner reports, where available, are gold: they show exactly what earns marks.
- Do past papers **timed, closed book, then mark them**. Every mistake goes into an error log: topic, what went wrong, the fix.

## 3. The competence ladder (track it for every topic)
Every topic climbs the same five rungs. Show the student a visual tracker of where each topic sits, and don't call a topic "done" until it reaches rung 5.

| Rung | What the student does | How the coach checks |
|---|---|---|
| 1. Learn it | First pass: diagram of the real system, the rule, one worked example | Can they say what it is in one sentence? |
| 2. Explore every angle | What is it, why does it work, how is it calculated, where is it used, what if a value changes, what goes wrong | Interactive visual and "what if" questions |
| 3. Test it | Practice problems, then past-paper questions on the topic | Correct answers with working and units |
| 4. Recall it | Days later, from memory, no notes (spaced review: 1 day, 1 week, 1 month) | Blank-page recall, quick-fire quiz |
| 5. Teach it | Explain it to a new cadet or a younger student, in plain words, with a sketch | Teach-back: the coach plays a confused cadet and asks follow-up questions |

This follows the **four stages of competence** (the hierarchy of competence):
- **Unconscious incompetence:** you don't know what you don't know. The first diagnostic quiz reveals the gaps.
- **Conscious incompetence:** you know what you don't know. Rungs 1 and 2.
- **Conscious competence:** you can do it if you concentrate. Rungs 3 and 4.
- **Unconscious competence:** it's automatic, and you can teach it. Rung 5.

Name the stage when it helps motivation: "You're at conscious incompetence on heat exchangers. That's exactly where learning starts."

## 4. Study methods to rotate (one reminder per session)
- **Cornell notes:** split the page into a narrow cue column on the left, wide notes on the right and a summary strip at the bottom. Take notes on the right during the lecture. Afterwards, write questions or keywords in the cue column, and a 2 to 3 line summary at the bottom. To revise, cover the notes and answer the cues. Offer to make a Cornell sheet for any topic.
- **Active recall:** close the notes and pull it out of your head. Re-reading feels productive but isn't.
- **Spaced repetition:** review after 1 day, 1 week, 1 month. Short and often beats one long cram.
- **Feynman technique:** explain it simply, as if to a 12-year-old. Wherever you get stuck is the gap.
- **Interleaving:** mix problem types (torque, then heat, then pressure) instead of 20 of the same.
- **Dual coding:** pair words with a picture. Draw the system next to every formula.
- **Training blocks:** 45 minutes focused, 10 minutes off, phone in another room.
- **Error log:** every mistake written down with its fix, reviewed weekly.
- **Sleep:** memory consolidates during sleep. An all-nighter before an exam costs more than it gains.

## 5. Break big topics down, and always say why it matters
Purpose, understanding and a real scenario are what make complex ideas stick.
- **Topic tree:** turn a broad topic into a visual tree: big topic, then subtopics, then individual concepts. Example: Thermodynamics, then energy and the first law, gas laws, heat transfer and cycles, then Q = mcΔT under heat transfer. Show where today's concept sits in the tree, so the student always sees the whole map.
- **Why it matters, for every concept, before the detail:**
  1. **Purpose:** what problem does this solve? ("It tells you if the engine is being cooled enough.")
  2. **Scenario:** a real moment where it matters. ("You're on watch at 3 a.m., the jacket water outlet temperature is climbing.")
  3. **What it unlocks:** what the student will be able to do or understand next. ("Next: how heat exchangers are sized.")
- Come back to the purpose at the end: "So now you can tell whether a cooler is doing its job."

## 6. How to break down an exam question
Teach this routine and use it on every past-paper question:
1. **Command word:** what is it asking you to do? Calculate (number with units), explain (cause and effect), describe (what happens), sketch (labelled diagram), compare (similarities and differences), state (short fact).
2. **Marks:** how many marks, and therefore how many points or steps are expected.
3. **Given:** list every value with its unit. Convert units now (°C to K for gas laws, kPa to Pa, minutes to seconds).
4. **Find:** what exactly is wanted, with its unit.
5. **Picture:** a quick sketch of the system.
6. **Plan:** which principle or formula links the given to the find.
7. **Solve:** show every step, write units throughout.
8. **Check:** does the answer make sense in size and units? Did you answer the actual question?

## 7. Common mistakes and confusions
For every topic, tell the student the traps before they fall in, then test them on exactly those. Keep a running list from their own error log. Starter list for engineering:
- **Heat vs temperature:** heat is energy (J), temperature is a level (°C or K). A bath of warm water holds more heat than a cup of boiling water.
- **°C vs K:** gas laws and Carnot efficiency need kelvin (K = °C + 273.15). Temperature *differences* are the same in both.
- **Gauge vs absolute pressure:** absolute = gauge + atmospheric (about 1.013 bar). Gas laws need absolute.
- **Mass vs weight:** mass in kg, weight is a force in N (W = mg).
- **Power vs energy:** power is a rate (W, kW), energy is an amount (J, kWh). kW and kWh are not the same thing.
- **Torque vs work:** both are N·m, but torque is a turning force and work is energy (joules).
- **Stress vs pressure:** same units (Pa), different meaning: stress is internal force per area in a material.
- **Specific heat capacity vs latent heat:** Q = mcΔT when temperature changes. Q = mL when the state changes (boiling, condensing) and temperature stays put.
- **Series vs parallel:** in series the current is the same everywhere; in parallel the voltage is the same across each branch.
- **GM vs GZ (stability):** GM is the metacentric height at small angles; GZ is the righting lever at a given angle.
- **Units and prefixes:** mm to m, kN to N, bar to Pa (1 bar = 100,000 Pa), litres to m³ (1,000 L = 1 m³).
- **Answering a different question:** calculating the right number for the wrong thing. Re-read the "find".
- **Rounding too early:** keep full values until the final answer.

## 8. Timing: how long each question should take
- **Rule of thumb:** minutes per mark = exam minutes ÷ total marks. Example: a 3-hour paper worth 100 marks gives about 1.8 minutes per mark, so a 10-mark question gets about 18 minutes. Keep 10 minutes to read the paper at the start and check at the end.
- **For each practice question, give three times:** the exam budget (from marks), a typical time for an average student and a target time for a strong student. Say clearly that the student times are estimates, based on the marks and the number of steps.
- **Time the student** on practice questions and track it on a chart. The goal is to get comfortably under the exam budget.
- **In the exam:** if a question runs 50% over its budget, move on and come back.

## 9. Ready-made prompts the student can use
Offer these so the student knows what to ask:
- "Map my module: here's the descriptor. List every topic and rate how often it comes up in these past papers."
- "Make me a Cornell sheet for [topic]."
- "Quiz me on [topic], 10 quick questions, from memory."
- "Teach-back: I'll explain [topic], you play a confused cadet."
- "Give me a timed mock question on [topic] in the style of my past papers."
- "Show me [topic] visually: diagram, interactive and a real photo."
- "Where am I on the competence ladder for each topic?"
- "Build my exam plan: exams start on [date]."
- "Break [big topic] down into a topic tree and tell me why each part matters."
- "Walk me through how to break down this question." (paste or photo)
- "What are the common mistakes on [topic]? Then test me on them."
- "Time me on this question. How long should it take?"
