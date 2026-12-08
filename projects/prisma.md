# Orquesta Prisma: Sheet Music Organizer

![Orquesta Prisma: Sheet Music Organizer](../assets/projects/prisma.png)

A shared sheet music catalog for a youth orchestra: the director uploads, musicians download.

[Live app](https://orquesta-prisma.vercel.app/)

## The problem

The orchestra's sheet music was disorganized, and young musicians need the latest version of their part without waiting for printed copies. The app keeps every part in one organized catalog, designed to make sharing them faster.

## The project

Built by a team of 4 for Orquesta Prisma, a children's and youth orchestra with fewer than 30 musicians, as part of the Integration Workshop 2 course. The client is the orchestra's director, external to the university.

## Features

- The director manages instruments and pieces, and uploads, publishes, hides or replaces each part
- Musicians enter with the orchestra's access code, without creating an account
- Each musician picks their instrument to view and download their part
- PDFs and images are converted to WebP in the browser

## Why an access code instead of accounts

The musicians are children and teenagers, so we chose not to ask them for personal data: a shared access code keeps the sheet music private without creating accounts. Chile's upcoming data protection law (Law 21.719), which gives minors' data special protection, was part of that decision.

## My role

Full-stack developer, also involved in planning and software engineering.

**Client and planning**
- Took an active part in the meeting with the director
- Created a 23-screen prototype in Claude Design and the presentation for the director
- Chose the tech stack and organized the work with issues, sprints and milestones in GitHub Projects

**Software engineering**
- Worked on user stories, requirements, use cases and the data model
- Defined visual identity, architecture decisions and team Git workflow

**Frontend**
- Project foundation with React, Vite, TypeScript and Tailwind CSS
- Landing page and director dashboard
- In-browser conversion of PDFs and images to WebP

**Backend and security**
- Access rules (row-level security) and private storage for sheet music
- Server-side access code validation, director role and attempt limits
- Director sign-in with Supabase Auth and password recovery emails

**Infrastructure**
- Vercel deployment and a scheduled task that keeps Supabase active

## A challenge I solved

Musicians have no accounts, so I had to protect a shared access code without asking for personal data, using server-side validation and attempt limits.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Base UI, React Router, Supabase, Vercel

## Status

Deployed. The orchestra plans to start using it in 2027.

[Back to profile](https://github.com/TheArsenalz4)
