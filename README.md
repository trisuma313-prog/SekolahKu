# Ayo Ngaji

A role-based learning and management web application built with **Next.js**, **TypeScript**, **Tailwind CSS**, and **Supabase**.

**Repository:** [github.com/trisuma313-prog/SekolahKu](https://github.com/trisuma313-prog/SekolahKu)

## Overview

Ayo Ngaji provides a structured digital workspace with isolated routes and views per user role instead of relying on a single shared dashboard.

> **Status:** Active Development (evolved from the SekolahKu codebase)

## Key Features

- **Role-Based Dashboard Isolation:** Dedicated experiences for **Teachers/Mentors**, **Students**, and **Administrators**.
- **Typed Full-Stack Structure:** TypeScript components integrated with Supabase authentication and relational data storage.
- **Responsive Interface:** Tailwind CSS layouts designed for desktop and mobile workflows.

## Tech Stack

- **Framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Authentication & Database:** Supabase

## Local Setup

`powershell
git clone [https://github.com/trisuma313-prog/SekolahKu.git](https://github.com/trisuma313-prog/SekolahKu.git)
cd SekolahKu
npm install
`

Create .env.local (never commit secret keys):

`env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
`

Run locally and verify before pushing:

`powershell
npm run dev
npx tsc --noEmit
npm run build
`

## Author

Built and maintained by **Tri Sudarmawan** — [GitHub](https://github.com/trisuma313-prog)
