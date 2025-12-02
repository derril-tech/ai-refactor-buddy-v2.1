# 🤖 AutoGen RefactorBuddy
**Multi-Agent AI Code Refactoring System**

🌐 **See the Live Application**: [https://ai-refactor-buddy.vercel.app/](https://ai-refactor-buddy.vercel.app/)

> **Your virtual refactoring team for GitHub repos. Four AI agents collaborate to analyze, refactor, review, and verify code changes—delivering safe, structured patches with full transparency.** ⚡

---

## ✨ Features

### 🎯 **Multi-Agent AI System**
- 🧠 **Planner Agent** - Analyzes repository structure and creates refactoring strategies
- 🔧 **Refactorer Agent** - Generates precise code changes as unified diffs
- 📝 **Reviewer Agent** - Validates changes against best practices and code quality
- ✅ **Verifier Agent** - Performs safety assessment and risk analysis

### 🔗 **GitHub Integration**
- 📂 **Repository Analysis** - Fetches and analyzes real GitHub repositories
- 🔍 **Code Preview** - Syntax-highlighted file browser before refactoring
- 📋 **File Targeting** - Focus on specific subfolders or the entire repo
- 🔒 **Read-Only** - Safe, non-destructive analysis (no commits)

### 🎨 **Modern UI/UX**
- ✨ **2025 Design Standards** - Glassmorphism, smooth animations, video backgrounds
- 🌙 **Dark/Light Mode** - Full theme support with system preference detection
- 📱 **Fully Responsive** - Optimized for desktop, tablet, and mobile devices
- 🎬 **Single-Page App Mode** - Smooth transitions without page reloads
- ♿ **Accessible** - Keyboard shortcuts, ARIA labels, touch-friendly targets

### 📊 **Dashboard & Analytics**
- 📈 **Usage Statistics** - Track refactoring jobs, success rates, code changes
- 📝 **Job History** - Browse past refactors with full results
- 🔄 **Job Comparison** - Compare two refactoring runs side-by-side
- 📊 **Visual Charts** - 7-day activity trends and metrics

### 🚀 **Advanced Features**
- 💬 **Conversation Replay** - Step through agent reasoning with playback controls
- ⚙️ **Custom Instructions** - Guide agents with specific requirements
- ⭐ **Favorite Repositories** - Quick access to frequently used repos
- 📤 **Export Options** - Copy diffs or download as `.patch` files
- 🔔 **Toast Notifications** - Real-time feedback on all actions
- ⌨️ **Keyboard Shortcuts** - Power-user productivity features

---

## 🏗️ Tech Stack

### **Frontend** ⚛️
- **React 19.2** - Latest React with concurrent features
- **Next.js 15.5** - App Router, Server Components, optimized builds
- **TypeScript** - Full type safety across the codebase
- **TailwindCSS** - Utility-first styling with custom design system
- **shadcn/ui** - Accessible, customizable component library
- **Sonner** - Beautiful toast notifications
- **Prism React Renderer** - Syntax highlighting for code preview

### **Backend** 🐍
- **FastAPI** - High-performance async Python framework
- **AutoGen** - Microsoft's multi-agent orchestration framework
- **OpenAI GPT-4.1-mini** - Latest language model for intelligent refactoring
- **Python 3.11+** - Modern Python with type hints

### **Database & Cache** 💾
- **Supabase** - PostgreSQL with real-time subscriptions
- **Upstash Redis** - Serverless caching and rate limiting

### **External APIs** 🔌
- **GitHub REST API** - Repository content fetching
- **OpenAI API** - LLM-powered agent reasoning

### **Deployment** 🚀
- **Vercel** - Frontend hosting with edge optimization
- **Railway** - Backend deployment with auto-scaling

---

## 🎯 How It Works

### The Multi-Agent Pipeline

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌─────────────┐
│   PLANNER   │ → │  REFACTORER  │ → │  REVIEWER   │ → │  VERIFIER   │
│             │    │              │    │             │    │             │
│ • Analyze   │    │ • Generate   │    │ • Check     │    │ • Assess    │
│   codebase  │    │   diffs      │    │   quality   │    │   safety    │
│ • Create    │    │ • Apply      │    │ • Validate  │    │ • Verify    │
│   strategy  │    │   changes    │    │   style     │    │   behavior  │
└─────────────┘    └──────────────┘    └─────────────┘    └─────────────┘
```

1. **User Input** → Repository URL + refactoring goal
2. **Planner** → Analyzes structure, identifies targets, creates action plan
3. **Refactorer** → Implements changes as unified diff patches
4. **Reviewer** → Validates against best practices, suggests improvements
5. **Verifier** → Confirms safety, assesses risks, gives final verdict
6. **Output** → Diff, summary, and full agent reasoning for transparency

---

## 📖 User Guide

### 🎮 Using the Playground

1. **Enter Repository URL**
   - Paste any public GitHub repository URL
   - Example: `https://github.com/facebook/react`

2. **Optional: Specify Subfolder**
   - Focus on specific directories
   - Example: `packages/react-dom/src`

3. **Describe Your Goal**
   - Be specific about what you want to achieve
   - Example: *"Extract repeated validation logic into a shared utility"*

4. **Add Custom Instructions (Optional)**
   - Use presets: TypeScript, React, Performance, Testing, Accessibility
   - Or write your own specific requirements

5. **Run Refactor**
   - Watch the agent status as each processes
   - View real-time progress indicators

6. **Review Results**
   - **Diff Tab** - See exact code changes with syntax highlighting
   - **Summary Tab** - Overview of what was changed and why
   - **Rationale Tab** - Full reasoning from each agent
   - **Replay Tab** - Step through the agent conversation

### 📊 Using the Dashboard

- **History** - Browse all past refactoring jobs
- **Analytics** - View success rates, code change metrics, trends
- **Compare** - Select two jobs to compare side-by-side
- **Settings** - Configure webhooks and preferences

---

## 🎨 Design System

The application features a custom design system with:

- **Brand Colors** - Steel Blue, Deep Green, Warm Beige, Burnt Orange
- **Typography** - Inter for UI, JetBrains Mono for code
- **Spacing** - Consistent 4px grid system
- **Animations** - Smooth 300ms transitions, pulse effects for loading states
- **Dark Mode** - Full theme with carefully tuned contrast ratios

---

---

## 👨‍💻 Creator

**Created by Derril Filemon**

- 🔗 [GitHub](https://github.com/derril-tech)
- 💼 [LinkedIn](https://www.linkedin.com/in/derril-filemon-a31715319)

---

## 🙏 Acknowledgments

- **Microsoft AutoGen** - Multi-agent orchestration framework
- **OpenAI** - GPT-4.1-mini language model
- **Supabase** - Database and real-time features
- **Upstash** - Serverless Redis
- **Vercel** - Frontend hosting
- **Railway** - Backend deployment
- **shadcn/ui** - Beautiful component library

---

## 📄 License

MIT License - feel free to use this project for learning and inspiration.

---

<div align="center">


Built with ❤️ using React 19.2, Next.js 15, FastAPI, AutoGen, and OpenAI

[Live Demo](https://ai-refactor-buddy.vercel.app/)
</div>
