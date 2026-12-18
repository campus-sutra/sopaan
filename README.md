# Sopaan: online demo

Sopaan is an online learning platform that a college, school, training centre or company can run on its own server.

**Open the demo:** https://campus-sutra.github.io/sopaan/

- The website: home, courses, course pages, programmes, teachers, and certificate checking.
- The web app: https://campus-sutra.github.io/sopaan/app/
- The phone pages (the same pages the Android app opens): https://campus-sutra.github.io/sopaan/m/

## How the demo works

There is no server. The whole of Sopaan, with its database, runs inside your browser. The first visit loads about 17 MB once.
Everything you do stays in your own browser: other people do not see it, and nothing is sent anywhere.
Use **Demo · data stays in your browser → Reset demo data** to start again with the original sample data.

All people, courses and certificates are invented. Sample sign-ins (the Demo panel signs you in with one click):

| Who | Email |
|---|---|
| Learner | `learner@sopaan.example` |
| Instructor | `farah@sopaan.example` |
| Coordinator | `coordinator@sopaan.example` |
| Administrator | `admin@sopaan.example` |

Password for all: `sopaan demo 2026`

These need a real Sopaan server and do not work in the demo: sending emails and SMS, the link with a college ERP,
and sign-in through an institution.

This repository holds only the built files. It is rebuilt from the Sopaan source with `publish-pages.ps1`.
