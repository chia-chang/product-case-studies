# Product Case Studies

This repository is a curated portfolio of product‑oriented work.  
My background is in data science, and these case studies show how I use user understanding, structured processes, and data to build and improve products.

Each case study includes:  
- **Product view:** problem, users, decisions, trade‑offs, roadmap, and outcomes  
- **Technical view:** links to code, architecture, and implementation details  

## Portfolio at a glance

| Project | Type | My role | Key users | Highlights |
|--------|------|---------|----------|-----------|
| Peeko → [Full write-up](https://chia-chang.github.io/#/peeko) | 0→1 AI web app | First build, integration & product scope | Beginners building with AI, anyone reading a GitHub page | Idea → live site in 3 days, $0 budget |
| COVID Analytics Automation → [Full write-up](https://chia-chang.github.io/#/covidp) | Internal data product | Data Scientist, analytics product lead | Epidemiologists, ops, leadership, public dashboards | 3–4h → 15min reports, 100K+ daily users, single source of truth |
| InfosecDecompress Podcast → [Full write-up](https://chia-chang.github.io/#/pod) | 0→1 content product | Co‑creator, Product & Analytics | Mandarin security beginners, orgs using episodes for training | Top 1.5% global ranking, 78% engagement rate, Instagram‑driven growth |
| Scratch Jr Course → [Full write-up](https://chia-chang.github.io/#/scratch) | Edtech curriculum | Curriculum & Product | Kids 5–7, parents, instructors | Concept‑based syllabus, motivation system, parent tools for online version |



## 1. Peeko (0 to 1 AI product)

Bilingual web app that helps people who can't code find GitHub projects to build from, built by a 6‑person bootcamp team on a $0 budget.

I built the very first version myself (architecture, front end, back end, and API integration), then led integration and defined what should and should not be in the product, turning an underserved need ("someone has probably built this already, but I can't read GitHub") into a simple flow: find a project, read it in plain language, and build from it with an AI tool.

**From a product perspective:**
- User selection: compared three possible users against what public GitHub data can honestly say, and focused on beginners  
- MVP and prioritization: one input box, both languages, and a $0 stack with automatic fallback so the demo never goes blank  
- Trust: replaced AI‑guessed difficulty with fixed, explainable rules and an honest "can't tell"  
- Data diagnosis: traced weak search results to recall rather than ranking before changing any metric  
- Team process: written rules, reviews, and automatic checks so a team mostly new to web development could ship safely  

**Read more:**
- Product case study: [peeko-product.md](./peeko-product.md)  
- Try Peeko: [peeko-ai.vercel.app](https://peeko-ai.vercel.app)  

Code lives in a private team repository and is available on request.

## 2. COVID Analytics Automation

End‑to‑end COVID data product for internal decision makers, partners, and public dashboards.

During the pandemic, I owned analytics product design and implementation for an automated reporting system that replaced manual spreadsheet work with a reliable data product teams used every day.

**From a product perspective:**
- Problem framing: from “automate reports” to “design a reporting experience that is fast, consistent, and scalable”  
- User research: shadowed epidemiologists, talked to operations staff, understood public and partner needs  
- MVP and prioritization: scoped the first version around core metrics and three key data sources, then iterated  
- Stakeholder management: aligned operations, engineering, executives, and public health experts  
- Impact: cut report time from 3–4 hours to about 15 minutes and supported 100K+ daily users  

**Read more:**
- Product case study: [covid-automation-product.md](./covid-automation-product.md)  
- Technical implementation: [github.com/chia-chang/covid-analytics-automation](https://github.com/chia-chang/covid-analytics-automation)  



## 3. InfosecDecompress Podcast (0 to 1 product)

Mandarin cybersecurity education product from idea to a top 1.5% global ranking, later selected by Taiwan Academia Sinica for internal training.

I co‑created a 2‑person show that turned an underserved need (“I want to understand security, but everything is too technical or too shallow”) into a data‑informed content product with a clear pipeline, roadmap, and growth strategy.

**From a product perspective:**
- 0 to 1: identified an underserved audience and defined the show’s positioning and promise  
- Discovery: validated that Mandarin‑speaking beginners needed approachable security content  
- Content roadmap: chose topics, formats, and guests based on user needs and data  
- Metrics and iteration: used Spotify/Apple data and listener feedback to refine topics and formats  
- Go‑to‑market: distribution, Instagram campaigns, partnerships, and basic branding  

**Read more:**
- Product case study: [InfosecDecompress-Podcast-product.md](./InfosecDecompress-Podcast-product.md)  
- Website: [infosecdecompress.com](https://infosecdecompress.com)  
- Podcast: [Spotify](https://open.spotify.com/show/6bMhZ2VerzSvoDDpLaNjaH) | [Apple Podcasts](https://podcasts.apple.com/tw/podcast/%E8%B3%87%E5%AE%89%E8%A7%A3%E5%A3%93%E7%B8%AE/id1513276667)  
- Social: [Instagram](https://www.instagram.com/infosec.zip)  

Code and infrastructure live in a shared [GitHub organization](https://github.com/Infosecdecompress).







## 4. Scratch Jr Programming Course

Mandarin programming course for kids, turning a validated classroom class into a structured online curriculum.

Starting from a successful in‑person Scratch Jr course for 5–7 year‑olds, I co‑designed the online version with the instructor, focusing on curriculum architecture, motivation systems, and parent experience.

**From a product perspective:**
- Curriculum design: introduce sequence, conditional logic, and loops through stories and games for a very young audience  
- Motivation systems: badges, points, and parent‑defined rewards to keep kids engaged in a self‑paced format  
- Parent experience: simple guides, checklists, and progress records so parents can see and support what their child is learning  
- Productization: turning a one‑teacher class into short online lessons with videos, project files, and prompts that families can run at home  

**Read more:**   
Product case study: [scratchjr-course-product.md](./scratchjr-course-product.md)  



## How I Work

- Start from user problems and decision needs, not just data or features  
- Use simple, testable versions to learn fast before scaling up  
- Let metrics and real usage guide what to improve next  
- Communicate clearly with both technical and non‑technical stakeholders  



## Contact

**Email:** cjcwork1@gmail.com  
**GitHub:** [github.com/chia-chang](https://github.com/chia-chang)
