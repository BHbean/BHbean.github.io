---
layout: default
title: about
permalink: /
subtitle: >-
  <span class="header-affiliation">Ph.D. Student in Computer Science, CUHK-Shenzhen</span>
  <span class="header-contacts" aria-label="Contact and profiles">
    <a href="mailto:zhiyuantan1@link.cuhk.edu.cn" title="zhiyuantan1@link.cuhk.edu.cn"><i class="fa-solid fa-envelope" aria-hidden="true"></i> zhiyuantan1@link.cuhk.edu.cn</a>
    <a href="https://scholar.google.com/citations?user=ruD8_-4AAAAJ" title="Google Scholar"><i class="ai ai-google-scholar" aria-hidden="true"></i> Google Scholar</a>
    <a href="https://github.com/BHbean" title="GitHub"><i class="fa-brands fa-github" aria-hidden="true"></i> GitHub</a>
    <a href="https://orcid.org/0009-0003-1830-9778" title="ORCID: 0009-0003-1830-9778"><i class="fa-brands fa-orcid" aria-hidden="true"></i> ORCID</a>
  </span>
profile: false
selected_papers: false
social: false
announcements:
  enabled: false
latest_posts:
  enabled: false
---

<link rel="stylesheet" href="{{ '/assets/css/personal.css' | relative_url }}">

<div class="post" markdown="0">
  <header class="post-header">
    <h1 class="post-title"><span class="font-weight-bold">Zhiyuan</span> Tan（谭智元）</h1>
    <p class="desc">{{ page.subtitle }}</p>
  </header>
  <article markdown="1">

I am a Ph.D. student in Computer Science at the School of Data Science, The Chinese University of Hong Kong, Shenzhen. I am advised by [Prof. Minchen Yu](https://mincyu.github.io/) in the [S4 Lab](https://mincyu.github.io/group/). My research interests lie in **AI infrastructure** and **machine learning systems**, with a particular focus on systems for large language models (LLMs).

I received my master's degree from the Institute of Software, Chinese Academy of Sciences (ISCAS), where I was supervised by Prof. Yanjun Wu. I received my bachelor's degree from Nankai University, where I worked with Prof. Shenglin Zhang.

<h2 id="news" class="section-title">News</h2>
<dl class="news-list">
{% for item in site.data.news %}
  <div class="news-item">
    <dt><time datetime="{{ item.date | date: '%Y-%m' }}">{{ item.date | date: "%b %Y" }}</time></dt>
    <dd>{{ item.text | markdownify }}</dd>
  </div>
{% endfor %}
</dl>

<h2 id="selected-publications" class="section-title">Selected Publications</h2>
<div class="publications">
{% bibliography --query @*[selected=true] --group_by none %}
</div>

<h2 id="experience" class="section-title">Experience</h2>
<div class="academic-list">
  <section class="academic-entry">
    <div class="entry-heading"><h3>Ant Group</h3><span class="entry-date">Mar. 2026–Present</span></div>
    <p class="entry-role">Research Intern</p>
    <p>Working on LLM request routing in large-scale clusters.</p>
  </section>
  <section class="academic-entry">
    <div class="entry-heading"><h3>Google Summer of Code · OpenVINO</h3><span class="entry-date">May–Aug. 2024</span></div>
    <p class="entry-role">Contributor</p>
    <p>Ported and optimized OpenVINO for RISC-V devices with vector extensions, implemented an element-wise executor, and improved testing and cross-compilation documentation.</p>
    <a class="entry-link" href="https://medium.com/openvino-toolkit/my-journey-with-google-summer-of-code-2024-enhancing-openvino-for-risc-v-devices-b69568426aff">Project write-up ↗</a>
  </section>
</div>

  </article>
</div>
