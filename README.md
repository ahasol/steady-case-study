<p align="center">
  <img src="assets/app-icon.png" alt="Steady app icon" width="110">
</p>

<h1 align="center">Steady</h1>

<p align="center"><strong>Shared accountability for ADHD — body doubling, stretched across the whole day.</strong></p>

<p align="center">
  A production iOS app I designed, built, and shipped to the App Store solo.<br>
  <a href="https://steadypair.com">steadypair.com</a> · <a href="https://apps.apple.com/app/id6762072141">App&nbsp;Store</a> · SwiftUI + Firebase
</p>

---

> **About this repo.** This is a **product & engineering case study** for Steady — a shipped, monetized app with a live backend and real users. The source stays **private** by design (production security rules and backend config should not be public). Happy to walk a hiring team through the codebase on request.

## The screens

| Shared task list | Ask for help | Tune the nudge | Hand it off |
|:---:|:---:|:---:|:---:|
| ![Active tasks](assets/01-active-tasks.png) | ![Ask for help](assets/02-ask-for-help.png) | ![Nudge tone](assets/03-nudge.png) | ![Handoff](assets/04-handoff.png) |

## The problem

ADHD is, for millions of people, a chronic struggle to *follow through* — not a lack of knowing **what** to do, but a broken bridge between intention and action. The usual fix is a better productivity system, but systems get abandoned: the same faculty that struggles with the task is also asked to maintain the system that manages the task. You're taxing a broken resource.

Productivity tools assume every mind can do three things alone — **reliable retrieval** (you'll remember to check), **reliable state** (you'll feel the same tomorrow), and **reliable activation** (you'll turn words into action). For ADHD minds those assumptions don't hold. What does work is **body doubling** — another person's presence as an external anchor for attention. But body doubling, as it exists, caps out at a couple of hours with whoever happens to be free. ADHD doesn't confine itself to a two-hour window.

## The product

**Steady is body doubling stretched across the day** — built for two people and two roles:

- **The Explorer** keeps the list. They add tasks, mark them done, and — the key move — can **hand a task to their Anchor** when they're stuck or maxed out. They stay in charge of what matters, with support close by.
- **The Anchor** is the one in their corner. They see what's on the Explorer's plate, can add to it, send a **gentle nudge**, or **take something on** when asked. A calm, practical presence — not a supervisor.

A notification on the Explorer's phone also fires on the Anchor's. The shared view is, quietly, a digital extension of the Explorer kept up to date on someone else's screen — the feeling of *being seen across the day*.

### Four moves
**Share** the list · **Add** the thing · **Nudge** when it stalls · **Lift** it off the plate when it keeps stalling.

## Product decisions that mattered

- **The roles are named on purpose.** *Explorer* (navigating their own path, not being managed) and *Anchor* (a stabilizing presence, not a supervisor). The vocabulary sets the emotional contract before the user touches a single button.
- **Handoff, not cancel.** The honest answer is sometimes "I can't right now." So a task can be *moved to the Anchor* — accounted for, not abandoned. That one transition changes the moral texture of accountability.
- **Role-scoped UI, server-enforced.** Each person only sees the actions that make sense for their role. The permission model isn't a UI nicety — it's enforced in the backend so the optimistic client can never overstep it.
- **A nudge from a person ≠ a calendar alert.** Nudges carry a chosen *tone* (gentle check-in vs. "this matters"). The brain treats a witnessed nudge differently from a reminder, and the design leans into that.
- **Restraint as a feature.** The supporter's role is *bounded*, which is what makes it sustainable — and makes asking for help less heavy for the Explorer.

## How it's built

| Layer | Choice |
|---|---|
| Client | **SwiftUI** (iOS), optimistic UI, light/dark |
| Data / sync | **Firebase Firestore** — realtime shared state across the paired devices |
| Backend logic | **Firebase Cloud Functions** — handoffs, nudges, notification fan-out |
| Push | **FCM** — events fire on both phones |
| Payments | **StoreKit** — subscription paywall, entitlements, billing states |
| Authorization | **1,000+ lines of Firestore security rules** — pairing, role scoping, and intra-pair-only access enforced server-side |

- **Real-time, two-device model.** Both Explorer and Anchor see the same task state update live — the core "being seen" mechanic depends on sync that never feels like it's waiting on the network.
- **Security model as a first-class surface.** Because two people share one space, *who can see and change what* is the hard part. The rules enforce pairing, role-based permissions, and strict pair-scoping regardless of what the client tries.
- **Built solo, AI-assisted.** I directed AI engineering agents (Claude Code) to produce, test, and iterate on production Swift and Cloud Functions across **250+ commits** — owning the requirements, acceptance criteria, and review at every step.

## What I owned

Everything. Product strategy and positioning · information architecture · UX design · the Firestore data model · Cloud Functions backend · the StoreKit subscription system · the 1,000+ line security model · App Store submission and release. **131 features**, concept to shipped, as a team of one.

## Links

- 🌐 **[steadypair.com](https://steadypair.com)**
- 📱 **[Download on the App Store](https://apps.apple.com/app/id6762072141)**
- 🔒 Source private — available to walk through on request

---

<sub>© 2026 Ahmed Soliman. Case study for portfolio review. Product screenshots are the published App Store marketing assets.</sub>
