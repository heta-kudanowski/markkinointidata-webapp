# Business Requirements Document (BRD)
## Freelance Marketing & Consulting — One-Page Web Application (AI-Optimized)

**Version:** 1.0
**Date:** 2026-03-19
**Author:** Heta Peltonen / Markkinointidata
**Status:** Active

---

## 1. Purpose

The purpose of this one-page web application is to create a high-converting landing page for freelance marketing and consulting services, while also being optimized for AI-driven search engines and assistants (e.g., generative search, chat-based discovery).

The site clearly presents services and enables potential clients to contact the business quickly via email.

---

## 2. Business Objectives

- Generate qualified leads through a focused one-page site
- Clearly communicate services and expertise across digital marketing disciplines
- Improve visibility in AI search results and generative answers
- Establish authority and credibility in data-driven marketing consulting
- Enable frictionless contact via email (heta@markkinointidata.fi)

---

## 3. Target Audience

- Small to medium-sized businesses (SMBs) seeking marketing expertise
- Startups and founders who need strategic marketing guidance
- Companies looking to outsource paid media, SEO, or marketing strategy
- Businesses wanting data-driven marketing analysis and reporting

---

## 4. Scope

### In Scope
- Single-page (onepager) web application
- Structured service content optimized for AI readability
- Email-based contact functionality
- SEO + AI search optimization
- Responsive design for mobile, tablet, and desktop
- Future-ready component architecture (React-based)

### Out of Scope
- User authentication or login systems
- Payment or invoicing systems
- Advanced backend/database systems
- Blog or multi-page architecture *(may be considered in future iterations)*

---

## 5. Functional Requirements

### 5.1 Hero Section

- Clear value proposition using search-friendly, keyword-rich language
  - Example: *"Data-Driven Freelance Marketing Consultant for Startups & SMBs"*
- Primary CTA button: **Contact / Get a Quote** linking to the contact section
- Sub-headline communicating specialization in digital marketing and analytics
- Visually prominent, above the fold on all screen sizes

### 5.2 About Section

- Short, keyword-rich description covering:
  - Who Heta is and her background
  - What services are offered
  - Who she helps (SMBs, startups, companies outsourcing marketing)
- Written in natural, question-answer format for AI search friendliness
- Includes mention of data-driven approach and measurable results

### 5.3 Services Section

Clearly structured service cards, each including: what it is, who it's for, and key outcomes.

#### SEO — Search Engine Optimization
- **What it is:** Keyword research, on-page optimization, technical SEO audits, and content strategy to improve organic search rankings
- **Who it's for:** Businesses wanting sustainable, long-term visibility on Google and AI search
- **Outcomes:** Higher rankings, increased organic traffic, improved content discoverability

#### Paid Advertising (Paid Ads)
- **What it is:** Strategy, setup, and management of paid campaigns across Google Ads, Meta Ads, and other relevant platforms
- **Who it's for:** Businesses looking for measurable, scalable lead generation or sales growth
- **Outcomes:** Optimized ad spend, lower cost-per-acquisition, higher ROAS

#### Marketing Strategy
- **What it is:** Full-funnel marketing strategy development, go-to-market planning, channel mix recommendations, and campaign planning
- **Who it's for:** Startups and SMBs building or restructuring their marketing approach
- **Outcomes:** Clear marketing roadmap, prioritized channel strategy, aligned messaging

#### Marketing Consulting & Analytics
- **What it is:** One-on-one consulting sessions, marketing audits, performance reporting, and data analysis using tools like GA4
- **Who it's for:** Companies that need expert guidance, a second opinion, or help interpreting marketing data
- **Outcomes:** Actionable recommendations, clearer performance visibility, data-driven decision-making

### 5.4 Contact Section

- Simple, frictionless contact mechanism
- Displays email address: **heta@markkinointidata.fi**
- Optional: mailto link or lightweight contact form
- CTA text encouraging potential clients to reach out (e.g., *"Let's talk about your marketing goals"*)
- No backend required for MVP — mailto link is sufficient

---

## 6. Non-Functional Requirements

### 6.1 Performance
- Page load time under 2 seconds on desktop, under 3 seconds on mobile
- Lighthouse performance score target: 90+

### 6.2 SEO & AI Optimization
- Semantic HTML structure (proper heading hierarchy: H1 → H2 → H3)
- Meta title and description tags optimized for target keywords
- Open Graph tags for social sharing
- Structured data / JSON-LD schema markup for Person and Service types
- Content written in natural language to perform well in AI-generated answers

### 6.3 Accessibility
- WCAG 2.1 AA compliance
- Sufficient color contrast ratios
- Alt text on all images
- Keyboard navigable

### 6.4 Responsiveness
- Mobile-first design
- Fully responsive across mobile (320px+), tablet (768px+), and desktop (1280px+)

---

## 7. Technical Architecture

### Current State
- Static HTML/CSS site hosted on GitHub Pages
- Single `index.html` file with inline or linked CSS

### Target State (Recommended Migration Path)
- **Framework:** React + Vite
- **Hosting:** GitHub Pages (via GitHub Actions build & deploy workflow)
- **Structure:** Component-based (Hero, About, Services, Contact as separate components)
- **Styling:** Existing CSS preserved; optionally migrated to CSS Modules or Tailwind
- **Future-ready for:** adding routing, a CMS, booking features, blog, or API integrations

### Migration Notes
- Visual design and brand identity remain unchanged during migration
- Existing CSS can be reused directly with minimal adaptation
- GitHub Actions workflow handles automated builds on push to `main`

---

## 8. Content & Brand Requirements

- **Language:** English (primary); Finnish may be added as future iteration
- **Tone:** Professional, direct, data-informed, approachable
- **Brand:** Markkinointidata — emphasis on data-driven marketing
- **Contact email:** heta@markkinointidata.fi

---

## 9. Success Metrics

| Metric | Target |
|---|---|
| Contact form / email CTA clicks | Track via GA4 events |
| Organic search impressions | Increase month-over-month |
| Page load speed (Lighthouse) | 90+ score |
| Bounce rate | Below 60% |
| AI search visibility | Appear in generative answers for target queries |

---

## 10. Future Considerations

The following features are out of scope for v1 but may be prioritized in future iterations:

- Finnish-language version of the site
- Blog / insights section for content marketing and SEO
- Integrated booking calendar (e.g., Calendly embed)
- Case studies or portfolio section
- Simple backend contact form (e.g., via Formspree or Netlify Forms)
- Client testimonials section

---

*This document reflects the requirements for the Markkinointidata one-page web application as built and planned for Q1 2026.*
