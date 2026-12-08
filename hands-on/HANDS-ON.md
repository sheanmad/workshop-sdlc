# Hands-on · your own problem, version 1

Teams of two. One person types the prompt (the driver), the other judges the result (the judge). Swap after every phase.
AI does the volume. You start it, and you judge it.

## Before you start
- OpenCode, logged in to the account you were given. Pick the model the host names on screen.
- Node 18 or newer (`node -v`). No npm install anywhere.
- Open OpenCode in this folder: `cd hands-on`, then `opencode`. Every prompt reads and writes files here.
- Budget: $20 on your account. The whole hands-on cost about $0.10 in our dry runs; the prompts are kept small on purpose. Keep v1 tiny and don't ask for extras until your page runs.
- Today is version 1 only, like the KILAT example: one website landing page with no server, its main action a link (WhatsApp, email, a form link). A server with an API (version 2) and a mobile version come later.

```
hands-on/
  HANDS-ON.md      this file
  request.md       YOUR problem (you write it in step 0)
  example/
    request.md     Nadia's chat, the KILAT example from the talk
```

What you end with: `brief.md`, `SOLUTIONING.md` (the rules and the tasks for version 1, and what comes later), `design-a.html` / `design-b.html` / `design-c.html` (three directions), `prototype.html`, and `public/index.html` running on http://localhost:3000.

`SOLUTIONING.md` is the one file every agent reads before it touches the project, so it can work without asking you. Every phase after Plan reads it and adds to it.

---

## 0 · Write the request (no AI)

Write `request.md`: 3 to 5 lines, the way a real client would send it on WhatsApp. Who has the problem, what they want, by when. Keep it to something one web page could solve.
Stuck? Copy `example/request.md` (Nadia wants a pre-order page for her soda).

## 1 · Plan: ask, brief, then the tasks

```text
Read request.md: a message from a client.
Before you write anything, ask me at most 5 questions whose answers would change the scope. Then wait.
```

Answer its questions as the client would. End your answer with:

```text
Now write brief.md, one page: the goal as a number, who it is for, "Feel in 5 seconds" (what a visitor should think), in and out of scope for version 1, and "Done when": 4 true-or-false checks. Version 1: one landing page for a laptop screen, no server, its main action a link. Server, API, mobile: later.
```

Judge: read brief.md. Cross out one thing that is not needed for v1.

Then break it into tasks and write down every decision:

```text
Read brief.md. Write SOLUTIONING.md, the file any agent reads before it works on this project, so it never has to ask us. Sections:
1. What it is and why, from the brief.
2. Rules for version 1: each decision on one line with its why. One web page, no server, its main action a link.
3. Tasks, each "- [ ] T-1 [tag] task · done when …", tags design, page, check: at most 5 for version 1, then Later (version 2: a server and an API; a mobile version).
4. Change log: today, "v1 planned".
```

Judge: move one task to Later. Change one rule you disagree with and write your why next to it.

## 2 · Design: directions, a vote, then the prototype

```text
Read brief.md and SOLUTIONING.md. Make 3 design directions for the landing page: design-a.html, design-b.html, design-c.html. Each is one self-contained file for a 1440 px laptop screen, with its own idea for the hero (layout, type, colour), aiming at the "Feel in 5 seconds" line. Draw any pictures in SVG. No CDN, no image files. End with one line per direction: the idea, and why it fits the feel. Then wait.
```

Judge: open all three in your browser. 5-second test on your partner for each. Vote for one; 2–3 notes on what to change (a screenshot can go in too).

```text
We chose design-<x>.html. Our notes: <paste>. Make prototype.html from it with our notes applied: one self-contained file, 1440 px wide, the main action working with made-up data. Draw any pictures in SVG. No CDN, no image files, nothing is saved. Then list what you changed.
```

Judge: the 5-second test again, on prototype.html. Wrong answer? Tell the AI what to change, and repeat.

## 3 · Implement: the orchestrator hands out the tasks

```text
You are the orchestrator: you do not write the code yourself. Read SOLUTIONING.md and prototype.html.
Spawn at most 2 agents for the open version 1 tasks: the page (public/index.html, scripts inline, its main action a link) and any task left. No server code. Write each agent's prompt: read SOLUTIONING.md first, its task numbers, the files it may touch, and to end with a report: what it made, how it checked each "done when", what is still open.
When all have reported: serve public/ on http://localhost:3000 and open it there, check each task and tick it in SOLUTIONING.md, add a change log line, and give me each agent's report in one line.
```

Judge: open http://localhost:3000 yourself and press the main action. Does the link do what the brief says? Does the page look like the prototype you approved?

---

Done: your page runs on http://localhost:3000. Test, Deploy and Maintain come next, as in the talk; so do version 2 (the server and the API) and a mobile version. You started each step and judged each result, and SOLUTIONING.md holds every decision. That is the job now.
