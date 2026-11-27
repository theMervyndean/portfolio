# Mervyndean Hilary | Portfolio

Personal portfolio website of Mervyndean Hilary, an AI Product Builder and Generative AI Specialist based in Lagos, Nigeria.

**Live site:** https://mervyndeanhilary.netlify.app/

## About

This site presents my work building practical AI-powered products, intelligent workflows and digital solutions across healthcare, education and business technology. It covers my projects, services, client feedback, experience, skills and ways to get in touch.

## Projects shown on the site

| Project | Area | Status |
| --- | --- | --- |
| CornerBrief | Healthcare documentation and hospital operations | Prototype, in development |
| Corner Streams | Multi-tenant school platform | Prototype, in development |
| TS Logistics | Logistics business website | Live website |
| CornerBizness AI | AI sales agent for local businesses | Planning and specification stage |
| AI Creative Production | AI UGC and promotional video | Ongoing freelance work |
| Branch AI Academy | AI training for beginners | Training initiative |
| Form to Sheet, Gmail and Tracking ID | Workflow automation with Make (TS Academy course project) | Course project, phase 1 |

CornerBrief and Corner Streams are prototypes, not verified production deployments. Screenshots show sample data, with personal details blurred.

## Features

- Single-page, responsive layout for phones, tablets and desktops
- Light-blue design with animated hero, process strip and scroll reveals
- Project cards that open into tabbed detail panels (overview, problem, role, features)
- Video gallery for AI Creative Production, with client UGC ads and YouTube videos
- Product demo strip linking to a YouTube walkthrough of the main projects
- Services and client feedback sections
- Scrolling tools strip with logos
- Floating WhatsApp button that opens a chat without showing the phone number on the page
- "Send me a message" button and a copy-email button, so the address is not printed on the page
- Respects `prefers-reduced-motion`
- Favicon and home-screen icon

## Tech

- Plain HTML, CSS and JavaScript in one file, with no framework and no build step
- Fonts from Google Fonts: Bricolage Grotesque, Instrument Serif, Plus Jakarta Sans and JetBrains Mono
- Brand icons for the tools strip from [Simple Icons](https://simpleicons.org/). Logos remain the property of their owners.
- Images and short videos are embedded in the file as base64 data

## Project structure

```
.
├── index.html   # the whole site: styles, content, scripts and media
└── README.md
```

## Run locally

No install is needed.

1. Download or clone this repository.
2. Open `index.html` in a browser.

To serve it locally instead:

```bash
npx serve .
```

## Deploy to Netlify

1. Put `index.html` in its own folder.
2. In Netlify, choose **Add new site → Deploy manually**, or use `app.netlify.com/drop`.
3. Drag the folder onto the page.
4. Optional: rename the site under **Site configuration → Change site name**.

To update the live site later, open the site's **Deploys** tab and drag the updated folder onto it. You can also connect this repository to Netlify for automatic deploys. Leave the build command empty and set the publish directory to `.`.

## Editing the content

Everything lives in `index.html`. Search for these markers:

| To change | Search for |
| --- | --- |
| Projects, links, features and videos | `var P=[` |
| Product demo link | `var DEMO=` |
| Tools strip names | `var TOOLS=` |
| Tool logo shapes | `var TI=` |
| Services | `id="services"` |
| Client feedback | `id="clients"` |
| Experience | `id="experience"` |
| Skills | `id="skills"` |
| Contact links and WhatsApp | `id="contact"` and `wa.me` |
| Colours and fonts | the `:root` block at the top of the `<style>` |

Images and videos are embedded as base64 text, so the file is large (about 7 MB). Avoid editing inside those long strings. To keep the site fast, move large media into an `assets/` folder and point the page at those files.

## Notes on content

- Client feedback is published with the clients' consent.
- Prototype and planning labels are deliberate. Please keep them accurate as the projects change.
- Only share screenshots and demo videos that use sample data.

## Contact

- LinkedIn: https://www.linkedin.com/in/mervyndeanhilary101293
- GitHub: https://github.com/themervyndean

## License

© 2026 Mervyndean Hilary. All rights reserved. Project content, images, videos and client testimonials may not be reused without permission.
