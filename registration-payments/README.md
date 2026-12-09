# Registration & Payments Platform

A live platform for a community association in Riyadh, built with AI coding agents.

Families register for programs, staff review applications through an admin panel, and participants pay online through a Saudi bank’s hosted checkout.

![Program registration page](program.png)

*Participants can review program details and register. Edited to use sample data.*

![Administrative dashboard](admin-dashboard-sample.png)

*The admin dashboard shows requests, program occupancy and activity. Edited to use sample data; this illustrates a separate example.*

![Registration requests](admin-requests-sample.png)

*Staff can filter requests and select one for review. Edited to use sample data; this illustrates a separate example.*

## How I built it

I directed AI coding agents through planning, implementation and testing. I made the product and payment decisions, approved plans, and used separate agents to review code and security before changes were committed.

## Checking the work

During a security review, an agent found a potential race condition in the payment flow. The agents reproduced it, fixed it using database locks and a total check, and added regression tests. I also tested the live payment and refund flows myself using one-riyal transactions.

## Stack

Next.js · TypeScript · Supabase · PostgreSQL · Vercel · Vitest · Playwright

*Source code is private client work.*
