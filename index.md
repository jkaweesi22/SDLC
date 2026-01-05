---
layout: default
title: "Software Development Life Cycle (SDLC) Guide"
description: "Single-page SDLC guide with phases, tools, and recommended stacks."
---

<section class="hero">
  <p class="badge">SDLC reference</p>
  <h1>Software Development Life Cycle (SDLC)</h1>
  <p>Clear, team-friendly reference to move from idea to stable releases. Includes phases, milestones, OSS and freemium tools, and ready-to-use stacks.</p>
  <div class="actions-inline">
    <button class="primary-btn" type="button" onclick="window.print()">Print / Save as PDF</button>
    <span class="print-note">Print view forces light theme and hides navigation for clean PDFs.</span>
  </div>
</section>

<section id="sdlc-phases">
  <h2>SDLC Phases (What happens and what good looks like)</h2>
  <div class="grid cards">
    <article class="card">
      <h3>1. Requirements Analysis</h3>
      <p class="meta">Purpose: Define what to build</p>
      <ul class="list-compact">
        <li>Requirements list</li>
        <li>Scope / non-scope</li>
        <li>User stories or use cases</li>
        <li>Success criteria</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> Concept Approved</p>
    </article>
    <article class="card">
      <h3>2. System Design</h3>
      <p class="meta">Purpose: Define how to build it</p>
      <ul class="list-compact">
        <li>Architecture diagram</li>
        <li>Data model</li>
        <li>API definitions</li>
        <li>UI wireframes</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> Prototype</p>
    </article>
    <article class="card">
      <h3>3. Implementation (Development)</h3>
      <p class="meta">Purpose: Build working software</p>
      <ul class="list-compact">
        <li>Source code</li>
        <li>Core features implemented</li>
        <li>Database schema</li>
        <li>Basic validation &amp; error handling</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> MVP</p>
    </article>
    <article class="card">
      <h3>4. Testing</h3>
      <p class="meta">Purpose: Verify quality and stability</p>
      <ul class="list-compact">
        <li>Test cases</li>
        <li>Test results</li>
        <li>Bug fixes</li>
        <li>QA sign-off</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> Release Candidate (RC)</p>
    </article>
    <article class="card">
      <h3>5. Deployment</h3>
      <p class="meta">Purpose: Release to users</p>
      <ul class="list-compact">
        <li>Production build</li>
        <li>Deployment scripts</li>
        <li>Environment configuration</li>
        <li>Rollback plan</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> GA (General Availability)</p>
    </article>
    <article class="card">
      <h3>6. Maintenance &amp; Support</h3>
      <p class="meta">Purpose: Keep the system stable &amp; improve</p>
      <ul class="list-compact">
        <li>Bug fixes</li>
        <li>Performance improvements</li>
        <li>Minor enhancements</li>
        <li>Updated documentation</li>
      </ul>
      <p class="meta"><strong>Milestone:</strong> Iterations (v1.1, v1.2…)</p>
    </article>
  </div>

  <div class="card">
    <h3>Milestone Mapping (At a Glance)</h3>
    <div class="callout">
      Prototype → System Design · MVP → Implementation · GA → Deployment
    </div>
    {% include diagrams/milestones.svg %}
  </div>

  <div class="card">
    <h3>SDLC Cycle</h3>
    <p class="meta">Requirements → Design → Development → Testing → Deployment → Maintenance → back to Requirements</p>
    {% include diagrams/sdlc-cycle.svg %}
  </div>
</section>

<section id="oss-tools">
  <h2>Open Source Tools by SDLC Phase (OSS-first)</h2>
  <div class="grid cards">
    <article class="card">
      <h3>Requirements</h3>
      <ul class="list-compact">
        <li>Markdown + Git</li>
        <li>DokuWiki / Wiki.js</li>
        <li>Excalidraw</li>
        <li>Taiga</li>
      </ul>
    </article>
    <article class="card">
      <h3>System Design</h3>
      <ul class="list-compact">
        <li>Excalidraw</li>
        <li>Dia / Draw.io (desktop)</li>
        <li>Penpot</li>
        <li>Wiki.js / DokuWiki</li>
      </ul>
    </article>
    <article class="card">
      <h3>Implementation</h3>
      <ul class="list-compact">
        <li>VS Code</li>
        <li>Git / GitLab CE / Gitea</li>
        <li>npm / Yarn / pnpm</li>
        <li>Hoppscotch</li>
        <li>Insomnia Core</li>
      </ul>
    </article>
    <article class="card">
      <h3>Testing</h3>
      <ul class="list-compact">
        <li>Jest</li>
        <li>Mocha + Chai</li>
        <li>Cypress</li>
        <li>Playwright</li>
        <li>Selenium</li>
        <li>SuperTest / Frisby</li>
        <li>Allure</li>
      </ul>
    </article>
    <article class="card">
      <h3>Deployment / CI-CD</h3>
      <ul class="list-compact">
        <li>GitLab CI</li>
        <li>Jenkins</li>
        <li>Docker</li>
        <li>Kubernetes</li>
        <li>Argo CD</li>
        <li>CapRover / Dokku</li>
      </ul>
    </article>
    <article class="card">
      <h3>Maintenance &amp; Monitoring</h3>
      <ul class="list-compact">
        <li>Prometheus</li>
        <li>Grafana</li>
        <li>Loki</li>
        <li>Alertmanager</li>
        <li>Sentry OSS</li>
      </ul>
    </article>
    <article class="card">
      <h3>Communication</h3>
      <ul class="list-compact">
        <li>Matrix + Element</li>
        <li>Mattermost</li>
      </ul>
    </article>
  </div>
  <div class="card">
    <h3>Tooling Overview</h3>
    {% include diagrams/tooling-overview.svg %}
  </div>
</section>

<section id="freemium-tools">
  <h2>Freemium / Affordable Hosted Tools (Fast setup)</h2>
  <div class="grid cards">
    <article class="card">
      <h3>Requirements</h3>
      <ul class="list-compact">
        <li>Notion / Confluence</li>
        <li>Google Docs / Word</li>
        <li>Miro / FigJam</li>
        <li>Jira / ClickUp / Linear</li>
      </ul>
    </article>
    <article class="card">
      <h3>System Design</h3>
      <ul class="list-compact">
        <li>Figma / Lucidchart</li>
        <li>Miro / FigJam</li>
        <li>Draw.io (diagrams.net)</li>
        <li>Confluence / Notion</li>
      </ul>
    </article>
    <article class="card">
      <h3>Implementation</h3>
      <ul class="list-compact">
        <li>VS Code / WebStorm</li>
        <li>GitHub / GitLab / Bitbucket</li>
        <li>npm / yarn</li>
        <li>Postman / Insomnia</li>
      </ul>
    </article>
    <article class="card">
      <h3>Testing</h3>
      <ul class="list-compact">
        <li>Jest / Mocha / Jasmine</li>
        <li>Cypress / Playwright</li>
        <li>SuperTest / Postman</li>
        <li>TestRail / Zephyr</li>
      </ul>
    </article>
    <article class="card">
      <h3>Deployment</h3>
      <ul class="list-compact">
        <li>GitHub Actions / GitLab CI / CircleCI</li>
        <li>Vercel / Netlify</li>
        <li>Heroku / Render</li>
        <li>Docker</li>
        <li>AWS / GCP / Azure</li>
      </ul>
    </article>
    <article class="card">
      <h3>Maintenance</h3>
      <ul class="list-compact">
        <li>Sentry / LogRocket</li>
        <li>Datadog / New Relic</li>
        <li>PagerDuty / Opsgenie</li>
        <li>Confluence / Notion</li>
        <li>Slack / Teams</li>
      </ul>
    </article>
  </div>

  <div class="card">
    <h3>Compact view</h3>
    <div class="table-wrapper">
      <table>
        <thead>
          <tr>
            <th>Phase</th>
            <th>Tools</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td data-label="Phase">Requirements</td>
            <td data-label="Tools">Notion, Jira, Miro</td>
          </tr>
          <tr>
            <td data-label="Phase">System Design</td>
            <td data-label="Tools">Figma, Lucidchart, Notion</td>
          </tr>
          <tr>
            <td data-label="Phase">Implementation</td>
            <td data-label="Tools">VS Code, GitHub, Postman</td>
          </tr>
          <tr>
            <td data-label="Phase">Testing</td>
            <td data-label="Tools">Jest, Cypress, TestRail</td>
          </tr>
          <tr>
            <td data-label="Phase">Deployment</td>
            <td data-label="Tools">GitHub Actions, Vercel, Heroku</td>
          </tr>
          <tr>
            <td data-label="Phase">Maintenance</td>
            <td data-label="Tools">Sentry, Datadog, Slack</td>
          </tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<section id="stacks">
  <h2>Recommended Default Stacks (Quick Picks)</h2>
  <div class="grid cards">
    <article class="card stack-card">
      <h3>OSS / Self-Hosted Starter Stack</h3>
      <p class="meta">Best for: Small teams that want full control and no SaaS lock-in.</p>
      <ul class="list-compact">
        <li>Docs: Wiki.js</li>
        <li>Planning: Taiga</li>
        <li>Repo + CI: GitLab CE + GitLab CI</li>
        <li>Deploy: Docker + Docker Compose (upgrade path: Kubernetes + Argo CD)</li>
        <li>Monitoring: Prometheus + Grafana + Loki</li>
        <li>Errors: Sentry OSS</li>
        <li>Chat: Mattermost (optional)</li>
      </ul>
    </article>
    <article class="card stack-card">
      <h3>Hosted / Freemium Starter Stack</h3>
      <p class="meta">Best for: Teams that want speed and minimal infrastructure overhead.</p>
      <ul class="list-compact">
        <li>Docs: Notion</li>
        <li>Planning: ClickUp or Linear</li>
        <li>Repo + CI: GitHub + GitHub Actions</li>
        <li>Frontend: Vercel</li>
        <li>Backend: Render or Heroku</li>
        <li>Errors: Sentry</li>
        <li>Monitoring: Datadog (optional)</li>
        <li>Chat: Slack</li>
      </ul>
    </article>
  </div>
</section>

<section id="print">
  <h2>Print / PDF</h2>
  <div class="card">
    <p>Use the Print / PDF button in the header (or here) to export. Print mode forces a light theme, hides navigation and buttons, and prevents awkward page breaks around cards and tables.</p>
    <button class="primary-btn" type="button" onclick="window.print()">Print / Save as PDF</button>
  </div>
</section>

