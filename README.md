# Amit Bijender Sharma — Project & Program Management Portfolio

Interactive Project Management, PMO Governance, and Delivery Consulting portfolio live at **https://amitbijender.cloud.run**.

## Features
- **Dual Perspective:** Switch seamlessly between Full-Time Hiring Manager and Freelance / Consulting Client views
- **Portfolio Mix & Footprint:** Interactive SVG donut chart, industry explorer (9 sectors), and global exposure overview
- **Career Roadmap:** Proportional timeline Gantt (2015–2026) with a Detailed List View toggle
- **Agile Delivery Board:** Drag-and-drop Kanban board with WIP counts and artifact inspector
- **Case Studies:** Step-through *Challenge → Execution → Outcome* cards
- **AI in Delivery:** Practical workflows using ChatGPT, Google Gemini, and Microsoft Copilot
- **Governance Sample:** Interactive RAID log with dynamic RAG counts and CMMI Level 3 checklist
- **Scope Builder:** Interactive 4-phase consulting plan generator with email/copy brief
- **SEO & Responsive:** Circular photo favicon, Open Graph preview card (`og-image.jpg`), Schema.org `Person` JSON-LD, `robots.txt`, `sitemap.xml`, and mobile-ready layout

## Structure
- `index.html` — Responsive single-page portfolio
- `server.js` — Zero-dependency Node.js static server (Cloud Run ready)
- `package.json` — Start script (`node server.js`, Node >= 22)
- `amit_headshot.jpg`, `favicon.png`, `apple-touch-icon.png`, `og-image.jpg` — Image & preview assets
- `robots.txt`, `sitemap.xml` — Search indexing metadata

## Run Locally
```bash
npm start
# Serves at http://localhost:8080
```
