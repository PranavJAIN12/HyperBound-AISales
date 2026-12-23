# HyperBound AI Sales (Prototype)

AI sales practice web application prototype built with **React** and **Supabase**.

**Live Demo:** [hyper-bound-ai-sales.vercel.app](https://hyper-bound-ai-sales.vercel.app)

---

## Overview

A frontend prototype exploring caller bot listings and user authentication flows using React and Supabase.

## Components

- `src/Components/CallerBots.js` — Caller bot selection interface
- `src/Components/Login.js` & `Signup.js` — Auth screens
- `src/Components/Navbar.js` — Top navigation
- `src/Components/client.js` — Supabase client initialization
- `src/PeopleData.js` — Sample persona data

## Tech Stack

- React (Create React App)
- Supabase (`@supabase/supabase-js`)
- OpenAI API configuration (`REACT_APP_OPENAI_API_KEY`)

## Getting Started

```bash
git clone https://github.com/PranavJAIN12/HyperBound-AISales.git
cd HyperBound-AISales
npm install
```

Configure `.env`:

```env
REACT_APP_OPENAI_API_KEY=
```

Run locally:

```bash
npm start
```

> **Note:** This is an early prototype. Avoid exposing secret API keys in client-side `REACT_APP_` environment variables for production use.
