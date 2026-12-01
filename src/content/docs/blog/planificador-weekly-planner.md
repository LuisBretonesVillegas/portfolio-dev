---
title: "Planificador: building my own weekly planner, from Notepad to a public app behind Cloudflare Access"
date: 2026-12-01
description: Tasks, daily notes, and Google Calendar in one self-hosted app. FastAPI and SQLite in an unprivileged LXC, published through a Cloudflare Tunnel with Access in front, and the security review that found an SSRF in my own code.
tags: [homelab, python, fastapi, sqlite, cloudflare, security, lxc, self-hosting]
---

> _Homelab · Planificador · 1 December 2026_ · IP addresses, hostnames, users, and paths are examples; this post contains no credentials, API keys, or identifiers in use.

Every week started the same way. Tasks scattered across Microsoft To Do, classes and exams in Google Calendar, study notes in Obsidian, and a Notepad file open all day with things like "study physics" or "finish the networking lab". The real problem was the Notepad file. Each morning I knew everything I had to do that week and still had no idea what to do that day, because "study physics" is not something you can start. It is a topic, not an action.

So I built a planner for myself. One place for tasks, daily notes, and the calendar, designed around a single question: what is the next concrete thing I should do right now?

## Goal

- One app for tasks, daily notes, and calendar events. Obsidian stays for study notes and nothing else.
- Open it in the morning and see the next action, not a wall of projects.
- Reachable from my phone anywhere, without opening a single port on the home router.
- Mine: my data in a SQLite file on my own server, not in someone else's product.

## What it does

The app has two views.

**Plan** is where I live. At the top, the week as a strip of seven days, each with a load bar against my daily capacity, its events, and its tasks. Below, the selected day: what is pending, what is done, and a progress bar. On the side, tasks without a day, tasks dragged from previous days, and the notes for the day. Everything can be dragged between days.

**Calendar** is a month grid fed by my Google calendars through their secret iCal addresses, one color per calendar, synced automatically every 15 minutes.

Adding a task works like Microsoft To Do, because that habit was already in my hands: a title, and below it buttons for the day, the due date, the repetition (daily, weekdays, weekly, monthly, yearly), the project, and the duration. Typing `Review chapter 4 1h #Physics` also works: the app pulls the duration and the project out of the text.

## Designing it on purpose

The first version worked and was ugly, and ugly tools get abandoned. I went through two checklists, one of interface design and one of UX laws, and applied them one by one. The ones that changed how I use it:

- **Pareto principle.** I can star up to three tasks per day as important. The app refuses a fourth. Picking three things is the whole point.
- **Von Restorff effect.** Exactly one task stands out, marked as the next one, with a start button next to it. Everything else is visually quieter.
- **Parkinson's law.** That start button runs a focus timer with the task's estimated duration, visible in the top bar and in the browser tab.
- **Zeigarnik effect.** The browser tab title shows how many tasks are still pending today. Unfinished things stay in mind, so I put them where my eyes already are.
- **Goal-gradient effect.** A progress bar for the day, and a "only one left" message when it applies.
- **Peak-end rule.** From the evening on, if something is still pending, the app offers to move it to tomorrow in one click. A day that ends with a clean list feels very different from one that ends with five red items.

The palette is forest green on cream. That one was not a law, just taste.

## Events are not tasks

My first calendar view mixed events and tasks in one list, with a checkbox on every row. It looked reasonable until I used it. A lecture at 9 is not something you tick off. It happens at 9 whether you like it or not, and at 10 it is gone. I split them completely: the calendar only shows events, events never get checkboxes, and the ones that have already ended are dimmed in the month grid and hidden from the day lists.

## Accounts and passwords

Since the app was going to be reachable from the internet, it needed real accounts. Passwords are hashed with PBKDF2-HMAC-SHA256, 600,000 iterations, and a random salt per user. Plain SHA-256 would have been the wrong tool: it is designed to be fast, and a GPU can try billions of guesses per second against a fast hash. A password hash has to be slow on purpose. The app also upgrades older hashes the next time their owner logs in.

Session tokens are random, stored only as their SHA-256 hash, and travel in an HttpOnly, Secure cookie. Failed logins are rate limited per IP and per account, and sign-up is closed: the first account created inherited the data that existed before accounts did, and nobody else can register.

## Deployment

My first plan was Docker Compose with its own Caddy. Then I looked at the server and remembered that my homelab does not run Docker at all: every service lives in its own unprivileged LXC on Proxmox. Adding Docker for one app would have broken the pattern, so the planner got its own small Debian container, the app runs as a systemd service bound to localhost, and two scripts in the repo handle the rest. One installs everything, the other pulls the latest version and restarts. The container clones the private GitHub repo with a read-only deploy key.

To reach it from anywhere, the container runs `cloudflared`, which opens an outbound connection to Cloudflare. Nothing listens on the internet and no port is open on the router. In front of the app sits Cloudflare Access: before the login screen even loads, you have to enter a one-time code sent to an authorized email address. Requests without that code never reach my server.

## Problems found

1. **The wrong CPU architecture.** I picked the container template with a `sort -V | tail -1`, which happily chose the `arm64` image on an `x86_64` host. The container refused to start. Filtering the template list by `amd64` fixed it.
2. **No DNS inside the container.** The new LXC had network but could not resolve names, because it inherited a resolver it could not reach. Setting explicit nameservers on the container fixed it.
3. **A secret that looked like a link.** I first pasted Google Calendar's share link instead of the secret iCal address, and the sync crashed with a 500. Google returns an HTML page for the share link, and the parser choked on it. The app now detects that case and explains which address it needs.
4. **The router remembered that the domain did not exist.** When I moved from a private DNS record to the tunnel, I deleted the old record first. For about half an hour, the tunnel worked on mobile data and failed at home: the router had cached the "this name does not exist" answer.
5. **My own Content Security Policy broke a button.** With Caddy gone, the security headers moved into the app, including a strict CSP. The retry button on the error screen used an inline `onclick`, which the new policy blocked. It now uses a normal event listener.
6. **Access sessions expire.** When the Cloudflare Access session runs out, the app's background requests get redirected to Cloudflare's login page and fail. The app now detects it and reloads the page so the code prompt appears.

## The security review that found an SSRF

Before making it public, I reviewed my own code: SQL injection, XSS, authentication, and anything that makes the server talk to the outside world. The queries are parameterized, every piece of user or remote content is escaped before it touches the page, and the CSP backs that up.

The calendar sync was the problem. It downloaded any URL I saved and followed redirects, with no check on where they pointed. Anyone with an account could have aimed it at the Proxmox web interface, at other machines on my network, or at a cloud metadata address, and used my server to probe my own network. With a single account the attacker would have been me, but the fix was cheap. Every hop is now resolved and rejected if it points to a private, loopback, link-local, or reserved address, redirects are followed manually and checked one by one, and downloads are capped at 10 MB.

## Verifications

- Login and sign-up tested end to end, including wrong passwords, duplicate emails, short passwords, and logout.
- Two accounts side by side: the second one starts empty and gets a 404 when it tries to edit the first one's tasks.
- The SSRF filter blocks `127.0.0.1`, `localhost`, private ranges, and `169.254.169.254`, and still lets the real calendar host through.
- From outside, every path (the page, the JavaScript, the API, and the login endpoint) answers with a redirect to Cloudflare Access when there is no code.

## How it was built

I built it pair-programming with Claude Code, from the first sketch to the deployment scripts. My part was deciding what the tool should be, testing every version against my real week, and saying no when something looked right and felt wrong, like the first calendar view.

## What comes next

- Breaking big tasks into 30 to 60 minute steps, which was the original problem behind the Notepad file.
- A guided weekly review: what was dragged, what keeps repeating without getting done, and what to drop.
- Writing events back to Google Calendar, which needs OAuth instead of a read-only iCal address.
