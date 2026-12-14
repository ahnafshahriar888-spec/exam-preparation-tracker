# 📚 Exam Preparation Tracker

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563eb)](https://ahnafshahriar888-spec.github.io/exam-preparation-tracker/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Made with HTML/CSS/JS](https://img.shields.io/badge/Made%20with-HTML%20%2F%20CSS%20%2F%20JS-orange)](#tech-stack)
[![Mobile Friendly](https://img.shields.io/badge/Mobile-Friendly-22c55e)](#features)

A free, student-friendly exam tracker for **any student, any subject, and any exam** — with accounts, study streaks, XP, exam countdowns and fully customizable subjects, topics and study stages.

## 🚀 Live Demo

**https://ahnafshahriar888-spec.github.io/exam-preparation-tracker/**

Open it on your phone, create an account (or continue as guest), add your next exam and start your streak.

## ✨ Features

- 👤 **Accounts** — create an account or use guest mode; each user gets their own tracker
- 🔥 **Study streak system** — daily check-in, weekly streak calendar, best streak, XP and levels
- ⏳ **Exam countdown** — live countdown to your next exam
- 📖 **Fully customizable** — add any subjects, topics and study stages (Understand → Memorize → Practice → Revise, or your own)
- 🎯 **Progress tracking** — overall and per-subject progress bars, weak-topic flags, notes, search & filters
- 🍅 **Focus timer** — built-in 25-minute Pomodoro timer that earns XP
- 📱 **Phone friendly** — mobile-first design with bottom navigation, dark/light mode, installable (PWA manifest)
- 🤖 **AI Study Coach** — a free AI coach that reads your streak, weak topics, goal and next exam, then tells you exactly what to study today (with an offline fallback)
- 🎯 **Daily quests, badges & confetti** — small rewards that make studying feel good
- 🎓 **Personal profile** — your class, goal, hardest subject and daily target shape your whole experience
- 🔒 **Private by design** — passwords are hashed (SHA-256) and all data stays in your own browser (`localStorage`); nothing is sent to a server
- 💾 **Backup** — export/import your data as JSON to move between devices

## 🛠️ Tech Stack

Plain HTML, CSS and JavaScript — no build step, no dependencies. Hosted free on GitHub Pages. The AI coach uses the free [Pollinations](https://pollinations.ai) text API (no key needed) and falls back to built-in advice offline.

## ▶️ Run Locally

```bash
git clone https://github.com/ahnafshahriar888-spec/exam-preparation-tracker.git
cd exam-preparation-tracker
# open index.html in your browser, or:
python3 -m http.server 8000
```

## 🗺️ Roadmap

- [ ] Cloud accounts & sync across devices (Supabase/Firebase)
- [ ] Leaderboard with friends
- [ ] Study reminders / notifications
- [ ] Shared subject templates (HSC, SSC, admission, etc.)

## 🤝 Contributing

Issues and pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📄 License

[MIT](LICENSE) — free to use, share and improve.

---

Built by [Ahnaf Shahriar](https://github.com/ahnafshahriar888-spec) · Notre Dame College, Dhaka

> Consistency matters more than temporary motivation.
