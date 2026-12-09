---
layout: default
permalink: /
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<main class="home-page">
  <section class="home-hero" aria-labelledby="home-title">
    <div class="home-hero__photo-card">
      <img src="/images/profile.png" alt="Xiaoxuan Li" class="home-hero__photo">
    </div>

    <div class="home-hero__content">
      <h1 id="home-title">Xiaoxuan Li</h1>
      <p class="home-hero__subtitle">PhD Candidate in Computer Science</p>
      <p class="home-hero__affiliation">University of New South Wales</p>

      <p class="home-hero__intro">
        I am a PhD candidate at UNSW, supervised by Professor Lina Yao. I study
        <strong>causal discovery</strong> and how causal inference can help us understand
        and evaluate the reasoning of large language models.
      </p>

      <p class="home-hero__intro">
        Since September 2026, I have been interning at <strong>TikTok</strong>, working on
        streaming models that track incoming data and decide when to respond.
      </p>

      <div class="home-hero__links" aria-label="Profile links">
        <a href="mailto:x.l.li@student.unsw.edu.au">Email</a>
        <a href="https://github.com/xiaoxuanli-a">GitHub</a>
        <a href="/publications/">Publications</a>
      </div>
    </div>
  </section>

  <section class="home-section" aria-labelledby="interests-title">
    <h2 id="interests-title">Research Interests</h2>
    <div class="home-tags" aria-label="Research interest tags">
      <span>Causal Evaluation</span>
      <span>LLM Reasoning</span>
      <span>Agent Evaluation</span>
      <span>Causal Discovery</span>
      <span>Failure Analysis</span>
      <span>Reliable AI Systems</span>
    </div>
  </section>

  <section class="home-section" aria-labelledby="work-title">
    <h2 id="work-title">Selected Work</h2>
    <ul class="home-work-list">
      {% assign selected = site.publications | where: "selected", true | sort: "date" | reverse %}
      {% for paper in selected %}
      <li>
        <a class="home-work-title" href="{{ paper.link | default: paper.url | escape }}">{{ paper.title | escape }}</a>
        <span class="home-work-authors">{{ paper.author | escape }}</span>
        <span class="home-work-meta">{{ paper.venue | escape }} {{ paper.date | date: "%Y" }}</span>
      </li>
      {% endfor %}
    </ul>
  </section>
</main>
