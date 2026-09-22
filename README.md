# inbox-agent
AI-powered email command center for email classification, action suggestions, and human-in-the-loop workflows.
# Inbox Agent 📧🤖

An AI-powered email command center that helps users organize incoming emails, identify important messages, and prepare next actions.

## 🚀 Features

* 📩 Email classification
* 🚨 Urgent email detection
* 💬 Response-required emails
* 📅 Meeting-related email identification
* 💼 Job and internship opportunity extraction
* ✍️ AI-assisted reply drafting
* 👤 Human-in-the-loop review workflow
* ⭐ Star, archive and complete actions
* 🔄 Rerun email processing
* 🎙️ Voice commands
* ⚙️ Assistant name and settings
* 📆 Work, study and personal scheduling workflows

## 🛠️ Tech Stack

### Frontend

* React
* TypeScript
* Vite
* Tailwind CSS

### Backend

* Node.js
* Express
* TypeScript

### Database

* PostgreSQL
* Drizzle ORM

### API & Validation

* OpenAPI
* Zod

## 🏗️ Architecture

The application follows a full-stack architecture with a React frontend communicating with an Express API server and PostgreSQL database.

OpenAPI is used as the API contract, while Zod provides validation.

The application follows a human-in-the-loop approach: the system can classify emails and prepare suggested actions, while the user remains in control of reviewing and executing those actions.

## 🎯 Problem

Managing a large inbox can make it difficult to identify urgent messages, respond to important emails, and notice opportunities such as jobs and internships.

Inbox Agent aims to turn a traditional inbox into an actionable workspace.

## 💡 Key Learning

This project helped demonstrate:

* Full-stack TypeScript development
* REST API design
* Database integration
* API validation
* AI-assisted workflows
* Human-in-the-loop system design
* Frontend state management
* Modular project architecture

## ⚠️ Current Scope

The current implementation uses an API-backed demo inbox. Gmail and Calendar integrations require authorized connections and are not represented as fully automatic integrations in the current demo.

## 📌 Future Improvements

* Gmail API integration
* Calendar integration
* Production LLM integration
* Automatic email synchronization
* Smarter email prioritization
* Analytics dashboard
* Multi-account email support
