# Peeko: Turning GitHub into Something Beginners Can Build From

Peeko helps people who can't code find projects on GitHub that already do most of what they want, understand them in plain language, and build from them with an AI tool, without having to read code first.

**Role:** Built the first version, then led integration and product scope (6-person team in an AI bootcamp).
  - Built the very first version myself, including the architecture, front end, back end, and API integration
  - As the team grew, integrated everyone's work and defined what should and should not be in the product
  - Tested every version as a user and turned what I found into product decisions
  - Wrote the working rules that let a team mostly new to web development ship through AI coding tools without breaking the site

**What we built:** A bilingual web app (Traditional Chinese and English) that turns an idea like "a simple expense tracker" into matching GitHub projects, explains each one in plain language, and hands the user a prompt to paste into ChatGPT, Claude or Gemini to start building.

**Why this matters for PM:** 0-to-1 product work under real constraints (three weeks, zero budget, a team new to web development), with decisions grounded in what the data could honestly support rather than what looked most impressive.

**Live demo:** [peeko-portfolio.vercel.app](https://peeko-portfolio.vercel.app) (demo mode with sample ideas, no sign-up needed)

**Key metrics**

| Metric | Value | Note |
|--------|-------|------|
| Timeline | Idea Nov 12 → live site Nov 14 → showcase Nov 30, 2026 | First live version in under 3 days |
| Team | 6 people | Most of us new to web development |
| Budget | $0 | Free tiers only (Gemini, Groq, GitHub API, Vercel) |
| Recognition | Honorable Mention | Bootcamp final showcase, Nov 30, 2026 |

---



## 1. Context and Problem

GitHub is one of the largest free libraries in the world. Expense trackers, pomodoro timers, personal websites, bill-splitting apps: almost any small tool people use every day, someone has already built and shared there for free.

But for someone who can't code, opening a GitHub project is like being handed a treasure map they can't read. Folders inside folders, technical terms on every line, and setup steps that assume you already know how to download and run code. The questions pile up before they find where to start:

- *Why is the README so long?*
- *What is npm?*
- *How do I even get this onto my computer?*
- *Am I allowed to use this for client work?*

So beginners do the hardest thing instead: they ask AI to build from zero. The core problem was not missing resources but missing translation.



## 2. Insight and Target Audience

**Insight:**
Most of our team had never built a website when we started. Building Peeko, we learned to do what developers do every day: find what already exists, understand it, and build on top of it instead of starting from nothing. That took us from an idea to a live site in under three days. Peeko is our attempt to give that same starting point to everyone else.

**Target audience:**

**Primary user: beginners building with AI**
- Have an idea but no coding background
- Don't know what already exists, or whether they could use it
- Success: leave with one project to start from, and a prompt to paste into their AI tool

**Secondary user: anyone who lands on a GitHub page**
- Found a project that looks useful but can't read the README or the folder tree
- Success: understand what it does and what it takes to run, without reading code



## 3. My Role and Approach

I built the very first version of Peeko myself, including the architecture, front end, back end, and API integration, using AI coding tools. As the team joined, I moved into integration: bringing everyone's work together and defining what should and should not be included in the product. The product decisions below were mine unless marked otherwise.

**Where the idea started:**
I began from my own seat: I wanted to know which projects on GitHub I could build on instead of starting from scratch. Then I switched seats: as a recruiter or hiring manager, what could a candidate's GitHub tell me? That gave us three possible users:
- Beginners looking for something to build on
- People trying to understand one specific project
- Recruiters reading a developer's profile

**Testing each user against what the data can honestly say:**
- The recruiter angle looked the most valuable, but it was the least accurate. GitHub only shows public work, so it is a partial sample of what someone does, and judging people from it can mislead the very reader who can't verify it.
- The beginner angle was the opposite: public projects are exactly the data a beginner needs, and the answer ("here is something you can start from") is useful even when it isn't perfect.

**Focusing on one user:**
We narrowed Peeko to beginners and a single input box. One clear user made every later decision easier: what to show first, which words to use, and what to leave out.

### Roadmap and phases

![Peeko roadmap](./media/Peeko/Peeko-roadmap.png)
*Five phases from choosing the problem and possible users, to shipping a bilingual MVP in three days, setting up a team workflow and fixed rules, focusing the product on beginners, and presenting at the showcase with a plan for real user testing.*



## 4. Solution Overview

Peeko works in three steps: **Find, Read, Build.**

- **Find:** describe what you want to make in your own words. You don't need to know any project names. Peeko searches GitHub and recommends projects that fit, each with a difficulty light.
- **Read:** open a project and the technical page turns into plain language: what it does, whether you can use it for paid work, how the code fits together, and what each folder holds.
- **Build:** copy one prompt and paste it into ChatGPT, Claude or Gemini. The AI walks you through it step by step, whether you use the project as it is or as a starting point for your own.
- **Already found a project?** Paste its GitHub link into Peeko and it explains that one directly.

![Peeko results page](./media/Peeko/Peeko-results-screenshot.png)
*Results for an expense tracker idea: each project with a one-line summary, a difficulty level with its reason, and GitHub data (stars, last update, and whether it is free to reuse).*



## 5. MVP and Prioritization

**Prioritizing the MVP scope:**

![Peeko MoSCoW](./media/Peeko/Peeko-moscow.png)

**Learning from the first version:**
The first live version searched GitHub for an idea and listed matches. Testing it as a beginner, the results were often unhelpful. That shaped the next version:
- Clarify the idea first, before searching
- Label harder projects instead of hiding them
- If nothing fits, guide the build step by step

**Scope bar: genuinely useful to a beginner.**
That ruled out accounts, logins, and a database.

**Zero budget as a design constraint:**
- A free AI tier first, a second free tier as automatic fallback, then pre-written demo answers, so the live demo can never go blank
- Every AI answer is cached
- No AI call is made when GitHub data alone answers the question



## 6. Rules over AI Guesses: the Difficulty Light

The difficulty light on each recommended project was first decided by the AI, with no criteria. A beginner can't check that, so I asked for the rules to be agreed before any code was written.

- **Green, yellow or red from fixed facts:** paid services or a self-hosted database → red; a terminal or a free sign-up → yellow; neither → green
- **What I kept out of the light:** the user's level and operating system decide what is shown (filters), not how hard a project is (the light)
- **An honest "can't tell":** when the data is too thin, the light is grey and sorted last instead of guessed
- **Checked against real examples:** with the first rules, all 9 sample projects came out yellow, because any Node project counted as "needs a terminal". I decided that web projects runnable in the browser don't count, which turned it into 5 green and 4 yellow

<p align="middle">
  <img src="./media/Peeko/Peeko-lights.png" alt="Peeko difficulty lights and the rules behind them" width="720">
</p>

*Difficulty lights on a real results page, with the fixed rules behind each colour.*

The same principle runs through the site: facts from GitHub and AI interpretation are labelled separately, and there is no single overall score.



## 7. Diagnosing Search with Data

Searching "password manager" recommended small projects but not Bitwarden, the best-known one. My first hypotheses were about ranking: big organisations split their stars across many repos, or forks might be a better signal than stars.

Testing them against GitHub search showed the real problem was **recall, not ranking**:
- Bitwarden's main repo never mentions "password manager" in its description, and neither does Vaultwarden (72k stars), so neither entered the candidate pool
- No popularity metric can rank a project that was never retrieved
- Forks turned out to be a trap too: some projects have more forks than stars, because using them means forking them

The lesson I'd bring to any metric: check the funnel's coverage before tuning the ranking.



## 8. Delivery: How a Team New to Web Development Shipped

With six people changing the same site through AI coding tools, the main risk was not slow progress but breaking what already worked.

- **Rules live in files, not in chat:** branching, review, "never commit keys" and "keep Chinese and English in sync" are written in instruction files that every teammate's AI assistant reads automatically
- **Every change is a reviewable draft:** one branch and one pull request per change, a preview site to try before merging, approval from a second person, and automatic checks that flag broken changes
- **Docs must match the product:** when I caught the README describing old wording, I made "update the README in the same pull request" a rule every change has to pass



## 9. Outcomes and What I'd Do Next

**Outcomes:**
- **Honorable Mention** at the bootcamp's final showcase (Nov 30, 2026)
- Submitted to the OpenLab competition; result pending
- Shipped a working bilingual site on a $0 budget, from idea to first live version in under three days

**Biggest gap:**
We shipped without formal user testing. Every version was tested by us acting as beginners, which is not the same as watching a real beginner use it.

**What I'd do next:**
- **Watch 5 real beginners** try to go from an idea to a running project, and note where each one gets stuck
- **Measure search quality**, not just fix examples: run 30 real ideas through Peeko and count how many of the top 5 results are actually relevant, before and after changing the search
- **Check the lights against reality:** for projects marked beginner-friendly, how many could a beginner actually get running?



## 10. Technical Implementation

**High-level architecture:**
User's idea → GitHub search → fixed rules (difficulty, licence, folders) → AI explanation (cached) → results, project page, and starter prompt

**Tech stack:**
- Next.js web app deployed on Vercel (free Hobby plan) through GitHub Actions
- Gemini free tier as the main AI, Groq free tier as automatic fallback, then pre-written demo answers
- GitHub API for search and project data; file contents read directly from GitHub to save API quota
- Code written with Claude Code, following shared instruction files and automatic checks on every pull request

**Key technical choices:**
- Use fixed, explainable rules wherever a beginner needs to trust the answer (difficulty, licence, folder map), and use AI only to explain
- Keep a demo mode that works with no keys at all, so the site never goes blank during a demo
- Keep Traditional Chinese and English in sync, including AI answers

**Live demo and code:**  
Try the [live demo](https://peeko-portfolio.vercel.app). The code lives in a private team repository and is available on request.



## Contact

**Email:** cjcwork1@gmail.com  
**GitHub:** [github.com/chia-chang](https://github.com/chia-chang)

made with ✨ + 🌿 + 💛 by Chia Chang
