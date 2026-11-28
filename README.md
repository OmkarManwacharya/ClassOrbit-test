# ClassOrbit — Coaching Management System Prototype

A responsive React + Vite prototype for Saraswati Coaching Classes, branded as ClassOrbit.

## Requirements
- Node.js 18+ and npm

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Demo access
There is no password in this prototype. Use the **Viewing as** selector in the top-right corner to switch between:
- Admin
- Teacher
- Student
- Parent

## Included working interactions
- Add student and teacher records
- Record daily attendance by batch and date
- Enter and publish examination marks
- Record fee payments
- Publish announcements
- Switch between four role views
- Search students and marks
- Data persists in the browser using localStorage

## Demo data and important limitations
This is a front-end prototype. It uses sample records and browser localStorage. It does not yet have a secure backend, real authentication, role enforcement, parent-child account linking, SMS/WhatsApp notifications, payment gateway, PDF receipt generation, or multi-device synchronization. The role selector is for demonstration only. Do not enter real student personal data.

## Suggested next development phase
1. Express + MongoDB backend and secure authentication.
2. Real user accounts and permission checks on the server.
3. Parent-to-student linking and multiple children per parent.
4. Attendance, exam, fee and receipt APIs with audit history.
5. Notifications and production deployment.
