<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0f0f,55:7c2d12,100:f97316&height=230&section=header&text=Muneeb%20UR%20Rehman&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20Systems%20Architect%20%C2%B7%20AI%20Infrastructure%20%C2%B7%20Payment%20Systems&descAlignY=58&descSize=17" alt="Muneeb UR Rehman"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=500&center=true&width=760&height=44&vCenter=true&size=20&duration=3000&pause=1000&color=F97316&lines=I+build+systems+that+don%27t+fall+over.;Escrow+engines+with+zero+tolerance+for+rounding+errors.;AI+agents+that+check+their+own+work.;Self-taught.+Shipped+solo%2C+from+schema+to+installer." alt="Typing intro"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/based%20in-Lahore%2C%20Pakistan-111111?style=flat-square&labelColor=111111&color=7c2d12" alt="Lahore, Pakistan"/>
  <img src="https://img.shields.io/badge/open%20to-freelance%20%26%20full--time-111111?style=flat-square&labelColor=111111&color=7c2d12" alt="Open to freelance and full-time"/>
  <img src="https://img.shields.io/badge/BSCS-Islamia%20University%20of%20Bahawalpur-111111?style=flat-square&labelColor=111111&color=7c2d12" alt="BSCS"/>
</p>

<br>

I taught myself to build software, and I build it alone, from the architecture to production. My first paid backend moved real money through an escrow engine, so I learned early to design for the failure before the happy path. I've held every project since to that standard, from payment systems to multi-agent AI to my own compiler.

I pick the stack to fit the problem. I use TypeScript and Node for APIs and platforms, and Python and FastAPI for AI and data-heavy backends. I use React for interfaces. For models I use Claude, Gemini, Groq or a local Ollama model, whichever fits the job's speed and cost.

<br>

<table align="center">
  <tr>
    <td align="center" width="190"><h2>3+</h2><sub>years building production software</sub></td>
    <td align="center" width="190"><h2>12+</h2><sub>projects shipped, not just pushed</sub></td>
    <td align="center" width="190"><h2>30+</h2><sub>API endpoints in one SaaS</sub></td>
    <td align="center" width="190"><h2>1</h2><sub>language and compiler of my own</sub></td>
  </tr>
</table>

<br>

## How I build

**I design for the failure first.** The state machine comes before the happy path, and money stays in decimals, never floats.

**I check after every action.** A system that says "done" has to prove it, and a quality gate stops bad output before anyone sees it.

**I keep a tool quiet when it doesn't know.** When DevDox gets a PR without enough to reason about, it now says nothing instead of guessing.

**I finish things.** Every project I start gets shipped, because real users and real error logs teach things a half-built repo never will.

<br>

## The path so far

```text
2022  taught myself from docs, source code and broken builds
2024  Aurelance        a freelancer SaaS, still running in production
2024  Financial Eco.   my first paid client: an escrow and payout backend
2024  Upwork           freelance full-stack work for clients
2025  AgentFlow OS     six agents with a critic that can force a re-plan
2025  DevDox           a GitHub App that explains why a pull request changed
2025  BSCS             started at the Islamia University of Bahawalpur
2026  Ember            a typed language that compiles to x86-64 and WebAssembly
2026  Zuvo             an AI operator for Windows, now in public beta
```

<br>

## Selected work

| | What it is | The hard part |
|---|---|---|
| **Financial Ecosystem** | A payment backend for a paying client, with escrow and automatic payouts. | A six-state escrow machine, PayPal webhook signature checks, and decimal-only money. |
| **[AgentFlow OS](https://github.com/muneeb12011/AgentFlow-OS)** | A multi-agent system on LangGraph: a Supervisor, Researcher, Coder, Analyst, Critic and Writer. | The Supervisor turns down vague goals. The Critic scores the output and can force a full re-plan. |
| **[Ember](https://github.com/muneeb12011/ember-lang)** | A statically typed language with its own optimizing compiler. | It has x86-64 and WebAssembly back ends and a generational GC. Every test runs six ways, and all six must agree. |
| **[DevDox](https://github.com/muneeb12011/devdox)** | A GitHub App that explains why a pull request changed, from its diffs, commits and Jira tickets. | I rebuilt it to stay silent on thin PRs instead of making up a risk. |
| **[Aurelance](https://github.com/muneeb12011/freelancer-assistant)** | A SaaS for freelancers with a CRM, invoicing, a Kanban board and a support center. | 30+ endpoints and a three-step payment confirmation. It replaces five separate tools. |
| **[Zuvo](https://github.com/muneeb12011/jarvis-desktop-agent)** | An AI operator for Windows that finishes tasks across apps, Chrome, Gmail and files. | It works in the background and checks every result. It's tested against 66 prompt-injection attacks, and its signed updates roll back on their own. |
| **[Airlock](https://github.com/muneeb12011/airlock)** | A locked task channel between one admin and a small team. | No public sign-up, files only leave to a trusted IP, and every login is recorded. |
| **[Bug Machine](https://github.com/muneeb12011/bugmachine-)** | A CLI and dashboard for AI code review. | It reports bugs, security holes and slow code in under 30 seconds. |

Also: [CodePulse](https://github.com/muneeb12011/CodePulse), an async code review API. [Codebase Visualizer](https://github.com/muneeb12011/Codebase-Visualizer), which draws a codebase's dependency graph from its ASTs. [ShopFlow](https://github.com/muneeb12011/shopflow), a storefront built on Postgres. [FORMA](https://github.com/muneeb12011/Forma), a 3D building that constructs itself as you scroll.

<br>

## Writing

I write up the decisions behind my projects on my [portfolio](https://muneebportfolio-nine.vercel.app). Some of the posts:

- *Financial Escrow Engine: State Machines, Webhook Validation, and Why Floats Will Ruin You*
- *DevDox Learned to Shut Up: Fixing an AI Tool That Guessed Too Confidently*
- *Building AgentFlow OS: Self-Healing Agents, Critic Loops, and Real Distributed AI*
- *Why I Chose PostgreSQL for ShopFlow, And Why MongoDB Would Have Hurt*

<br>

## Tools I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,py,js,react,vite,tailwind,nodejs,express,fastapi,flask,django&theme=dark" alt="Languages and frameworks"/>
  <br>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,mongodb,redis,electron,docker,githubactions,vercel,git,linux&theme=dark" alt="Data and tooling"/>
</p>

```text
ai          Claude · Gemini · Groq · Ollama · LangGraph · LangChain · MCP · Whisper
payments    PayPal REST · webhook signatures · decimal money · escrow state machines
security    JWT rotation · Google & GitHub OAuth · bcrypt · IP allowlists · XSS sanitizing
compilers   parsers · type checking · IR passes · register allocation · GC · fuzzing
```

<br>

<p align="center">
  <img src="./github-metrics.svg" alt="GitHub activity" width="100%"/>
</p>

<!-- github-metrics.svg is generated by .github/workflows/metrics.yml and committed,
     so it never breaks the way the shared public stats servers do. -->

<br>

<p align="center">
  <a href="https://muneebportfolio-nine.vercel.app"><img src="https://img.shields.io/badge/portfolio-111111?style=for-the-badge&logo=vercel&logoColor=f97316" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/muneeb-ur-rehman-39957a274/"><img src="https://img.shields.io/badge/linkedin-111111?style=for-the-badge&logo=linkedin&logoColor=f97316" alt="LinkedIn"/></a>
  <a href="mailto:muneeb.fullstack.dev46@gmail.com"><img src="https://img.shields.io/badge/email-111111?style=for-the-badge&logo=gmail&logoColor=f97316" alt="Email"/></a>
</p>

<p align="center"><sub>If your infrastructure keeps you up at night, let's talk.</sub></p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:f97316,45:7c2d12,100:0f0f0f&height=110&section=footer" alt=""/>
