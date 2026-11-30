# CyberCheck

A quiz app about digital rights, accessibility and intersectionality online, for students and professionals.

## About this project

CyberCheck was my very first bootcamp project: a quiz app in vanilla JavaScript, without frameworks or a backend.

In April 2026, after my first capstone, I rebuilt it as a full-stack app. This time I tried something new, just for fun: I let Claude Code rewrite the app from JS to TS, and also style it completely with Tailwind. I only guided it. In other words, vibe coded.

## What happened

While testing, I found a critical bug that Claude Code had missed: the login accepted any password.

Because the quiz is about digital rights, I wanted to build security aspects properly into it: hashed passwords with bcrypt, rate limiting and JWT sessions. It would have felt absurd to build a quiz about digital rights that does not protect its own users.

I could read the code well enough to spot these problems. But at that point I could not have fixed them without AI.

## What I learned

Vibe coding is not for me. I was mostly watching, and in the end I had more work, because I had to find out what had happened where. And I lost control over my own project.

At my learning level, I want to understand what my code does. That is the main thing I took away.

## Looking back (November 2026)

During the bootcamp, I have let AI write most of my READMEs and tickets, because of time pressure and the pressure to keep up. I have used them like instruction sheets, adapted to my level, and in that moment using AI helped me.

Today I see it more critically. If you hand everything over to an AI, you lose the parts where learning happens: thinking things through, reflecting and applying them yourself.

It also makes me wonder: Is AI presented as if there was no other way, as if you could only keep up by using it? Is it true that the future of developers lies in mostly reading and checking code, but not writing it anymore? And if you can't write a single line of code anymore, are you really able to understand what is happening? And can you then truly still find bugs and security gaps?

These questions are why I am rewriting my READMEs now, in my own words.

## Tech stack

Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS, shadcn/ui, MongoDB with Mongoose, NextAuth.js v5, bcryptjs, Zod, React Hook Form

## Getting started

```bash
cp .env.example .env.local
# add your MONGODB_URI and NEXTAUTH_SECRET

npm install
npm run db:seed
npm run dev
```
