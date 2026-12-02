<div align="center">

# azizapps.com

**The personal site of Aziz Ur Rahman, a mobile & full-stack product engineer.**
I build Flutter apps and the backends, dashboards and infrastructure behind them.
Now building [Faida](https://faida.azizapps.com) and open to new roles.

[**Visit azizapps.com →**](https://azizapps.com) &nbsp;·&nbsp;
[Case study: Safar](https://azizapps.com/work/safar) &nbsp;·&nbsp;
[Case study: SMS Gateway](https://azizapps.com/work/sms-gateway) &nbsp;·&nbsp;
[Résumé](https://azizapps.com/resume.pdf)

![Next.js](https://img.shields.io/badge/Next.js_16-static_export-000?logo=nextdotjs)
![React](https://img.shields.io/badge/React_19-20232A?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-F38020?logo=cloudflare&logoColor=white)
![Lighthouse](https://img.shields.io/badge/Lighthouse-100_a11y_·_SEO_·_best_practices-0cce6b?logo=lighthouse&logoColor=white)

</div>

![azizapps.com home page](screenshots/home-desktop.png)

> This repository is a public showcase of the site. The source code is kept in a private repository.

---

## What the site is

azizapps.com is where recruiters, engineering managers, clients and AI tools can find out who I am, what I've shipped and how I build it. It replaced an earlier Flutter web build that drew everything on a canvas, which meant search engines couldn't read any of its text. The new site ships **real, pre-rendered HTML for every page**.

| Page | |
|---|---|
| [Home](https://azizapps.com) | Who I am, what I'm building now (Faida), apps live on the stores, case studies, stack, experience |
| [Work](https://azizapps.com/work) | 12 production apps, filterable by company, plus my early open-source projects |
| [Safar](https://azizapps.com/work/safar) | Case study: a ride-hailing app for Peshawar, with rider and driver apps, an API, an admin panel and in-app calls |
| [SMS Gateway](https://azizapps.com/work/sms-gateway) | Case study: self-hosted OTP delivery from Android phones, which powers Safar's login |
| [About](https://azizapps.com/about) · [Experience](https://azizapps.com/experience) | Bio, how I work, toolbox, FAQ, and a timeline of every role |
| [Now](https://azizapps.com/now) | What I'm focused on: building Faida, a real-time local deals app for Peshawar (coming soon on the App Store and Google Play) |
| [Contact](https://azizapps.com/contact) | Email, WhatsApp, LinkedIn and a contact form |

## Screenshots

| Case study | Work |
|---|---|
| ![Safar case study](screenshots/case-study-desktop.png) | ![Work page](screenshots/work-desktop.png) |

| About | Mobile |
|---|---|
| ![About page](screenshots/about-desktop.png) | <img src="screenshots/home-mobile.png" width="48%" alt="Home on mobile"> <img src="screenshots/experience-mobile.png" width="48%" alt="Experience on mobile"> |

## How it's built

- **Next.js 16 (App Router) + React 19 + TypeScript**, exported as a fully static site. There's no server at runtime.
- **One source of truth.** Every fact (roles, dates, apps, links, case studies) lives in typed content files. The pages, structured data, sitemap, `llms.txt` and even the résumé PDF are all generated from them, so they can't drift apart. Nothing is published without a source: no invented metrics, ratings or testimonials.
- **Its own design system**, written as CSS Modules with design tokens. There's no UI framework; fonts are self-hosted and subset to about 8 KB per weight.
- **A build-time image pipeline** turns the source PNGs into responsive WebP files with explicit sizes, so there's no layout shift.
- **Share images** (1200×630, one per page) are rendered at build time.
- **A working contact form** without a server of my own: a Cloudflare Pages Function receives the message and sends it on by email through Resend.

```
typed content ──► pages (static HTML)
              ├─► JSON-LD (Person, ProfilePage, WebSite, SoftwareApplication)
              ├─► sitemap.xml · robots.txt · llms.txt · llms-full.txt
              ├─► Open Graph images (/og/*.png)
              └─► résumé PDF
```

## Built to be found

- A unique title, description and canonical URL on every page
- schema.org structured data that ties `azizapps.com` to my GitHub, LinkedIn, Fiverr, Indeed and X profiles
- [`/llms.txt`](https://azizapps.com/llms.txt) and [`/llms-full.txt`](https://azizapps.com/llms-full.txt), plain-text summaries for AI assistants
- Semantic HTML: one `<h1>` per page, landmarks, visible focus states and alt text throughout

## Performance

Lighthouse, run on the production build (November 2026):

| | Performance | Accessibility | Best practices | SEO |
|---|:-:|:-:|:-:|:-:|
| **Desktop** | 100 | 100 | 100 | 100 |
| **Mobile** | 93–99 | 100 | 100 | 100 |

## Delivery

Every push to `main` in the private repository runs a GitHub Actions pipeline:

```
generate images ─► typecheck ─► build static site ─► verify output ─► deploy to Cloudflare Pages ─► azizapps.com
```

Pull requests get their own preview deployment.

## Contact

- **Email:** [azix.codes@gmail.com](mailto:azix.codes@gmail.com)
- **Contact form:** [azizapps.com/contact](https://azizapps.com/contact)
- **LinkedIn:** [in/azixkhan](https://www.linkedin.com/in/azixkhan)
- **GitHub:** [@azix-khan](https://github.com/azix-khan)
- **Fiverr:** [azix_khan](https://www.fiverr.com/azix_khan)

<sub>© Aziz Ur Rahman (Aziz Khan). The content, photos and app imagery are not licensed for reuse.</sub>
