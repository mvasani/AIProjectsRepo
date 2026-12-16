# VibeTrack - Event Planning & Analytics

**VibeTrack** is an event-planning website that helps organizers run events more smoothly and see how they perform. Its product direction combines event setup, attendee management, check-in, and post-event insights and event email marketing to past attendees in one place.

Built by **Chingu Voyage 63 - Tier 2 - Team 22**.

**Website Link:** [https://vibetrack-events.netlify.app/](https://vibetrack-events.netlify.app/)


---

## Project Overview

Event organizers need to coordinate various aspects of the event to ensure its success. They also need to gauge event success by reviewing data such as the number of people who attended the event, their demographics, and how the event performed against expectations among others. **VibeTrack** makes these details easier to track, review, and act on. Also, the app automatically sends emails to local past attendees that attended any event at a geographic location if there are new events booked at the location.

## Core Functions

Login Page

<p align="center">
  <img src="docs/images/LoginPage.png" alt="VibeTrack Login Page" width="620" />
</p>

Guest Dashboard

<p align="center">
  <img src="docs/images/GuestDashboard.png" alt="VibeTrack Login Page" width="620" />
</p>

Concerts Page

<p align="center">
  <img src="docs/images/ConcertsScreen.png" alt="VibeTrack Login Page" width="620" />
</p>

Calendar Page

<p align="center">
  <img src="docs/images/CalendarScreen.png" alt="VibeTrack Login Page" width="620" />
</p>

Attendees Page

<p align="center">
  <img src="docs/images/AttendeesScreen.png" alt="VibeTrack Login Page" width="620" />
</p>

Check-In Summary Page

<p align="center">
  <img src="docs/images/CheckInSummaryScreen.png" alt="VibeTrack Login Page" width="620" />
</p>

Analytics Page

<p align="center">
  <img src="docs/images/AnalyticsScreen.png" alt="VibeTrack Login Page" width="620" />
</p>

Event History Page

<p align="center">
  <img src="docs/images/EventHistoryScreen.png" alt="VibeTrack Login Page" width="620" />
</p>


### Product Goals

1. **Simplify event organizing:** Allow management and review of event and attendee information.
2. **Make check-in easier:** Track attendee check-ins and demographic information.
3. **Turn event data into insights:** Summarize attendance, demographic, and revenue information in a way that is easy to understand.
4. **Promote events for loyalty:** Send notifications for future events to attendees based locally in a given geographic location.

## Tech Stack

| Area                                  | Technology                                                      |
| :------------------------------------ | :-------------------------------------------------------------- |
| **Frontend**                          | React 19, TypeScript 6, Vite 8, Tailwind CSS 4                  |
| **Backend**                           | Firebase 13, Netlify functions                                  |
| **AI**                                | Anthropic - Promotions, Gemini - Analytics                      |
| **Calendar Management**               | FullCalendar                                                    |
| **Data visualization and analytics**  | Recharts                                                        |
| **Icons**                             | Lucide React                                                    |
| **Email Delivery**                    | Nodemailer                                                      |
| **Data Validation**                   | Zod                                                             |
| **Date and time handling**            | Temporal Polyfill                                               |
| **CI**                                | GitHub Actions                                                  |
| **Workspace management**              | npm workspaces                                                  |

## Getting Started

### Prerequisites

- Node.js 20.19+ or 22.12+ (required by Vite 8)

### Install and run

1. Clone the repository and enter the project directory:

   ```bash
   git clone https://github.com/chingu-voyages/V63-tier2-team-22.git
   cd V63-tier2-team-22
   ```

2. Install the dependencies:

   ```bash
   npm ci
   ```

3. Start the client and server together:

   ```bash
   npm run dev
   ```

   - Client: http://localhost:5173



## Development Commands

| Command                                 | Description                                     |
| :-------------------------------------- | :---------------------------------------------- |
| `npm run dev`                           | Start the client and server in development mode |
| `npm run dev:client`                    | Start only the Vite client                      |
| `npm run dev:server`                    | Start only the Express server                   |
| `npm run build`                         | Build both workspaces                           |
| `npm run test:client`                   | Run the client test suite                       |
| `npm run test:server`                   | Run the server test suite                       |
| `npm run db:migrate --workspace=server` | Apply database migrations                       |

The GitHub Actions workflow runs the client and server test runners and builds both workspaces on pushes and pull requests.

## Architecture

```mermaid
flowchart LR
    Browser[Organizer] --> Client[React and Vite client]
    Client --> API1[Firebase]
    Client --> API2[Netlify Functions]
    Client --> API3[Event performance analytics, promotional content]
    
```
## Repository Structure

```text
V63-tier2-team-22/
│
├── docs/
│   └── Team and Sprint documentation
│
├── vite-project/
│   ├── public/
│   │
│   ├── netlify/
│   │   └── functions/
│   │
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   │     └── components/
│   │   │     └── images/
│   │   │     └── pages/
│   │   ├── functions/
│   │   ├── firebase/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── services/
│   │   └── types/
│   │
│   ├── index.html
│   └── package.json
│
└── README.md
```

---
## Meet the Team

| Name                  | Role                    | Links                                                                                                                  |
| :--- | :---           | :--- |
| **Cameron Frazier**   | Developer               | [GitHub](https://github.com/CameronIFrazier) / [LinkedIn](https://www.linkedin.com/in/cameron-frazier-452b06383/)      |
| **Damaris Saavedra**  | Developer/Product Owner | [GitHub](https://github.com/damarisaavedra25) / [LinkedIn](https://www.linkedin.com/in/damaris-saavedra/)              |
| **Luna Dong**         | UX Designer             | [GitHub](https://github.com/Luna4423-arch) / [LinkedIn](https://www.linkedin.com/in/ling-dong-801b131aa/)                   |
| **Chloe Jo**          | Developer               | [GitHub](https://github.com/chloejo-dev) / [LinkedIn](https://www.linkedin.com/in/chloe-hyeyoon-jo/)                   |
| **Maneesh Vasani**    | Scrum Master            | [GitHub](https://github.com/mvasani) / [LinkedIn](https://www.linkedin.com/in/maneeshvasani/)   |

## What We Learned

VibeTrack helped us plan, design, implement and learn in an iterative way over the last few weeks. The experience highlighted the importance of having clear goals and communicating often to ensure that the team is working on a common outcome.

The Voyage allowed us to develop a working application from the guidelines and requirements given to us while allowing us to come up with the design and implementation details.


---

## Acknowledgements

We would like to thank Chingu for providing a platform and guidance that allows people from different locations of the world create a software product through collaboration.

And thank you to every member of Team 22 for the time, ideas, development work, design, discussions, challenges, decisions, and collaboration that made this a fun voyage.
