# My Finance Minna: Financial Wellbeing for Women

A website for a real client, built as a University of London (Goldsmiths) Web Development project (CM1040) and then taken further after submission.

Client: **Minna Schmidt**, a financial coach who spent 15 years at McKinsey & Company and BlackRock before starting her own coaching business for women.
Author: **Mizuki Matsuda**

## Three versions of the same project

| Version | What it is | Link |
|---|---|---|
| **Submitted to UoL** | The original Bootstrap 5 build, delivered to the client | [Live site](https://dazzling-toffee-15a86a.netlify.app/) · [Project report](https://dazzling-toffee-15a86a.netlify.app/report) · [Code](https://github.com/MatzdaMizuki/myFinanceMinna) |
| **Enhanced (this repo)** | The same content rebuilt on a purchased design theme, with a pink and black identity and a refreshed logo. It keeps the client review carousel, the in-page Calendly booking and the two Instagram videos from the submitted version | [Live demo](https://matzdamizuki.github.io/MatzdaMizuki-myFinanceMinna-ascend/) |
| **Live version by a designer** | The client later worked with a professional designer, and this is the polished site she runs today | [minnaschmidt.com](https://minnaschmidt.com/) |

Seeing the three side by side is the point of the project: a student build that grew into a real business site.

![Home page, desktop](screenshots/home-desktop.png)

| Courses | Resources | Mobile |
|---|---|---|
| ![Courses](screenshots/courses-desktop.png) | ![Resources](screenshots/resources-desktop.png) | ![Mobile home](screenshots/home-mobile.png) |

## Introduction

The project started as a coursework assignment and turned into a genuine business engagement. Minna recently began her career as a financial advisor. Instead of a traditional newsletter, she shares her insights on Instagram, with a focus on the importance of investing. Her main audience is women, whom she wants to empower to reach financial wellbeing. She had already put together a PowerPoint "brochure" saved as a PDF, and the goal of the project was to turn that brochure into a cohesive website. One page of the site is an archive of her Instagram posts, working as a modern newsletter.

## Purpose of the website

The site offers financial wellbeing coaching for women. Minna helps clients build their "balance sheet", a full picture of their finances, including how to manage monthly and yearly cash flows. Many women, even in high-paying roles, have not started investing and have parts of their finances in disarray. The site promotes a 6-week coaching programme and offers free resources for self-study and a newsletter archive.

## Site structure

| Page | Role |
|---|---|
| **Home** | A strong opening message about investing and financial wellbeing. Three calls to action sit below the fold ("Read my newsletter", "Book the free intro session", "Reserve a seat for the course"). They also work as an index, which helps mobile users whose menu is collapsed. |
| **Our Story** | Minna's personal journey: the dream-home moment that made her realise the importance of investing. Client testimonials appear in a carousel, with a Calendly widget at the bottom for booking a free intro chat. |
| **Resources** | Her curated books, podcasts and websites, grouped by type (an approach borrowed from Harvard Business Review). It serves the "two paths" idea from her brochure: learn independently with her resource list, or work with her. |
| **Instagram (newsletter)** | Her Instagram content, repurposed as a newsletter. A "Most Popular" section highlights two key posts (her mission, and "Are you an expat?"), followed by an archive that is newest first and filterable by topic. |
| **Courses** | The 6-week course in five sessions, with learning outcomes and expectations, and a "Reserve a seat" form at the bottom. |

## How it works without a backend

The client has no backend and no web development background, so the site uses small services and scripts to fill the gaps.

- **Formspree** sends Minna an email when someone submits the course reservation form.
- **Calendly** is embedded so visitors can see her availability and book without leaving the site.
- **Vimeo** hosts the two main videos, which were 25 MB each even after reducing resolution, so no large MP4 files are stored in the project.
- **`push_articles.js`** builds the newsletter archive from a simple data file (`articles.js`: date, link, category, description). Minna only adds an entry and saves the image with the date as its name (for example `2023-09-13.jpg`). She never edits the HTML.
- **Handlebars.js** generates the course start dates. She updates one small file (`courses.js`), which holds only the two group-session dates.
- **Bootstrap 5** provides the layout and components in the submitted version.

Working for a real business pushed me to find solutions beyond the backend skills the course had covered.

## What went well

- **Competitor analysis and wireframes first.** Applying what I learned early in the course made it possible to show the client a refined draft very quickly.
- **Instagram as the newsletter.** Minna had little time to write new content, so reusing her Instagram posts kept the site fresh and repeated her main messages across channels. The Resources page then showcased her recommendations.

> "Mizuki's suggestion to harness my Instagram content for the website was a game-changer." (Minna Schmidt, client feedback)

## Areas of improvement, and what this version does about them

User testing and client feedback pointed to the following. The enhanced version in this repo addresses the first two.

| Feedback | Status |
|---|---|
| **Branding:** a clearer identity, ideally a slogan, a dedicated domain and matching email addresses | The enhanced version has a refined line-style logo mark and wordmark. The domain and email are now covered by [minnaschmidt.com](https://minnaschmidt.com/). |
| **Design appeal:** use a professional template and more imagery | The enhanced version is built on a purchased Bootstrap theme, in pink (`#da3458`) and black (`#232323`). |
| **Usability:** feature the free intro chat at the top, and keep the navigation visible | The "Book free intro chat" button is in the courses hero. Persistent navigation is still open. |
| **Structure:** learn from established coaching sites | Used during the original competitor analysis. |
| **Messaging:** make the coaching approach and the "two paths" clearer for women of all ages and backgrounds | Open. This is the main content gap in this version. |

## Running it locally

It is a static site, so no build step is needed. Open `index.html` in a browser, or serve the folder with any static server.

```bash
python3 -m http.server 8000
```

## Credits and licences

- Design theme: **Square** (Bootstrap theme by Webinning Ltd.), used under a purchased licence. The theme's own files are subject to its licence terms and are not open source.
- The Instagram posts are Minna Schmidt's content. Check the licence of any photograph before reusing it.
- Reference material for the original build: Bootstrap documentation, FontAwesome, Handlebars.js, and Bootstrap 5 tutorials by Net Ninja, Adrian Twarog and The Providers.
