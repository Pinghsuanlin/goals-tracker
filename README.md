# Goals

A phone-friendly daily planner and goal tracker. This repository holds only the app; the plan and all ticks live in a private repository.

App link (after GitHub Pages is on): https://pinghsuanlin.github.io/goals-tracker/

## Setup (once)

1. **Private repository `goals-log`:** upload `plan.json`, `guides.json` and `README.md` from the `goals-log` folder.
2. **Public repository `goals-tracker`:** upload the five files from the `goals-tracker` folder.
3. **GitHub Pages:** `goals-tracker` → Settings → Pages → Deploy from a branch → `main`, `/ (root)` → Save.
4. **Token:** profile picture → Settings → Developer settings → Fine-grained tokens → open the phone's token → Edit → Repository access: add `goals-log` → save. Permission: Contents, Read and write.
5. **Phone:** open the app link in Safari, tap **Use the token from my gym app** or paste the token, then Share → Add to Home Screen.

## How it works

- Changes are saved on the phone at once and uploaded a few seconds later. Offline changes upload at the next sync.
- If two phones change the plan, the newest edit of each task or goal is kept.
- No build step and no dependencies.
- Two timetables: Progress → Settings and sync → Timetable switches between free weekdays and full-time work. Each keeps its own times.
- `guides.json` holds the full study instructions. The app only reads it.
- A task with `next` in `plan.json` shows the next open step of that goal.
