---
layout: default
title: about
permalink: /
---

<link rel="stylesheet" href="{{ '/assets/styles/research.css' | relative_url | bust_file_cache }}">

<div class="research-home">
  <header class="research-intro">
    <div>
      <p class="affiliation">Beihang University <span aria-hidden="true">/</span> Beijing</p>
      <h1>Yuannuo Feng <span lang="zh-Hans">冯源诺</span></h1>
      <p class="intro-text">I study how language models generate text efficiently, from the tokens a drafter proposes to the noise a memory chip introduces.</p>
      <p class="intro-role">PhD student at Beihang University and intern at ByteDance-PH.</p>
      <nav class="profile-links" aria-label="Research profiles">
        <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}">Google Scholar</a>
        <a href="https://github.com/{{ site.data.socials.github_username }}">GitHub</a>
      </nav>
      <nav class="profile-links" aria-label="Email addresses">
        <a href="mailto:{{ site.data.socials.email }}">{{ site.data.socials.email }}</a>
        <a href="mailto:ynfeng@buaa.edu.cn">ynfeng@buaa.edu.cn</a>
      </nav>
    </div>
    <img class="research-portrait" src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" width="460" height="460" alt="Relaxing on the grass">
  </header>

  <section class="paper-section" aria-labelledby="paper-heading">
    <div class="section-heading">
      <h2 id="paper-heading">Accepted papers</h2>
      <a href="{{ '/publications/' | relative_url }}">All publications <span aria-hidden="true">↗</span></a>
    </div>
    <ul class="paper-list">
      <li>
        <div class="paper-venue">AAAI <span>2027</span></div>
        <div>
          <h3><a href="https://arxiv.org/abs/2608.03447">Approximate Speculative Decoding</a></h3>
          <p>A verifier can keep more of a draft by spending a bounded regret budget at selected token mismatches.</p>
          <div class="paper-links"><a href="{{ '/projects/asd/' | relative_url }}">Project</a><a href="https://github.com/Kissmetothemoon/ASD">Code</a></div>
        </div>
      </li>
      <li>
        <div class="paper-venue">DATE <span>2027</span></div>
        <div>
          <h3><a href="https://arxiv.org/abs/2611.32223">Beyond Autoregression: Diffusion Language Model is All Analog In-Memory Computing Need</a></h3>
          <p>On a 16-chip eFlash system, diffusion language models tolerated 1.4–3× as much weight noise as comparable autoregressive models.</p>
          <p class="paper-credit">Equal contribution with Yubing Ye.</p>
        </div>
      </li>
      <li>
        <div class="paper-venue">ASP-DAC <span>2027</span></div>
        <div>
          <h3><a href="https://arxiv.org/abs/2609.00955">ASSERT: Adaptive Stochastic Sampling for Robust Diffusion Models on Analog Compute-in-Memory Hardware</a></h3>
          <p>ASSERT varies stochasticity across denoising steps to reduce the effect of persistent hardware noise on generated images.</p>
          <div class="paper-links"><a href="https://easychair.org/smart-program/ASP-DAC2027/2027-01-28.html#talk:329561">Conference program</a></div>
        </div>
      </li>
    </ul>
  </section>

  <section aria-labelledby="project-heading">
    <div class="section-heading">
      <h2 id="project-heading">Open-source research</h2>
      <a href="{{ '/projects/' | relative_url }}">All projects <span aria-hidden="true">↗</span></a>
    </div>
    <div class="worlddraft">
      <div>
        <h3>WorldDraft</h3>
        <p>When a word spans several tokens, a parallel drafter predicts its ending before it sees the beginning. WorldDraft uses word-continuation counts to guide those guesses across languages.</p>
        <div class="paper-links"><a href="{{ '/worlddraft-page/' | relative_url }}">Explore the demo</a><a href="https://github.com/Kissmetothemoon/WorldDraft">Code</a></div>
      </div>
      <figure class="draft-chart">
        <figcaption>Telugu decoding speedup <small>Qwen3-8B · single request</small></figcaption>
        <div class="chart-row"><div>DFlash <strong>1.08×</strong></div><div class="chart-track" aria-hidden="true"><i style="width: 60%"></i></div></div>
        <div class="chart-row"><div>+ WorldDraft <strong>1.62×</strong></div><div class="chart-track" aria-hidden="true"><i style="width: 90%"></i></div></div>
      </figure>
    </div>
    <p class="related-work">I also work on <a href="{{ '/projects/setcommit/' | relative_url }}">parallel token commitment</a>, <a href="https://arxiv.org/abs/2605.11800">expert routing</a>, and <a href="https://arxiv.org/abs/2607.29076">KV cache protection</a>.</p>
  </section>

  <section aria-labelledby="contributions-heading">
    <div class="section-heading">
      <h2 id="contributions-heading">Open-source contributions</h2>
      <a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3AKissmetothemoon+-user%3AKissmetothemoon&amp;type=pullrequests">All merged upstream PRs <span aria-hidden="true">↗</span></a>
    </div>
    <ul class="paper-list">
      <li>
        <div class="paper-venue">Merged PR <span>#4722</span></div>
        <div>
          <h3><a href="https://github.com/huggingface/sentence-transformers/pull/4722">Sentence Transformers</a></h3>
          <p>Fixed an MS MARCO training example that could use the same passage as both a positive and a hard negative for one query.</p>
        </div>
      </li>
      <li>
        <div class="paper-venue">Merged PR <span>#2019</span></div>
        <div>
          <h3><a href="https://github.com/EvolvingLMMs-Lab/lmms-eval/pull/2019">lmms-eval</a></h3>
          <p>Documented how to interpret evaluation logs: a single text answer is stored as a string in JSONL, but the scorer receives a list.</p>
        </div>
      </li>
    </ul>
  </section>

  <section class="home-notes" aria-labelledby="notes-heading">
    <div class="section-heading">
      <h2 id="notes-heading">Research notes</h2>
      <div class="profile-links"><a href="{{ '/blog/' | relative_url }}">All posts <span aria-hidden="true">↗</span></a><a href="{{ '/feed.xml' | relative_url }}">RSS</a></div>
    </div>
    <ul>{% for post in site.posts limit: 3 %}
      <li><time datetime="{{ post.date | date: '%Y-%m-%d' }}">{{ post.date | date: '%b %Y' }}</time><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></li>
    {% endfor %}</ul>
  </section>

  <footer class="home-contact" aria-labelledby="social-profiles">
    <div class="section-heading"><h2 id="social-profiles">Social profiles</h2></div>
    <p>Outside the lab, I enjoy photography.</p>
    <nav class="profile-links" aria-labelledby="social-profiles">
      <a href="https://www.douyin.com/user/MS4wLjABAAAA8cnsA7Uh2KaHoVrkqyjtc7Rtn8PvaF9T3MgYzR6EKIKU6Y5YaC514rhnTFYbHAu5">Douyin · kissmetothemoon</a>
      <a href="{{ site.data.socials.custom_social.url }}">Xiaohongshu</a>
      <a href="https://x.com/kiss_tothemoon">X · @kiss_tothemoon</a>
    </nav>
  </footer>
</div>
