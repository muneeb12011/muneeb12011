<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0f0f,55:7c2d12,100:f97316&height=220&section=header&text=Muneeb%20UR%20Rehman&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20%26%20AI%20Systems%20Engineer%20%C2%B7%20Building%20Zuvo&descAlignY=57&descSize=17" alt="Muneeb UR Rehman"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=500&center=true&width=720&height=44&vCenter=true&size=20&duration=3200&pause=900&color=F97316&lines=Zuvo+does+the+task+on+your+PC%2C+then+proves+it+did.;Escrow+engines+where+a+rounding+error+costs+money.;Agents+that+stop+and+ask+before+they+guess.;A+compiler+whose+tests+run+six+ways+and+must+agree." alt="What I build"/>
</p>

<p align="center">
  <a href="https://github.com/muneeb12011/jarvis-desktop-agent/releases"><img src="https://img.shields.io/github/v/release/muneeb12011/jarvis-desktop-agent?include_prereleases&label=Zuvo&color=f97316&labelColor=111111&style=flat-square" alt="Zuvo latest release"/></a>
  <img src="https://img.shields.io/badge/based%20in-Lahore-111111?style=flat-square&labelColor=111111&color=7c2d12" alt="Lahore"/>
  <img src="https://img.shields.io/badge/open%20to-backend%20%C2%B7%20AI%20systems%20%C2%B7%20payments-111111?style=flat-square&labelColor=111111&color=7c2d12" alt="Open to work"/>
</p>

<br>

Self-taught. I build alone, from the database schema all the way to the Windows installer.

Most of my work sits where a mistake is expensive: money moving through escrow, an agent clicking on someone's real desktop, a bot commenting on a pull request in front of a whole team. So I design for the failure first. That means a state machine before the happy path, a check after every action, and a tool that stays quiet when it doesn't know.

<br>

## Zuvo &nbsp;<sub><a href="https://github.com/muneeb12011/jarvis-desktop-agent">muneeb12011/jarvis-desktop-agent</a></sub>

Zuvo is an AI operator for Windows. Give it a task and it does the whole job across your apps, Chrome, Gmail and files. Then it checks the result is really there before it says it's done. The public beta, v4.0.0-beta.1, is out now.

The interesting parts aren't the features. They're the parts that stop it from going wrong:

| The problem | What Zuvo does about it |
|---|---|
| An agent that takes over your mouse is unusable | It works in the background through UI Automation and runs its own Chrome through DevTools. It only borrows your screen once you stop using it. |
| A web page can tell an agent what to do | Every input is tagged by where it came from and checked by a policy engine. It's tested against a red team of 66 attacks. |
| An agent can say "sent" when nothing was sent | It checks each action after it runs. Anything that leaves your PC first shows up as an approval card with the exact text. |
| You can't trust what you can't audit | It keeps an action log that shows any tampering, and many steps can be undone. |
| Your model provider goes down mid-task | It works with Claude, GPT, Gemini, Groq and local Ollama, and switches to the next one when a call fails. |
| Every fix would need a new installer | Signed hot patches install themselves and roll back after three bad starts. |

Zuvo also has Urdu and English speech, a phone companion app, email triage that finds the mail that matters, a Feeds page, a Direction mentor, and long-term memory that stays on your machine.

<br>

## Other things I've shipped

| | What it is | The hard part |
|---|---|---|
| **[AgentFlow OS](https://github.com/muneeb12011/AgentFlow-OS)** | A LangGraph system where six agents (Supervisor, Researcher, Coder, Analyst, Critic, Writer) work on one goal. | The Supervisor turns down goals that are too vague. The Critic scores the result and can force a full re-plan. |
| **Financial Ecosystem** | A payment backend I built for a client, with escrow and automatic payouts. | A six-state escrow machine, PayPal webhook signature checks, and money kept in decimals, never floats. |
| **[Ember](https://github.com/muneeb12011/ember-lang)** | A statically typed programming language with its own optimizing compiler. | It compiles to x86-64 and WebAssembly and has a generational garbage collector. Every test runs six ways, and all six must match. |
| **[DevDox](https://github.com/muneeb12011/devdox)** | A GitHub App that explains why a pull request changed the code, using its diffs, commits and Jira tickets. | I rebuilt it to stay silent on thin PRs instead of making up a risk. |
| **[Aurelance](https://github.com/muneeb12011/freelancer-assistant)** | A SaaS for freelancers with a CRM, invoicing, a Kanban board and a support center. | 30+ API endpoints and a three-step payment confirmation. It replaces five separate tools. |
| **[Airlock](https://github.com/muneeb12011/airlock)** | A locked task channel between one admin and a small team. | There's no public sign-up, files can only be pulled from a trusted IP, and every login is recorded. |
| **[Bug Machine](https://github.com/muneeb12011/bugmachine-)** | A CLI and dashboard that uses Claude to review code. | It reports bugs, security holes and slow code in under 30 seconds. |

Smaller projects: [CodePulse](https://github.com/muneeb12011/CodePulse) is an async code review API. [Codebase Visualizer](https://github.com/muneeb12011/Codebase-Visualizer) draws a codebase's dependencies as a graph. [ShopFlow](https://github.com/muneeb12011/shopflow) is a storefront on Postgres. [FORMA](https://github.com/muneeb12011/Forma) is a 3D real estate site where the building constructs itself as you scroll.

<br>

## Tools I use

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,py,js,react,vite,tailwind,nodejs,express,fastapi,flask,django&theme=dark" alt="Languages and frameworks"/>
  <br>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,mongodb,redis,electron,docker,githubactions,vercel,git,linux&theme=dark" alt="Data and tooling"/>
</p>

```text
ai          Claude · Gemini · Groq · Ollama · LangGraph · MCP · tool calling · Whisper
desktop     Windows UI Automation · Chrome DevTools Protocol · PowerShell · NSIS
compilers   parsers · type checking · IR passes · register allocation · GC · fuzzing
security    JWT rotation · OAuth · webhook signatures · IP allowlists · Ed25519 signing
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

<p align="center"><sub>If something you run keeps breaking at the worst moment, send me the error log.</sub></p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:f97316,45:7c2d12,100:0f0f0f&height=110&section=footer" alt=""/>
