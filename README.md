# KVJBC_rotations
Basketball Rotations App
# KVJBC Rotations — Dynamic Basketball Rotation Tracker

A zero-dependency, single-file web application built for **Keilor Village Junior Basketball Club (KVJBC)** coaches to manage fair, pod-balanced player rotations courtside on any phone, tablet, or laptop.

---

## Features

- **Pod-Based Roster & Lineup Setup:** Organizes players into three structural pods (**Pod 1: Talls**, **Pod 2: Fasts**, **Pod 3: All-Rounders**), supports adding/removing players, marking game-day attendance (`ACTIVE` vs `OUT`), and selecting or auto-picking a balanced starting 5[cite: 10, 11].
- **Real-Time Fairness Engine:** Tracks cumulative game time across both halves plus uninterrupted stint length to recommend fair rotations on a **3m**, **4m**, or **5m** cadence[cite: 10, 11].
- **Smart Halftime Transition (`END 1ST HALF` / `END 2ND HALF`):** Automatically prioritizes players who finished the 1st half on the bench to start the 2nd half, and clamps rotation countdowns so they never exceed the remaining game clock[cite: 10, 11].
- **Editable Rotation Plan & 40-Minute Projections:** Preview every rotation for the half, tap **Edit** on any upcoming rotation to customize the 5 players on court, and watch subsequent rotations and 40-minute totals recalculate live[cite: 10, 11].
- **In-Flight Courtside Controls:**
  - **20-Second Clock Sync (`-20s` / `+20s`):** Adjusts both the game clock and next-rotation countdown simultaneously[cite: 10, 11].
  - **Pin / Hold on Court:** Lock a player on court to skip the next scheduled sub[cite: 10, 11].
  - **Tap-to-Swap & Sideline (`OUT`):** Execute immediate 1-for-1 swaps or sideline an injured/fouled-out player with automatic pod-matched bench replacement[cite: 10, 11].
  - **Screen Wake Lock & Audio Chimes:** Keep the screen awake on the bench with 30-second pre-warning chimes and rotation whistle alerts[cite: 10, 11].
- **Historical Game CSV Export:** Export a post-game `.csv` summary logging each player's pod, status, number of rotations, 1st half time, 2nd half time, and total court time[cite: 10, 11].
- **Offline Persistence:** Saves all game state automatically to `localStorage` so no data is lost on refresh or screen lock[cite: 10, 11].

---

## Getting Started

1. **Run Locally:** Download `kvjbc_rotations_tracker-v2.html` (or rename to `index.html`) and open it directly in Chrome, Safari, Edge, or Firefox[cite: 10].
2. **Host on GitHub Pages:**
   - Rename the HTML file to `index.html` in the root of your repository.
   - Go to **Settings → Pages**, select your main branch, and save to get a shareable mobile link for KVJBC coaches.

---

## Coach Quick Guide

1. **Pre-Game (`ROSTER & SETUP`):** Update player names, mark absent players as `OUT / AWAY`, select 5 starters (or click **Auto-Pick 5 Starters**), and click **SAVE & APPLY TO COURT**[cite: 10, 11].
2. **Customize Plan (Optional):** Expand **Rotation Plan** and tap **Edit** on any upcoming rotation to adjust lineups before tip-off or mid-game[cite: 10, 11].
3. **During the Game:** Tap **START CLOCK** at tip-off[cite: 10, 11]. When the rotation alert triggers, tap **CONFIRM ROTATION SUBS** on the referee's whistle[cite: 10, 11].
4. **Halftime & Full Time:** Tap **END 1ST HALF** at the buzzer (or early) to load 2nd-half starters, and **END 2ND HALF / EXPORT GAME CSV** at full time to save your game log[cite: 10, 11].
