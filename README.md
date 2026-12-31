<img src=".github/readme-cover.svg" width="100%" alt="OpenSkill — Give a playlist a syllabus." />

[Visual tour](#tour)　·　[How to use](#guide-1)　·　[Run it locally](#guide-2)　·　[How it was built](#guide-3)

# OpenSkill

Start with a specific skill, such as editing a short video. OpenSkill organizes YouTube lessons into an ordered course so you can move from one topic to the next.

> **Choose a manageable goal**  
> “Edit a 30-second clip” gives you a concrete way to evaluate a course on video editing.

<sub>I used Zite AI to build this app. The development notes below describe the process.</sub>

---

<a name="tour"></a>

## Find a first lesson

<a href=".github/walkthrough.jpg"><img src=".github/walkthrough.jpg" width="100%" alt="OpenSkill home page with the Explore action and a grid of learning fields." /></a>

<sub>Local render of the Hero and FieldGrid components with a substitute button component. The course backend is disconnected.</sub>

1. Select **Explore** or choose a field such as Programming & Tech.
2. Pick a skill and open its course outline.
3. Start a lesson and return to **My Learning** to continue.

## 🚀 What is it?

**OpenSkill** is a free, open, Skillshare-style learning site for anyone. Pick any skill — from programming to knitting to car repair — and get a structured **"zero to master" course** built from the best teachers on YouTube.

### How it works
Courses are **assembled automatically**. The site searches YouTube, ranks videos by views, likes, and creator reputation, and uses AI to order the clearest lessons into **Beginner → Master** levels. You never have to hunt through playlists or wonder which video to watch next — OpenSkill builds the curriculum for you.

### Privacy by design
- ✅ **No accounts required** — pick a skill and start learning immediately.
- ✅ Progress, notes, and streaks are **saved in your browser**, never uploaded.
- ✅ **Export/Import** your data to move between devices.
- ✅ Courses build on first open and are reused for everyone after.

---

## ✨ Highlights

<details>
<summary><b>🎓 1,000+ skills across 22 fields</b></summary>
A massive directory means nearly any skill can be learned — tech, trades, arts, languages, fitness, and more.
</details>

<details>
<summary><b>🏗️ Auto-built courses</b></summary>
YouTube search + ranking + AI lesson ordering = a ready-made Beginner → Master curriculum for every skill.
</details>

<details>
<summary><b>📺 YouTube-powered lessons</b></summary>
Learn from the best teachers on YouTube, with an embedded player and structured lesson flow.
</details>

<details>
<summary><b>📈 Progress tracking</b></summary>
Track lessons completed, study streaks, and personal notes — all stored locally in your browser.
</details>

<details>
<summary><b>🔀 Export / Import</b></summary>
Move your progress and notes between devices without creating an account.
</details>

---

<a name="guide-1"></a>

## 🧭 How to use

1. **Browse** the skill directory or search for what you want to learn.
2. **Open a skill** — OpenSkill assembles a zero-to-master course automatically (first open builds it, reopens reuse it).
3. **Learn** lesson by lesson with the embedded YouTube player.
4. **Track** your progress, notes, and streak in **My Learning**.
5. **Export** your data anytime to import on another device.

---

## 🏗️ Tech stack

- **React 18** + **TypeScript** — UI and type safety
- **Vite** — fast dev server and production build
- **Tailwind CSS** + **Radix UI** + **Framer Motion** — styling, accessible components, animations
- **Lucide React**, **Sonner**, **React Hook Form**, **Zod**, **TanStack Query**, **Recharts**, **Tiptap**
- **React Router** — multi-page app (Home, Explore, Build, Course, Lesson, My Learning, Source)
- **YouTube API** — video search, ranking, and embedded playback
- **Gemini API** (@google/generative-ai) — AI lesson ordering and course assembly
- **ZiteJS** — app runtime, backend, auth, and sync

---

<a name="guide-3"></a>

## 🤖 How it was built

This project was **completely created with the help of Zite AI (vibe coding)** — from scaffold to running app — and integrates the **YouTube API** and **Gemini API**. It was built by describing what OpenSkill should do and letting Zite AI generate the structure, components, and course-building logic, then refining it into the app.

---

<a name="guide-2"></a>

## 🛠️ Run it locally

```bash
# install dependencies
yarn install

# start the dev server
yarn dev

# build for production
yarn build

# preview the production build
yarn preview
```

Requires **Node.js** and **Yarn**.

---

## 🆓 Free alternative to paid tools

OpenSkill is free and open to use. It replaces paid course subscriptions with auto-built YouTube curricula:

| Paid tool | What people pay for | Free alternative in OpenSkill |
| :--- | :--- | :--- |
| **Skillshare Premium** | Subscription for creative and tech classes | Free zero-to-master courses assembled from top YouTube lessons |
| **Coursera Plus** | Subscription for certificates and courses | Free structured curricula across 1,000+ skills with progress tracking |
| **Udemy paid courses** | Per-course purchases | Free AI-ordered lessons with no per-course payment |
| **MasterClass** | Subscription for expert-led classes | Free lessons from ranked YouTube teachers in a guided sequence |
| **LinkedIn Learning** | Subscription for professional courses | Free learning paths with notes, streaks and local progress |
| **Pluralsight** | Subscription for tech courses | Free skill directory across 22 fields with no account required |

## 📄 License

This project is **free and open** for anyone to use. Learn, share, and build on it.

---

<p align="center">
  <b>Made with ❤️ for lifelong learners</b>
</p>
