# OppFinalProject

**Frontend** of the final project for the Object-Oriented Programming (OOP) course at UPTP.  
Developed using **TypeScript** and **Next.js**.

> ⚠️ This repository contains **only the frontend** of the project.

---

## 👨‍💻 Authors

This frontend was developed by:

- **Ignacio Elizeche**
- **Efraín Brítez**
- **Joaquín Fernández**
- **Fabián Ramos**

---

## 📘 Overview

This frontend implements core object-oriented concepts using a modern architecture with React and TypeScript. It includes reusable components, state management with hooks and contexts, and clean code organization with Tailwind CSS for styling.

---

## 🏗️ Project Structure

```

/
├── app/                # Main Next.js application
├── components/         # UI components
├── contexts/           # React Contexts
├── hooks/              # Custom Hooks
├── lib/                # Helpers and utility functions
├── middleware.ts       # Middleware (e.g., auth logic)
├── .env.example        # Sample environment file
├── next.config.js      # Next.js configuration
├── tailwind.config.ts  # Tailwind configuration
└── tsconfig.json       # TypeScript config

````

---

## 🛠️ Technologies

- TypeScript  
- Next.js (React)  
- Tailwind CSS  
- Modular architecture with Context API and Hooks

---

## 🚀 Getting Started

### Requirements

- Node.js 18 or newer (tested with Node 22) and npm
- The backend from [ramjavii/Backend_Delta](https://github.com/ramjavii/Backend_Delta) (C++/Qt REST API on port 8080)

### 1. Start the backend

```bash
git clone https://github.com/ramjavii/Backend_Delta.git
cd Backend_Delta
cmake -S . -B build -G Ninja && cmake --build build
DELTA_JWT_SECRET="$(openssl rand -hex 32)" ./build/RestApiServer   # http://localhost:8080
```

If the backend is not reachable, the frontend falls back to a local demo login so the UI can still be explored.

### 2. Run the frontend

```bash
git clone https://github.com/ramjavii/Frontend-delta.git
cd Frontend-delta
npm install
npm run dev            # http://localhost:8081
```

For a production build:

```bash
npm run build
npm start -- -p 3000   # http://localhost:3000
```

### Configuration

The API address comes from `NEXT_PUBLIC_API_BASE_URL` in `.env.local` and defaults to `http://localhost:8080`.
Change it there if the backend runs on another host or port. `.env.example` lists the optional AWS Cognito
settings, which are off by default (`NEXT_PUBLIC_USE_AWS_COGNITO=false`).

### Checks

```bash
npx tsc --noEmit -p .   # type check
npm run lint            # ESLint
```

---

## 📬 Contact

For inquiries, reach out via GitHub:
[https://github.com/ramjavii](https://github.com/ramjavii)

---

## 🔗 APA Reference

> Elizeche, I., Brítez, E., Fernández, J., & Ramos, F. (n.d.). *OppFinalProject* \[GitHub repository frontend]. GitHub. [https://github.com/ramjavii/Frontend-delta](https://github.com/ramjavii/Frontend-delta)
