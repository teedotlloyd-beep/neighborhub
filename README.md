# NeighborHub

**A ServiceNow app that connects residents to job, food, housing and transportation help. Residents ask once, and the team follows up until the help arrives.**

Capstone project for the **RiseUp with ServiceNow Professionals Program** (presented Nov 19, 2026). Built by a five-person team called **Hub Squad**.

> All people, organizations and data in this project are fictional. Maple County, its 12 partner organizations and its 31 programs were created for the demo.

![Portal home](screenshots/01-nbh-portal-home.png)

## The problem

Help exists, but it is hard to find and easy to lose.

- **Scattered:** programs live on many websites, flyers and phone lists.
- **Lost requests:** requests arrive by email, phone and walk-in, and nobody owns them.
- **No follow-up:** after a referral, no one checks whether the resident actually got help.

## The solution

NeighborHub makes the team the middle person. A resident asks for help once. A coordinator refers them to the right partner and follows up until the help arrives.

| Piece | What it does |
|---|---|
| **Resident portal** | Request Assistance form, My Requests, Resident Help articles, guided tours |
| **Hub-Bud chat assistant** | Starts a request or checks status in a few taps, and points anyone who types words like "emergency" to 911 or 211 |
| **Coordinator workspace** | Opens straight to the request queue, with referrals one tab away |
| **Impact dashboard** | Requests by service area and category, referral decisions, overdue follow-ups |

## How a request flows

1. **Ask:** the resident asks through the portal or Hub-Bud. Household info fills in from the profile.
2. **Route:** the intake flow and business rules set the priority and assign a coordinator by category.
3. **Review:** the coordinator works the request in the workspace.
4. **Refer:** the Assign Partner Referral flow sends it to the partner and checks the program's requirements (active, age, income, county and area).
5. **Decide:** the partner approves or declines with a reason. The resident sees the result in My Requests.
6. **Follow up:** a follow-up flow and a nightly check flag anything overdue for the coordinator.

Leadership sees each step on the impact dashboard.

## What each user needed

- **Residents:** ask for help once, see the status of every request, keep income and household details private.
- **Coordinators:** one queue of new requests, automatic routing and priority, and a way to refer and track follow-ups.
- **Partners:** see only the referrals sent to them, and approve or decline with a reason.
- **Leadership:** see where people need help most, spot overdue referrals, read-only access to the numbers.

## Built with

Everything is native ServiceNow.

- **Scoped application** with 4 custom tables (Task-based requests and referrals)
- **Service Portal:** custom portal, record producer, catalog client scripts
- **Flow Designer:** 4 flows (intake, partner referral, follow-up, nightly check)
- **Server-side JavaScript:** business rules, Script Includes, UI actions, a scheduled job
- **Roles and ACLs:** 6 roles, record-level and field-level ACLs, tested by impersonating each user type
- **Workspace:** coordinator workspace that opens on the request list
- **Virtual Agent:** Hub-Bud, built with keyword topics and custom branding
- **Knowledge Base and Guided Tours:** help articles and 3 guided tours
- **Reports and dashboard:** impact dashboard for leadership
- **Notifications:** emails to residents and staff at each step
- **Import Sets:** partners, programs and demo data loaded from Excel
- **Agile:** stories, sprints and a shared task board

## Screenshots

| | |
|---|---|
| ![Resident Help and Hub-Bud](screenshots/04-nbh-resident-help-and-hub-hub-chat.png) **Resident Help articles and Hub-Bud chat** | ![My Requests](screenshots/02-nbh-my-requests-and-referrals.png) **My Requests with referral decisions** |
| ![Guided tour](screenshots/03-nbh-welcome-guided-tour.png) **Guided tour for new residents** | ![Impact dashboard](screenshots/07-nbh-impact-dashboard.png) **Impact dashboard for leadership** |
| ![Community Resources](screenshots/05-nbh-community-resources.png) **Community Resources** | ![Coordinator queue](screenshots/06-nbh-assigned-to-coordinator.png) **Requests assigned to a coordinator** |

## Challenges and what we did

- **No Now Assist access.** We could not use ServiceNow's AI chat assistant, so we built Hub-Bud from keyword topics and branded the chat ourselves.
- **Field names did not match our guides.** The instance was on a newer release than our build guides, so we checked every table and rewrote our scripts and guides to the real names.
- **Security that really works.** An ACL with no role grants nothing, and some user fields were out of reach. We used role-based ACLs, then logged in as each user type to prove it.
- **Five builders, one instance.** Changes could overlap, so we set clear owners per area, wrote Agile stories and held regular check-ins.

## What we would build next

- Automatic referral creation once a request is approved
- Partner self-service for updating their own programs and requirements
- Text message status updates for residents without email
- More languages for the portal, emails and Hub-Bud
- Now Assist for Hub-Bud, so it can answer in natural language
- One-click emergency help for older residents, with an instant alert to the coordinator

## My role

**Scrum Master and developer.** I wrote the project plan and ran the Agile process, wrote most of the server-side and client-side scripts and flows, presented the four Flow Designer flows, and was creative director for Hub-Bud (its name, look and branding).

## The team

Hub Squad: Craig Labrie (Product Owner / Developer), Dominique George (QA / Developer), Reena Rani (Project Manager / Developer), Thomas Pfister (Business Analyst / Developer) and Tonieka Lloyd (Scrum Master / Developer).

## About this repo

NeighborHub runs on a ServiceNow instance and is not publicly hosted, so there is no live demo. Instead, this repo includes:

- **[Intro video](NeighborHub_Intro_Video.mp4):** the 1-minute opener from our presentation, on why we built NeighborHub
- **[Demo video](neighborhub-demo.mp4):** a silent walkthrough of a resident asking for help and a coordinator working the request
- **[Final presentation (PDF)](NeighborHub_Presentation_for_GitHub.pdf):** the capstone slides (the intro video is a separate file above)
- **Screenshots** of the working app (above)
