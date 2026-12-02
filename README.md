# UZNR Crne Gore — website redesign

A complete redesign and rebuild of **[uznr.me](https://uznr.me)**, the website of the
Association for Occupational Safety of Montenegro (*Udruženje zaštite na radu Crne Gore*).
The current site runs on WordPress; this version is a custom web application with a
bilingual public site and an admin built around how the association publishes its content.

**▶ Demo: [uznr.netlify.app](https://uznr.netlify.app)** · Current site: [uznr.me](https://uznr.me)

> **Source code is private.** A code walkthrough is available on request.

## Screenshots

**Home page**

![Home page](docs/pocetna.jpg)

**Legislation** — document cards with an in-page PDF preview and download

![Legislation](docs/regulativa.png)

**On a phone**

<img src="docs/telefon.jpg" alt="Home page with the latest news on a phone" width="320">

## What the redesign brings

- **New design** — a modern, consistent look that works from phone to wide screen.
- **Two languages** — Montenegrin and English, switched with one click.
- **Clear structure** — news, legislation, publications, library, archive, projects,
  press, job ads, questions and answers, about and contact.
- **Documents** — laws and regulations as cards with a PDF preview in the page and a download button.
- **Search** across the whole site, right in the header.
- **Contact form** with a confirmation e-mail.
- **Admin in Montenegrin** — the association edits news, documents and pages itself,
  with the admin grouped the way the staff actually work.

## My role

Sole developer: redesign, frontend, REST API, admin and deployment.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | Vue 3, Vite, vue-i18n, Vue Router |
| Backend | Python, Django, Django REST Framework |
| Hosting | Netlify (frontend), Render (API, media and admin) |
