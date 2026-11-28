# Inbox Agent 📧🤖

**Inbox Agent** is an AI-powered email management platform designed to make handling emails easier and more organized. Instead of going through every email manually, users can quickly identify important messages, understand what needs attention, and decide what to do next.

The goal is to turn a regular inbox into a smart workspace where users can manage their emails without missing important updates, meetings, or career opportunities.

##  Features

- **Email Classification:** Automatically organizes emails into relevant categories.
- **Urgent Email Detection:** Highlights messages that may need immediate attention.
- **Response Tracking:** Identifies emails that require a reply.
- **Meeting Detection:** Recognizes emails related to meetings and schedules.
- **Job & Internship Opportunities:** Helps identify career-related emails and extract useful information.
- **AI-Assisted Replies:** Generates reply suggestions to save time.
- **Human-in-the-Loop Workflow:** Allows users to review suggestions before taking action.
- **Email Management:** Star, archive, or mark emails as completed.
- **Reprocessing:** Run email processing again whenever needed.
- **Voice Commands:** Interact with the assistant using voice.
- **Personalized Settings:** Customize the assistant's name and preferences.
- **Work, Study & Personal Planning:** Supports different scheduling and productivity workflows.

##  Tech Stack

**Frontend**
- React
- TypeScript
- Vite
- Tailwind CSS

**Backend**
- Node.js
- Express
- TypeScript

**Database**
- PostgreSQL
- Drizzle ORM

**API & Validation**
- OpenAPI
- Zod

##  How It Works

Inbox Agent uses a full-stack architecture where the React frontend communicates with a Node.js and Express backend, which handles application logic and database operations.

PostgreSQL stores the application's data, while Drizzle ORM helps manage database interactions. OpenAPI defines the API structure, and Zod is used to validate incoming data.

One of the main ideas behind this project is keeping the user in control. The system helps classify emails and suggest possible actions, but users can review everything before deciding whether to proceed.

##  Why I Built This

Managing emails can become time-consuming, especially when important messages get buried among regular updates, notifications, and promotional emails.

I wanted to explore how AI could make this process more manageable by helping users:

- Find important emails faster.
- Recognize messages that need a response.
- Keep track of meetings and opportunities.
- Prepare replies without starting from scratch.
- Manage everyday tasks from one place.

That's how Inbox Agent came together — an attempt to make email management smarter and more practical.

##  What I Learned

Building this project gave me hands-on experience with:

- Developing a full-stack application using TypeScript.
- Connecting a React frontend with an Express backend.
- Designing and working with REST APIs.
- Managing PostgreSQL databases using Drizzle ORM.
- Implementing API validation with Zod.
- Exploring AI-assisted workflows.
- Managing frontend state and application logic.
- Designing human-in-the-loop systems.
- Structuring a project into reusable and maintainable modules.

##Current Implementation

The current version works with an API-backed demo inbox. It demonstrates the email management workflow and its features without requiring a live email account.

Gmail and Google Calendar are not yet fully integrated. These features will require authorized API connections in a future version.

##  What's Next?

There is still plenty of room to improve Inbox Agent. Some features I would like to work on next include:

- Connecting Gmail using the Gmail API.
- Adding Google Calendar integration.
- Integrating a production-ready LLM for smarter email understanding.
- Supporting automatic email synchronization.
- Improving email prioritization based on user preferences.
- Building an analytics dashboard to track inbox activity.
- Supporting multiple email accounts.

**Inbox Agent is an ongoing project focused on exploring practical AI applications, full-stack development, and smarter productivity workflows.**
