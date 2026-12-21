<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="Portfolio Apps: the apps on akshayprabhakant.com. One site, one route per app: / is Home, /chat-archives is AI Digest, /quiz is Quiz Room, /elections is Election Atlas, /time-track is Time Track.">
  </picture>
</p>

<p align="center">
  <a href="https://akshayprabhakant.com"><img src="assets/badge-site.svg" height="28" alt="site: akshayprabhakant.com"></a>
  <img src="assets/badge-workers.svg" height="28" alt="runs on: Cloudflare Workers">
  <img src="assets/badge-data.svg" height="28" alt="data: D1 + R2">
  <img src="assets/badge-access.svg" height="28" alt="sign-in: Cloudflare Access">
  <img src="assets/badge-frontend.svg" height="28" alt="frontend: Next.js static export">
  <img src="assets/badge-api.svg" height="28" alt="API: Python Workers">
  <img src="assets/badge-deploy.svg" height="28" alt="deploy: GitHub Actions on main">
</p>

The repositories behind [akshayprabhakant.com](https://akshayprabhakant.com): the homepage, four apps that each own one route on it, the theme and site row they all share, and a shelf of agent skills.

## The site

<p align="center">
  <a href="https://akshayprabhakant.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/card-home-dark.webp">
      <img src="assets/card-home-light.webp" width="720" alt="The homepage of akshayprabhakant.com: the site row linking every app, then the page's own Experience, Research and Projects row, and the introduction card.">
    </picture>
  </a>
</p>

<p align="center">
  <b><a href="https://github.com/akshaydev17-portfolio-apps/akshayDev17.github.io">akshayDev17.github.io</a></b> · the homepage, live at <a href="https://akshayprabhakant.com"><code>/</code></a><br>
  One static page on GitHub Pages. At exactly <code>/</code>, site-shell adds the theme and the site row as the page streams out.<br>
  <sub>HTML and CSS, no bundler · GitHub Pages · composed by site-shell</sub>
</p>

## The apps

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://akshayprabhakant.com/chat-archives">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-chat-dark.webp">
          <img src="assets/card-chat-light.webp" width="100%" alt="The AI Digest front page: a newspaper masthead, two lead stories side by side and a third below, each a filed chat session.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/ai-chat-archive">ai-chat-archive</a></b> · live at <a href="https://akshayprabhakant.com/chat-archives"><code>/chat-archives</code></a><br>
      The AI Digest. File a ChatGPT share link and read the session back as a newspaper story. Public reads, private writes.<br>
      <sub>Next.js static export · Python Worker · D1 · R2 · Cloudflare Access</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://akshayprabhakant.com/quiz">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-quiz-dark.webp">
          <img src="assets/card-quiz-light.webp" width="100%" alt="The Quiz Room, signed out: the list of quiz topics, each with its count of subtopics and quizzes.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/quiz-app">quiz-app</a></b> · live at <a href="https://akshayprabhakant.com/quiz"><code>/quiz</code></a><br>
      The Quiz Room. Timed multiple-choice quizzes, marked only when the solver submits or the clock runs out. Taking one is invite-only.<br>
      <sub>Next.js static export · Python Worker · D1 · Cloudflare Access</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://akshayprabhakant.com/elections/india/">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-atlas-dark.webp">
          <img src="assets/card-atlas-light.webp" width="100%" alt="The Election Atlas of India: a year picker from 1980 to 2024, the constituency map coloured by winning party, the party table and the council of ministers.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/election-atlas">election-atlas</a></b> · live at <a href="https://akshayprabhakant.com/elections/"><code>/elections</code></a><br>
      A map of India's elected representatives, from India to state to MP or MLA, built only from published government sources.<br>
      <sub>Next.js static export · Worker · D1 · R2</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://akshayprabhakant.com/time-track">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-time-track-dark.webp">
          <img src="assets/card-time-track-light.webp" width="100%" alt="Time Track, signed out: ten stopwatch cards, each with a start button, that run in the browser only.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/time-track">time-track</a></b> · live at <a href="https://akshayprabhakant.com/time-track"><code>/time-track</code></a><br>
      A multi-timer day tracker. Signed in, a day's timers run on the server and are saved to history and charts. Signed out, ten browser-only stopwatches.<br>
      <sub>Next.js static export · Python Worker · D1 · Cloudflare Access</sub>
    </td>
  </tr>
</table>

## What they share

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/akshaydev17-portfolio-apps/site-themes">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-site-themes-dark.svg">
          <img src="assets/card-site-themes-light.svg" width="100%" alt="site-themes: the Classic Light and Classic Dark themes side by side, each with its Newsreader and IBM Plex Mono type and its surface, card, text, accent, ok, warn and danger colours.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/site-themes">site-themes</a></b><br>
      Classic Light and Classic Dark, and site-shell: the Worker that adds the theme and the site row to each app's HTML as it streams out.<br>
      <sub>TypeScript · Cloudflare Worker · package pinned by git tag</sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/akshaydev17-portfolio-apps/my-skills-package">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="assets/card-my-skills-package-dark.svg">
          <img src="assets/card-my-skills-package-light.svg" width="100%" alt="my-skills-package: one npm package per skill. coursework-author, coursework-simplify, coursework-tutor, design-decision-audit and @akshaydev17/portfolio-app, which is not yet on npm.">
        </picture>
      </a>
      <br>
      <b><a href="https://github.com/akshaydev17-portfolio-apps/my-skills-package">my-skills-package</a></b><br>
      Agent skill plugins, one npm package per skill. One of them, <code>portfolio-app</code>, sets up a new app on the site: its Access app, its D1 database and its GitHub secrets.<br>
      <sub>npm packages · Claude Code, Codex, Gemini/Antigravity, DeepSeek Harness</sub>
    </td>
  </tr>
</table>

## How the pieces fit

```mermaid
flowchart TB
    V(["Visitor"]) --> Z{{"akshayprabhakant.com · one route per app"}}

    Z -- "/chat-archives" --> CA
    Z -- "/quiz" --> QZ
    Z -- "/time-track" --> TT
    Z -- "/elections" --> EA
    Z -- "/" --> SH

    subgraph CI["Cloudflare Workers · each repository's GitHub Actions deploys its own on merge to main"]
        subgraph chat["ai-chat-archive"]
            CA["static Worker<br/>+ Python API Worker"]
            CA --> CAD[("D1<br/>ai-chat-archive")]
            CA --> CAR[("R2<br/>ai-chat-archive-media")]
            CA -. "copy desk" .- CAX{{"Access<br/>sign-in"}}
        end
        subgraph quiz["quiz-app"]
            QZ["static Worker<br/>+ Python API Worker"]
            QZ --> QZD[("D1<br/>quiz-app")]
            QZ -. "taking a quiz" .- QZX{{"Access<br/>sign-in"}}
        end
        subgraph tt["time-track"]
            TT["static Worker<br/>+ Python API Worker"]
            TT --> TTD[("D1<br/>time-track")]
            TT -. "saved trackers" .- TTX{{"Access<br/>sign-in"}}
        end
        subgraph atlas["election-atlas"]
            EA["one Worker<br/>public, no sign-in"]
            EA --> EAR[("R2<br/>election-atlas-docs")]
            EA -. "built from" .- EAD[("D1<br/>election-atlas")]
        end
        subgraph themes["site-themes"]
            SH["site-shell Worker<br/>shared theme + site row"]
        end
    end

    CA & QZ & TT & EA -. "compose()" .-> SH
    SH -- "composes the homepage" --> GP[("GitHub Pages<br/>akshayDev17.github.io")]
```

Every app is a Cloudflare Worker on its own route of the one domain. Each app's Worker hands its HTML to site-shell (`compose()`, over a service binding), which adds the theme and the site row; if site-shell is unreachable, the page is served as built. Sign-in is Cloudflare Access with an email one-time PIN, and only on the paths that need it.

## How it ships

| Repository | What a merge to `main` does |
|---|---|
| [quiz-app](https://github.com/akshaydev17-portfolio-apps/quiz-app), [time-track](https://github.com/akshaydev17-portfolio-apps/time-track) | CI runs the tests, applies the D1 migrations and deploys the API Worker, then deploys the frontend Worker. Both deploys first check that Cloudflare Access still guards the app. |
| [ai-chat-archive](https://github.com/akshaydev17-portfolio-apps/ai-chat-archive) | CI runs the tests, then deploys the API Worker (D1 migrations first) and the frontend Worker. The API deploy refuses unless the write API is behind Access. |
| [election-atlas](https://github.com/akshaydev17-portfolio-apps/election-atlas) | CI runs its gates and tests, then the deploy: build, export the data from D1, run the provenance gate, deploy the Worker, smoke-test. |
| [site-themes](https://github.com/akshaydev17-portfolio-apps/site-themes) | Deploys site-shell; every composed page shows it at its next view. A release of the theme package is a git tag. |
| [akshayDev17.github.io](https://github.com/akshaydev17-portfolio-apps/akshayDev17.github.io) | GitHub Pages publishes `main`, then a live check of the homepage runs. |
| [my-skills-package](https://github.com/akshaydev17-portfolio-apps/my-skills-package) | No npm package is published on a merge. A release is a manual run of the release workflow, one package at a time. |

## Start here

- **quiz-app**: [run it locally](https://github.com/akshaydev17-portfolio-apps/quiz-app#run-it-locally), then the [deploy runbook](https://github.com/akshaydev17-portfolio-apps/quiz-app/blob/main/docs/deploy.md).
- **ai-chat-archive**: [run locally](https://github.com/akshaydev17-portfolio-apps/ai-chat-archive#run-locally), then the [deploy guide](https://github.com/akshaydev17-portfolio-apps/ai-chat-archive/blob/main/docs/deploy.md).
- **time-track**: [setup, the Access split and local development](https://github.com/akshaydev17-portfolio-apps/time-track/blob/main/docs/deploy.md).
- **election-atlas**: [local checks](https://github.com/akshaydev17-portfolio-apps/election-atlas#local-checks) and [workflows](https://github.com/akshaydev17-portfolio-apps/election-atlas#workflows-github-actions-production-environment).
- **site-themes**: [wiring an app](https://github.com/akshaydev17-portfolio-apps/site-themes#wiring-an-app) and [development](https://github.com/akshaydev17-portfolio-apps/site-themes#development).
- **akshayDev17.github.io**: [themes](https://github.com/akshaydev17-portfolio-apps/akshayDev17.github.io#themes) and [navigation and site-shell](https://github.com/akshaydev17-portfolio-apps/akshayDev17.github.io#navigation-and-site-shell).
- **my-skills-package**: [install](https://github.com/akshaydev17-portfolio-apps/my-skills-package#install) and [releasing](https://github.com/akshaydev17-portfolio-apps/my-skills-package/blob/main/RELEASING.md).

<p align="center"><sub>Screenshots are the public pages, captured signed out. Type in the pictures is Newsreader and IBM Plex Mono (SIL Open Font License), drawn as outlines.</sub></p>
