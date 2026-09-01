---
title: "A peek into the deployement of Just-Track-v2"
excerpt: "Basic cron jobs, database migrations and selecting among the most economical (fancy buzzword for free) backend services"
date: 2025-09-01
tags: ["Deployement", "DevOps"]
readTime: "5 min"
---

Once the initial frontend was live on Vercel, I had many decisions to make regarding the deployement of this project. Initially, Railway was a default choice, mostly since I'd seen many seniors reccomend it for backend projects, and it was indeed a great choice. However, once the initial few free credits ran out within a month, I had to look for another option, and fast, meanwhile still preserving the data I had on the database service on Railway.

## Enter Render
Enter Render, a cheaper alternative. Infact, for a personal student project this size, where I was practically not paying for hosting, it was perhaps the best option.
I migrated my database successfully to the Postgres instance on Render from the one on Railway, and we were ready to roll.
However, a major roadblock hit at this point.



## ...And we're offline
Render, despite being free, comes with a cost. The Render service spins down your app after 15 minutes of inactivity if you have a free account. This was a major issue, since I didnt know how to keep the service running all day without having to manually redeem it, moreover, every 15 minutes is pretty much a full time job at that point lol. The fix, after a few frantic searches, was a simple cron job. It worked pretty much simply by configuring a job to run every 10 minutes, which would in turn call a health endpoint on the app, allowing it to stay alive throughout the day, regardless of usage.

## Success!
And that's pretty much it! Only slightly annoying thing is the routine migration of the database instance every 1 month or so, but hey, anything's better than keeping a server alive by pinging it manually every 15 minutes ig.


<img src="/blog/cron-job.png" alt="Cron job dashboard" width="900">

The only con : A single failed job makes me anxious (as it should though)