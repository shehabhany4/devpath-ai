<div align="center">

# 🤖 DevPath AI

**Your personal, AI-powered roadmap to becoming a better developer.**

[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)

[**Live Demo**](https://devpath-ai-gray.vercel.app)

</div>

---

## 💡 About

DevPath AI helps developers assess their skills, get a personalized learning plan, and learn with an AI mentor that explains things step by step.

## ✨ Features

- 🗺️ **Personalized Roadmap** – a learning plan built around your level, goals, and available time
- 📝 **Skill Assessment** – short quizzes that show where you stand in each topic
- 💬 **AI Mentor** – ask coding questions and get clear, step-by-step explanations
- 📊 **Progress Tracking** – completion status for every topic in your roadmap
- 🔐 **Authentication & onboarding** – sign up, log in, and set up your learning profile
- 🌗 **Light / dark theme**

## 🛠️ Tech Stack

| Area | Tools |
|---|---|
| Framework | React 19, TypeScript, Vite |
| Styling | Tailwind CSS 4, shadcn/ui, Lucide & Phosphor icons |
| Routing | React Router DOM |
| Data fetching | TanStack Query |
| Forms & validation | React Hook Form, Zod |
| Backend / Auth | Supabase (Auth, Database, Edge Functions) |
| AI | Google Gemini API |
| Deployment | Vercel |

## 🗂️ Project Structure

```text
src/
├── app/            # router
├── components/     # shared UI + layout
├── features/
│   ├── auth/       # login, signup, guards
│   ├── onboarding/
│   ├── dashboard/
│   ├── roadmap/
│   ├── quiz/
│   ├── mentor/
│   └── landing/
├── hooks/
├── lib/
└── types/
supabase/
├── migrations/
└── functions/      # edge functions
```

## ⚙️ Run Locally

```bash
git clone https://github.com/shehabhany4/devpath-ai.git
cd devpath-ai
npm install
```

Create a `.env` file in the project root:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

Then start the dev server:

```bash
npm run dev
```

## 👨‍💻 Author

**Shehab Hany Helmy** – Front-End Developer (React.js & TypeScript)

[![GitHub](https://img.shields.io/badge/GitHub-shehabhany4-181717?style=flat-square&logo=github)](https://github.com/shehabhany4)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shehab_Hany-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/shehab-hany)
