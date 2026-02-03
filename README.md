# Strapi Internship Task – Local Setup

This repository contains the work completed for the internship onboarding task, including cloning the Strapi repository, running Strapi locally, starting the Admin Panel, creating a sample content type, pushing changes to GitHub.

---

1. Clone the Strapi Repository

The official Strapi source repository was cloned from GitHub:

```bash
git clone https://github.com/strapi/strapi.git
```

This repository is a monorepo containing:

packages/ → Strapi core framework source
examples/ → Sample projects
docs/ → Documentation

2. Run Strapi Locally

To run Strapi locally in a stable development environment, a new project was created using the official Strapi CLI:

```bash
npx create-strapi-app my-project --quickstart
```
This sets up Strapi automatically with:

SQLite database
Admin Panel
Development server

3. Start the Development Server

Navigate into the project directory:

```bash
cd my-project
```

Start Strapi in development mode:

```bash
npm run develop
```

4. Start Admin Panel

After running the server, the Admin Panel is available at:

```bash
http://localhost:1337/admin
```

An admin account was created to access the dashboard.

5. Create Sample Content Type

A sample collection type was created using the Content-Type Builder:
Content Type: Product

Fields added:
title (Text)
price (Number)
description (Rich Text)

This content type can be managed through:
Content-Type Builder → Product

6. Push Setup to GitHub Repository

Changes were committed and pushed to GitHub:
```bash
git checkout -b strapi-setup
git add .
git commit -m "Strapi local setup + Product content type"
git push -u origin strapi-setup
```
A Pull Request was then created for review.
