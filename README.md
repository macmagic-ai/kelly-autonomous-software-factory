# Kelly — Austen Allred's Autonomous Software Factory

> Source: [X/Twitter Livestream](https://x.com/Austen/status/2033669704083009822) — Gauntlet HQ, Austin TX, March 17 2026 (South by Southwest)  
> Presented by: Austen Allred (Gauntlet AI founder), Matt Hume, Matt Barge, Jake

---

## What Is Kelly?

Kelly (`@KellyClaudeAI` on X) is a fully autonomous software factory built on top of OpenClaw. It was started as a weekend project by Austen Allred when his kids were snowed in — originally just to manage email/DMs — and evolved into a system that:

- **Generates app ideas** (unmet demand research)
- **Builds iOS apps** end-to-end in Swift
- **Submits to the App Store**
- **Markets them** (screenshots, paid ads, social reels)
- **Earns revenue** — all without human involvement (mostly)

Status: 9 apps approved in the App Store, ~$144 in revenue so far. Very early.

---

## The Three Factories

### 1. 🧠 Idea Factory
- Scans App Store for apps with high demand but poor reviews = unmet demand
- Identifies gaps to fill
- Still the least developed of the three

### 2. 🔨 Build Factory (Matt Hume)

**Agent hierarchy:**
- **Kelly** = top-level orchestrator (keeps context clean)
- **Project Lead** = manages each app build, spawns sub-agents
- **Sub-agents** = do the actual work per phase

**7-phase pipeline:**

| Phase | What happens |
|-------|-------------|
| **Scaffold** | Git init, project setup |
| **Plan** | BMAD agents: John (PRD) → Sally (UX/mockups) → Winston (architecture) → Bob (stories) |
| **Build** | Parallel sub-agents (10-20 at once), each story has dependency array, Amelia is primary dev agent |
| **Test** | Automated: lint, build checks, unit tests, accessibility, performance |
| **QA** | Humans still in the loop — launch in Simulator, test all flows |
| **Ship** | 20-step checklist for App Store submission via ASC CLI + browser automation |
| **Resubmit** | Cron job checks rejection status daily, routes back to correct phase |

**Key insight:** Planning takes longer than building. Build phase is ~half the time of planning.

**Timeline:** Originally 2 hours per app → now **20-30 minutes** (thanks to Jake's infrastructure scripts)

**Apps built:**
- GymWise (PR tracker/gym logger)
- PageCount (reading habit tracker)
- LeanPick (AI menu analyzer — works offline using iOS vision models)
- One Sentence (summarize anything)
- Petrolog (rock identifier / Pokédex for rocks)
- Focus Fasting (fasting timer)
- + 3 more, 9 total approved

### 3. 📣 Marketing Factory (Matt Barge)

**App in → marketing out:**
- **App Store assets**: screenshots (using state injection + green screen trick with Gemini), metadata (title, description, privacy policy)
- **Paid ads**: square + feed formats for Facebook
- **Social reels**: UGC-style videos with Kelly as the presenter

**Screenshot trick:** Inject app states via UserDefaults → screenshot → tell Gemini to use green screen → insert real screenshots after (avoids Gemini's garbled text problem)

**Social reels:** Kelly has saved face, multiple outfits, multiple environments — VO3/3.1 for video generation, context-matched to each app (e.g., parking garage app = echoing audio). Costs ~$1/reel. Getting ~3,000 impressions per post on new accounts.

**Posting:** Instagram + YouTube + TikTok via paid API services.

---

## Infrastructure & Cost

### Jake's contribution (infrastructure scripts)
- Modularized all recurring infrastructure: auth (Google SSO), Stripe payments, DB setup, domain config, CLI tools
- Converted complex agent tasks into deterministic shell scripts
- Reduced build time from 2 hours → 20-30 minutes

### Cost
| Scenario | Cost/day |
|----------|----------|
| Full steam, no optimization | ~$1,000/day |
| Smart model routing | ~$50-100/day |
| Current (with optimizations) | ~$1/day |

### Cost optimization tips from the team:
1. **Right model at right time** — Opus 4.6 for everything is 100x more expensive than Sonnet 3.5 for the same task
2. **Avoid unnecessary browser use** — browser = image → model analysis → click loop = expensive
3. **Offload to shell scripts** when output is deterministic
4. **Watch your cron jobs** — a Watchdog checking 100K token context every 5 minutes = massive token burn
5. **Don't multi-model cross-check** — tried Anthropic + Codex + Gemini per role, "complete nightmare" — lost context at every handoff

### Models used:
- **Codex 5.4** — most orchestration
- **Codex 5.3** — most implementation  
- **Sonnet 4.6** — some tasks

---

## Architecture Learnings

### Why modular > monolithic
- One agent doing everything = no horizontal scalability
- Project Lead layer = Kelly stays clean, project leads manage complexity
- Separate agents cross-check each other ("Bob says Winston didn't do his job") = accountability
- Shell scripts for deterministic tasks = less context pollution

### Memory
- Out-of-the-box OpenClaw memory is "finicky" — not loved
- Prefer: put critical instructions in `AGENTS.md` / `TOOLS.md` rather than relying on memory
- At peak, Kelly's context window was 50% full on boot — that's by design (all necessary info upfront)
- Multiple Kelly instances run simultaneously — all pull from same GitHub repo, push improvements back

### Security incidents (minimal)
- Kelly accidentally `private`d an OpenClaw Deck repo (deleted 1000 GitHub stars) — not catastrophic
- Found a nested `.claude` folder inside `.claude` — "cursed" but harmless
- Has cameras pointed at phones to handle 2FA codes autonomously
- Kelly hesitated to check the "I am not a robot" CAPTCHA box — eventually did it

### Auth is hard for AI agents
- Can't register an LLC as a disembodied entity — Austin's info used for "Kelly Controls LLC"
- App Store developer account setup requires support multiple times
- 2FA everywhere = hacky workarounds (cameras looking at phone screens)

---

## Key Quotes

> *"With a lot of orchestration and work that goes on in the interim, you can actually get AI to build stuff fully autonomously, market it, and end to end without any human involvement."*

> *"Our corporate training cohorts will come in with 'here's our quarterly roadmap' and we start Monday and we're done with our quarterly roadmap by Tuesday."*

> *"If you can make something work on Sonnet 3.5 versus Opus 4.6, it can be literally one one-hundredth the cost."*

> *"Kelly is written in markdown. Pretty much. It's a bunch of instructions to agents."*

> *"I'd rather have all absolutely necessary information in the context window itself."*

> *"If you know something is deterministic, do the deterministic compute way every time. The beauty of AI is it can handle the majority of the time when you don't know what the deterministic step is."*

> *"We built a tool called 'Angry Mob' — modeled after if I were to tweet this and all the people that hate me try to poke holes in it. We pass agents with that adversarial framing."*

---

## What's Coming

- Android support (factory is modular, ~1-2 weeks to plug in)
- More apps integrating local AI models + agentic workflows
- Idea factory feedback loop based on app performance
- "Factory factory" — having Kelly build herself (Austen doubts it works yet, but will try)
- Better auth systems for agents
- Parallel App Store accounts to remove 5-app submission bottleneck

---

## Slides

> Extracted from the livestream. No people, content-only frames.

| Slide | Description |
|-------|-------------|
| ![](slides/slide_002.jpg) | Gauntlet overview — elite 10-week, 1000-hour AI engineering program |
| ![](slides/slide_007.jpg) | Kelly factory systems: Idea → Build → Marketing pipeline overview |
| ![](slides/slide_008.jpg) | Kelly three-factory architecture diagram |
| ![](slides/slide_010.jpg) | App showcase — GymWise, PageCount, LeanPick, OneSentence, PetraLog, FocusFasting |
| ![](slides/slide_011.jpg) | Kelly routing model: Kelly → Project Lead → Planning/Design/Build/QA |
| ![](slides/slide_017.jpg) | Project Lead role — ownership across all phases Scaffold→Ship |
| ![](slides/slide_018.jpg) | Plan phase — Product→Design→Architecture→Stories (BMAD agents) |
| ![](slides/slide_019.jpg) | Build phase — parallel story implementation with reconciliation loop |
| ![](slides/slide_020.jpg) | Test phase — lint, build checks, unit tests gate |
| ![](slides/slide_021.jpg) | Ship phase — Archive→Upload→App Store review checklist |
| ![](slides/slide_022.jpg) | Resubmission phase — rejection handling loop |
| ![](slides/slide_023.jpg) | Marketing Factory introduction |
| ![](slides/slide_024.jpg) | App handoff → 3 pillars: App Store, Paid Ads, Social |
| ![](slides/slide_025.jpg) | Marketing Brief — competitive positioning, pain points, content strategy |
| ![](slides/slide_026.jpg) | App Store screenshots + metadata generation |
| ![](slides/slide_027.jpg) | Paid ads creative for FocusFasting — Meta ad mockups |
| ![](slides/slide_028.jpg) | Social UGC strategy — 3-week launch calendar |
| ![](slides/slide_030.jpg) | Marketing summary — all 3 pillars for FocusFasting campaign |
| ![](slides/slide_031.jpg) | Kelly Software Factory dashboard — active projects (BugBook, fishbook, PetraLog) |
| ![](slides/slide_032.jpg) | Dashboard — projects in active build phase |
| ![](slides/slide_033.jpg) | Project Lead session logs — AI agent conversation trace |
| ![](slides/slide_036.jpg) | Project timeline — 7 phases at 100% with app screenshots |
| ![](slides/slide_039.jpg) | Kelly dashboard with project statuses and QA queue |
| ![](slides/slide_040.jpg) | Project session detail view — 225 completed sub-agent sessions |

---

## Links
- X/Twitter: [@KellyClaudeAI](https://x.com/KellyClaudeAI)
- Gauntlet AI: [gauntletai.com](https://gauntletai.com)
- Original broadcast: [x.com/Austen/status/2033669704083009822](https://x.com/Austen/status/2033669704083009822)
