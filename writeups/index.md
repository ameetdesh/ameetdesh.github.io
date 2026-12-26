---
layout: default
title: Writeups
permalink: /writeups/
description: Notes, papers and interactive tools on energy systems, optimization and market design.

# Anything that is not a Markdown note in this folder — PDFs, standalone tools —
# is listed by hand here. Add an entry and it appears below.
extras:
  - title: Coordinated Planning in EMHASS
    subtitle: A setup guide to planning a home as separate devices whose plans agree at the meter and behind every panel and breaker, with a worked example house and a demo that needs no hardware.
    url: /emhass_coordinated_planning.html
    date: December 2026
    tag: Guide
  - title: Smart Home Energy Optimizer
    subtitle: Batteries, water heater and heat pump scheduled together against solar output, tariffs and grid limits by Dantzig–Wolfe decomposition, with a certified gap to the optimum, or by ADMM for comparison. Drag the prices, household load and hot-water draw to set your own. Runs entirely in the browser.
    url: /multi_device_optimizer_standalone.html
    date: September 2026
    tag: Interactive
  - title: Frequency Domain Control Design (paper)
    subtitle: The full manuscript. Linear control design as a quadratic form in the controller at each frequency, giving a closed-form optimum, causal and fixed-structure designs by Wiener–Hopf factorization, and the value of sensing; with a software package and worked examples on wide-area damping of power systems and vibration isolation.
    url: /writeups/FreqDomDesign_paper.pdf
    date: September 2026
    tag: PDF
  - title: Battery Optimizer
    subtitle: One battery's dynamic programme, solved once and then read fast from any state, with its policy drawn as a flow field. Python via Pyodide, in the browser.
    url: /pyodide_optimizer_standalone.html
    date: August 2026
    tag: Interactive
  - title: Frequency Domain Control Design
    subtitle: Determining the optimal spectral response of a controller frequency by frequency, then realising it with a causal or limited-preview transfer function.
    url: /FreqDomDesign.pdf
    date: May 2026
    tag: PDF
---

Notes, papers and a few things you can run in the browser — mostly working
through a problem in public. Personal thought-exercises; they do not represent
the views of any organization I have worked for.

<ul class="entry-list">
{%- assign notes = site.pages | where_exp: "p", "p.path contains 'writeups/'" | where_exp: "p", "p.name != 'index.md'" | sort: "date" | reverse -%}
{%- for p in notes %}
  <li class="entry">
    <a href="{{ p.url | relative_url }}">{{ p.title }}</a>
    {%- if p.subtitle %}
    <p class="summary">{{ p.subtitle }}</p>
    {%- endif %}
    {%- if p.date %}
    <p class="meta">{{ p.date | date: "%B %Y" }}</p>
    {%- endif %}
  </li>
{%- endfor %}
{%- for post in site.posts %}
  <li class="entry">
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    {%- if post.subtitle %}<p class="summary">{{ post.subtitle }}</p>{% endif %}
    <p class="meta">{{ post.date | date: "%B %-d, %Y" }}</p>
  </li>
{%- endfor %}
{%- for x in page.extras %}
  <li class="entry">
    <a href="{{ x.url | relative_url }}">{{ x.title }}</a>{% if x.tag %}<span class="tag">{{ x.tag }}</span>{% endif %}
    {%- if x.subtitle %}
    <p class="summary">{{ x.subtitle }}</p>
    {%- endif %}
    {%- if x.date %}
    <p class="meta">{{ x.date }}</p>
    {%- endif %}
  </li>
{%- endfor %}
</ul>
