# Joelle Liu

<p align="left">
  <a href="https://www.linkedin.com/in/joelleliu-pm/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin"/>
  </a>
  <a href="mailto:joelle7@uw.edu">
    <img src="https://img.shields.io/badge/Email-153595?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

<p align="center">
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Delius&weight=600&pause=1000&color=F7C2ED&width=435&lines=Product+Manager+%7C+Leader+%7C+Creator" alt="Typing SVG" />
</a>
</p>

<p align="center">
  ✨ <em>Dream big, work boldly, live softly.</em> ✨
</p>

---

## 👩🏻‍💻 About Me

I'm a senior at the University of Washington studying Informatics: Data Science with a Business minor, graduating June 2027. I work where technology, business, and people meet: turning user needs into products, and messy problems into clear recommendations.

**Open to:** Associate Product Manager roles and 2027 internships in product, product strategy, technology consulting, and AI.

**At a glance**
- 🤖 PM on an AI governance chatbot: RAG features projected to improve accuracy by 30%, plus usability fixes that cut reported errors by 20%
- 📊 Found $285K in potential annual savings across 8 ServiceNow apps for West Monroe
- 📸 Built and launched Embers, a live consumer web app, from PRD to deployment

<p align="center"><img src="assets/embers-preview.png" width="100%" alt="Embers screens: host setup, invite link, guest camera, and shared gallery"/></p>

---

# 🚀 Featured Project

### 📸 Embers - Shared Disposable Camera Web App for Social Gatherings (October 2026 - Present)
Guests join from a shared link, take film-style shots, and the host releases one shared gallery the next day.
- Built and shipped Embers 0→1 with AI coding tools (Claude, Cursor), deployed live on Vercel and Supabase.
- Wrote the PRD and use cases for host and guest flows, scoping an MVP with 10-shot rolls and 4 film looks.
- Designed a link-based join flow so guests join straight from the group chat, with no app download.
- Tested with guests at a live gathering and turned their feedback into redesigns of the capture and gallery flows.

🔗 [Try Embers](https://embers-umber.vercel.app) · [Read the PRD](https://docs.google.com/document/d/1VgeECIlaB-PrDUbMq3PXDZ46z1wrvCSM3aOsD5Ivq6w/edit)

<details>
<summary><b>Product deep dive: decisions, tradeoffs, and what I'd test</b></summary>

<br/>

**Problem:** After a get-together, photos are scattered across 20 phones and the host spends days texting people for them. Guests who shoot hundreds of near-identical photos bury the good ones, and guests who shot none never see the night.

**Core bet:** A small roll and a delayed reveal make guests more intentional, and the photos more exciting, than an unlimited camera roll.

**Competitive read:** The closest alternative, Lense, is also a no-download web camera with a delayed reveal. So "no app" and "revealed later" are table stakes, not the edge. I positioned Embers on what a small gathering needs: a host-set end time, name search in the gallery, and a privacy gate.

**Key decisions**

| Decision | Why | Tradeoff I accepted |
| --- | --- | --- |
| Website, not an app | Tapping a link in the group chat takes seconds; installing an app makes people skip it | Camera needs a permission tap, and in-app browsers (Instagram, Snapchat) can block it, so the app explains how to fix it |
| Roll ends at 10 shots or the host's end time, whichever comes first | Keeps the film feel without pressuring guests to burn all 10 | A late guest may find the roll already closed |
| Gallery needs the gathering code plus a guest's email | The link stays shareable without exposing photos to strangers | The code travels with the link, so the email is the real gate; a one-time email code is the planned upgrade |
| 6-digit email code to join, with shots counted on the server | Stops people using a fake address to get a second roll | One extra step at the door |

**Success metrics for the first gathering:** 80%+ join rate, under 60 seconds from link to first photo, 98%+ upload success, and 70%+ of guests opening the gallery within 48 hours.

**What testing surfaced:** Verification emails landed in spam because they came from a new Gmail sender, so the fix is a verified domain with a transactional email service before wider use. Gallery opens and name searches weren't logged yet, so an event log is next before the second gathering.

**Riskiest assumption:** that a 10-shot cap feels like a feature, not a limit. I'm testing it by comparing shots used per guest and interviewing guests after the night.

</details>

---

# 💼 Experience

## 🚀 Product Management

### 🤖 Product Management Intern - Gekko Corporation (December 2025 - May 2026)
- Led 0→1 discovery for an AI governance chatbot, conducting 10+ interviews to define user journeys and MVP scope.
- Authored 15+ PRDs and user stories, prioritizing the backlog against customer feedback and business goals.
- Partnered with 5 engineers on a RAG-based architecture, shipping compliant AI features projected to improve accuracy by 30%.
- Led usability testing with 10+ stakeholders before launch, turning feedback into fixes that cut reported errors by 20%.

<details>
<summary><b>Capstone deep dive: how the chatbot was built</b></summary>

<br/>

**What we built:** An AI chatbot with built-in observability and governance (AI-SIEM) for highly regulated industries, where trust and compliance decide adoption. Containerized on Oracle Cloud, with a FastAPI backend, ChromaDB vector database, RAG for grounded answers, and OpenTelemetry + Splunk for monitoring.

**My contributions**
- Framed the product's value proposition for regulated industries
- Translated sponsor, user, and business needs into product requirements and user stories
- Debugged and iterated on chatbot responses, tightening RAG grounding so answers drew on verified knowledge
- Defined success metrics and the usability validation plan used before launch
- Shaped the storytelling for sponsor and stakeholder reviews

**What I learned**
- **Accuracy alone isn't enough for AI products:** monitoring, safety checks, and explainability are what earn trust.
- **Iteration is everything:** when the model didn't consistently use retrieved context, testing and logging were how we found and fixed it.

**Next steps:** improve RAG reliability, expand the observability dashboards for real-time monitoring, and explore a multi-tenant architecture to serve multiple clients.

</details>

### 🍽 Product Manager Intern - Aptsys Technology Solutions (June 2025 - August 2025)
- Interviewed 10+ restaurant operators to translate their daily workflows into point-of-sale (POS) product requirements.
- Partnered with engineering and sales to ship POS features supporting $50K+ ARR across enterprise clients.
- Built and demoed product prototypes, synthesizing customer feedback to improve implementation efficiency by 20%.

### 📺 Product Management & Sales Intern - byCaxs (June 2025 - August 2025)
- Hosted 50+ TikTok Live shopping streams, selling directly to buyers at a conversion rate 25% above brand average.
- Analyzed 20+ TikTok Live sessions to flag purchase-funnel bottlenecks, driving fixes that grew revenue by 35%.
- Partnered with creators to launch 20+ live selling campaigns, streamlining purchasing for 50+ shoppers.

## 📊 Consulting & Strategy

### 📊 Summer Consultant - UW Foster Consulting & Business Development Center (June 2026 - August 2026)
- Advised 3 clients (restaurant, education, and nonprofit) generating $850K+ in combined revenue; all 3 adopted my final recommendations.
- Analyzed Shopify sales for a nonprofit online store, finding 4 products drove ~90% of revenue, and recommended bundles to grow average order value.
- Diagnosed a 197-lead enrollment funnel for an education client, pinpointing drop-off between inquiry and consultation.
- Analyzed Toast, MarginEdge, and QuickBooks data for a restaurant client to recommend private events, menu engineering, and UGC marketing.

<details>
<summary><b>Client story: where a nonprofit store's revenue really came from</b></summary>

<br/>

**Finding:** 4 flagship products drove about 90% of the nonprofit's Shopify revenue.

**So what:** The rest of the catalog adds little. Spreading effort across every product dilutes the store's best sellers.

**Recommendation:** Bundle the 4 flagship products and sell them to 3 institutional buyer segments to raise average order value.

**Outcome:** The client adopted the recommendation in the final report.

**What I took away:** Keep asking "so what?" until the finding tells the client what to do next. Be direct about the recommendation and cut everything else.

</details>

### 🧠 Business Analyst, ITSM + Portfolio - Informatics Consulting Group (March 2026 - June 2026)
- Evaluated 8 ServiceNow ITSM applications for West Monroe on cost, effort, and workflow impact, as part of a 12-consultant, 4-team engagement.
- Identified $285K in potential annual savings and 43.5 hrs/week of reduced manual work, including ~$59K a year from reclaiming unused licenses.
- Built a prioritized implementation roadmap projecting a ~3-month payback on the recommended tools.

<details>
<summary><b>Consulting deep dive: how we sized $285K in savings</b></summary>

<br/>

**Context:** West Monroe needed to decide which ServiceNow ITSM applications to adopt. I was on Team 1 (ITSM + Portfolio), one of 4 teams in a 12-consultant engagement.

**Approach**
1. **Mapped the current state:** documented as-is ITSM workflows and gathered functional requirements from stakeholders to see where manual work piled up.
2. **Evaluated 8 ServiceNow applications** on three criteria: implementation cost, implementation effort, and impact on the team's workflows.
3. **Sized the value:** estimated hours saved and annual savings for each recommended tool, including licenses the team was paying for but not using.
4. **Prioritized a roadmap:** turned the evaluation into a sequenced implementation plan.

**Results**
- $285K in potential annual savings, including ~$59K a year from reclaiming unused licenses
- 43.5 hours a week of reduced manual work for the ITSM team
- A prioritized implementation roadmap with a ~3-month payback period

**What I took away:** Technology consulting isn't just comparing features and price. The right recommendation weighs how a tool integrates with existing systems, its impact on the team, and whether it fits the company. And savings mean more than money: 43.5 hours a week back is value too.

</details>

### 📊 Business Consultant - Technology Consulting Association (January 2026 - March 2026)
- Mapped a home services client's customer acquisition funnel across referrals, Thumbtack, and Angi to find visibility gaps.
- Benchmarked 3+ competitors and recommended a local SEO, referral incentive, and review-generation strategy.

## 💻 Technology

### 💻 Web Tools Consultant - UW Academic Strategy & Affairs (April 2026 - Present)
- Support software testing and QA with developers across 4 platforms (Canvas, Zoom, Poll Everywhere, Panopto).
- Research, resolve, and document fixes for user-reported issues from UW faculty, staff, and students.

---

# 🛠 More Projects

### 🧠 NeedsNow - Disaster Relief Matching Platform (WINFO Hackathon, January 2025)
- Scoped and built a platform in 24 hours that matches donors with verified organizational requests.
- Defined donor and recipient personas and journeys, prioritizing MVP features by urgency of need.
- Selected as a finalist for Best Overall among all teams.

🔗 [Interactive Prototype](https://www.figma.com/proto/iCEO44VJEDPVpVmmn11eYP/WINFO-HACK---NeedsNow?page-id=0%3A1&node-id=36-192&viewport=234%2C522%2C0.08&t=AfxphzHxNQixDIX2-1&scaling=scale-down&content-scaling=fixed&starting-point-node-id=36%3A192) · [Hackathon Slide (PDF)](assets/WINFO_Hackathon_25_NeedsNow.pdf)

### 🏥 Check & Remind - Remote Caregiver Support App (INFO 360, Autumn 2024)
- As UX designer on a 4-person team, designed a health check-in and reminder app that keeps remote caregivers informed about the health of older adults.
- Grounded the concept in user research, market research and a literature review, then defined personas and a problem statement.
- Prototyped two core features: body-part symptom check-in surveys with pain intensity, and timely medication and appointment reminders.

🔗 [Interactive Prototype](https://www.figma.com/proto/3e7mg0pYvZX9yCs60a6xam/HCgiver-2.0?node-id=1-63&t=0xOjTFmlL2HVB0Dh-1) · [Presentation Slides (PDF)](assets/Check_and_Remind_INFO360_Slides.pdf) · [Demo Video](https://drive.google.com/file/d/1zPP_zerPqcrK0CnyMZXTs_zPk4ZLsF6n/view)

---

# 💖 Leadership & Community

### 💖 Vice President of External Affairs - Sigma Psi Zeta Sorority, Inc. (May 2025 - May 2026)
- Analyzed recruitment metrics across campaigns to inform outreach strategy, increasing participation 3x.
- Led a 10-member executive board to launch recruitment initiatives reaching 100+ prospective members.
- Managed relationships with 10+ external organizations and partnered with 3+ campus groups on joint events.

### 🎤 Content Committee Lead - Women in Informatics (WINFO) (January 2025 - June 2026)
- Coordinated 15+ contributors to launch 6 podcast episodes 0→1, using feedback from 50+ listeners to shape content strategy.

### 🎥 Content Creator - Independent UGC Brand Partnerships (2021 - Present)
- Produced short-form content for 20+ brands, including Rimmel London and Disney+, reaching 94K+ organic views.

---

# 🎓 Education

**University of Washington** - B.S. in Informatics: Data Science, Minor in Business | Graduating June 2027
- Jack and Ann Rhodes Professional Sales Program (consultative selling, client discovery, go-to-market strategy)
- Involvement: Technology Consulting Association, Informatics Consulting Group, Women in Informatics

---

## 🛠 Skills

### Languages & Tools

<img align="left" alt="Python" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-plain.svg" />
<img align="left" alt="R" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/r/r-original.svg" />
<img align="left" alt="HTML" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-plain.svg" />
<img align="left" alt="CSS" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-plain.svg" />
<img align="left" alt="React" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" />
<img align="left" alt="NodeJS" width="30px" src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" />

<br/><br/>

### Product & Business
- Product Strategy & Roadmapping
- PRDs, User Stories & Use Cases
- User Research & Validation
- Requirements Gathering & Process Documentation
- Stakeholder Communication
- Agile / Sprint Planning
- Go-To-Market & Sales Enablement

### Technical
- React
- HTML/CSS
- Python
- R
- SQL
- Splunk
- ServiceNow ITSM
- Jira
- Supabase
- Data Visualization
- GitHub
- Figma

### Creative & Communication
- Content Creation
- Public Speaking
- Brand Storytelling
- Presentation Design
- Cross-Functional Collaboration

---

## 📬 Contact

- 📧 Email: [joelle7@uw.edu](mailto:joelle7@uw.edu)
- 💼 LinkedIn: [linkedin.com/in/joelleliu-pm](https://www.linkedin.com/in/joelleliu-pm/)

---

### License

© 2026 Joelle Liu. All rights reserved.
