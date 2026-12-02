# UZNR Crne Gore — association website

Website of the Association for Occupational Safety of Montenegro (*Udruženje zaštite
na radu Crne Gore*): a bilingual public site and an admin where the association edits
its own content.

**▶ Demo: [uznr.netlify.app](https://uznr.netlify.app)**

> **Source code is private.** A code walkthrough is available on request.

![Home page](docs/pocetna.jpg)

**Legislation** — document cards with an in-page PDF preview and download

![Legislation](docs/regulativa.png)

**On a phone**

<img src="docs/telefon.jpg" alt="Home page with the latest news on a phone" width="320">

## What it does

- **Bilingual public site** — Montenegrin and English.
- **Sections** — news, legislation, publications, library, archive, projects, press,
  job ads, questions and answers, about and contact.
- **Documents** — cards with an in-page PDF preview and download.
- **Contact form** with a confirmation e-mail.
- **Admin** in Montenegrin, grouped for the people who actually use it.

## My role

Sole developer: design, frontend, REST API, admin and deployment.

## Tech stack

| Area | Technology |
| --- | --- |
| Frontend | Vue 3, Vite, vue-i18n |
| Backend | Python, Django, Django REST Framework |
| Hosting | Netlify (frontend), Render (API, media and admin) |
