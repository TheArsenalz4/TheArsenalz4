# ReflexIA

![ReflexIA](../assets/projects/reflexia.png)

AI-guided reflection: helps student teachers analyze critical incidents from their practicum, with teachers reviewing the AI hints.

[Live app](https://reflex-ia-iota.vercel.app/) · [Frontend](https://github.com/gvbr-iel/reflexIA) · [Backend](https://github.com/jimm-96/reflexIA_BackEnd)

## The problem

Pedagogy students need guidance to turn classroom experiences into structured reflection: identify, analyze, theorize and transform.

## How the AI works

In the first workshop, students can ask for hints that prompt them to think deeper, without writing for them. Sensitive data is detected before anything is sent to the AI. Teachers stay in control: they can edit those hints, give feedback and grade.

## Features

- Three roles: student, supervising teacher and administrator
- Theory framework with a quiz
- Four workshops to analyze a critical incident
- Student progress tracking and an innovation library

## The project

Built from scratch by a team of 4 for the director of the Physical Education teaching program at Universidad Central de Chile, as part of two courses: Software Engineering and Application Programming. It is not an official university product.

We gathered requirements, planned and documented the system, and iterated based on the client's feedback.

## Access management

- Only institutional emails authorized by an administrator can get in, added one by one or in bulk.
- Each authorized person receives an automatic email invitation to create their password.
- Administrators manage roles and can revoke or restore access.

## My role

Full-stack developer, also involved in requirements gathering and planning.

**End to end**
- Email invitations and password flows with Brevo

**Frontend**
- Project foundation: setup, design system with Tailwind CSS, shared components, role-based layouts and routes
- Whitelist management screen: single and bulk additions with preview, filters and access revocation
- Supervising teacher dashboards: student progress, deadlines and attempts
- Much of the integration with the Django API
- Removed Firebase and set up the Vercel deployment

**Backend**
- Theory questions, quiz attempts and reflections
- Workshop answer storage and attempt limits for AI prompts

**Team, client and quality**
- Attended every client meeting, including a one-on-one, and demoed the final product on screen
- Wrote tests for features I integrated, plus documentation

## A challenge I solved

Render's free tier blocks SMTP, so I sent invitation and password emails through Brevo's HTTPS API.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, React Router, Python, Django REST Framework, TiDB, OpenRouter (AI), Brevo, Jest, React Testing Library, Vercel, Render

## Status

Deployed. It will be used once the program's students begin their practicum. A .cl domain is coming soon.

[Back to profile](https://github.com/TheArsenalz4)
