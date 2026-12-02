---
layout: about
title: About
permalink: /
subtitle:

profile:
  align: right
  image: profile2.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Email: <a href="mailto:w3miller@ucsd.edu">w3miller@ucsd.edu</a></p>
    <p>Office: HSS 4084</p>

news: false # includes a list of news items
selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page
---

I am a third year PhD student in mathematics at the University of California, San Diego. Today is day <span data-local-days="2024-09-23">{% assign phd_start = "2024-09-23" | date: "%s" | plus: 0 %}{% assign phd_now = "now" | date: "%s" | plus: 0 %}{{ phd_now | minus: phd_start | divided_by: 86400 | floor }}</span> of my PhD.

My advisor is [Brendon Rhoades](https://mathweb.ucsd.edu/~bprhoades/).

My research interests are in algebraic combinatorics. Most of my work has been in graded Ehrhart theory and representation-theoretic aspects of Coxeter–Catalan theory.

When I'm not doing math, I cook, play [chess](https://www.chess.com/member/atropos7){% assign chess_record = site.data.chess.total_record %}{% if chess_record.games %} ({{ chess_record.games_pretty }} games and counting){% endif %}, and play piano. {% assign reading = site.data.reading.books %}{% if reading != blank %}{% assign today = "now" | date: "%s" | plus: 0 %}I am currently reading {% for book in reading %}{% unless forloop.first %}{% if forloop.last %}{% if forloop.length > 2 %},{% endif %} and {% else %}, {% endif %}{% endunless %}[*{{ book.title }}*]({{ book.link }}){% if book.started != '' %}{% assign shelved = book.started | date: "%s" | plus: 0 %}{% assign book_days = today | minus: shelved | divided_by: 86400 | floor | plus: 1 %} (<span data-local-days="{{ book.started }}" data-local-days-offset="1" data-local-days-format="for">for {{ book_days }} day{% unless book_days == 1 %}s{% endunless %}</span>){% endif %}{% endfor %}, according to [Goodreads](https://www.goodreads.com/user/show/109451240-weston).{% else %}I keep a [reading list](https://www.goodreads.com/user/show/109451240-weston) on Goodreads.{% endif %}

<div class="demos-section">
<h2><a href="{{ '/demos/' | relative_url }}">Demos</a></h2>

<p>Each of my papers has an interactive companion that runs its construction on an example you choose.</p>

<div class="demo-figures">
  <a class="demo-figure" href="{{ '/graph-demos/' | relative_url }}">
    <figure>
      <svg viewBox="0 0 100 60" aria-hidden="true">
        <g stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="round">
          <path class="draw" pathLength="100" d="M20 15 L80 15 M20 15 L20 45 M80 15 L80 45 M20 45 L80 45 M20 15 L80 45"/>
          <path class="draw" pathLength="100" d="M20 15 Q50 2 80 15"/>
        </g>
        <g class="nodes" fill="currentColor">
          <circle cx="20" cy="15" r="4"/><circle cx="80" cy="15" r="4"/>
          <circle cx="20" cy="45" r="4"/><circle cx="80" cy="45" r="4"/>
        </g>
      </svg>
      <figcaption><span class="demo-title">Hypersimplex harmonics.</span> Draw a loopless multigraph and compute its factorization in the harmonic algebra.</figcaption>
    </figure>
  </a>

  <a class="demo-figure" href="{{ '/cayley/' | relative_url }}">
    <figure>
      <svg viewBox="0 0 100 60" aria-hidden="true">
        <g stroke="currentColor" stroke-width="2" fill="none" stroke-linecap="round">
          <path class="draw" pathLength="100" d="M50 8 L22 28 M50 8 L78 28 M22 28 L12 52 M22 28 L36 52 M78 28 L88 52"/>
        </g>
        <g class="nodes" fill="currentColor">
          <circle cx="50" cy="8" r="4"/><circle cx="22" cy="28" r="4"/><circle cx="78" cy="28" r="4"/>
          <circle cx="12" cy="52" r="4"/><circle cx="36" cy="52" r="4"/><circle cx="88" cy="52" r="4"/>
        </g>
      </svg>
      <figcaption><span class="demo-title">Cayley's formula.</span> Choose a labelled tree and see its corresponding cyclic embedding, cyclic factorization, and distinguished subword.</figcaption>
    </figure>
  </a>

  <a class="demo-figure" href="{{ '/rational-catalan/' | relative_url }}">
    <figure>
      <svg viewBox="0 0 100 60" aria-hidden="true">
        <path d="M5 55 L95 5" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3 3" opacity="0.45"/>
        <path class="draw" pathLength="100" d="M5 55 V30 H27.5 V17.5 H50 V12 H72.5 V5 H95" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linejoin="round" stroke-linecap="round"/>
      </svg>
      <figcaption><span class="demo-title">Rational Catalan numbers.</span> Compute traces and Catalan numbers for any complex reflection group.</figcaption>
    </figure>
  </a>

  <a class="demo-figure" href="{{ '/ehrhart/' | relative_url }}">
    <figure>
      <svg viewBox="0 0 100 60" aria-hidden="true">
        <g fill="var(--global-text-color)" opacity="0.28">
          <circle cx="14" cy="52" r="1.4"/><circle cx="36" cy="52" r="1.4"/><circle cx="58" cy="52" r="1.4"/><circle cx="80" cy="52" r="1.4"/>
          <circle cx="14" cy="30" r="1.4"/><circle cx="36" cy="30" r="1.4"/><circle cx="58" cy="30" r="1.4"/><circle cx="80" cy="30" r="1.4"/>
          <circle cx="14" cy="8" r="1.4"/><circle cx="36" cy="8" r="1.4"/><circle cx="58" cy="8" r="1.4"/><circle cx="80" cy="8" r="1.4"/>
        </g>
        <path class="draw" pathLength="100" d="M14 52 L80 52 L36 8 Z" fill="none" stroke="currentColor" stroke-width="2" stroke-linejoin="round"/>
        <g class="nodes" fill="currentColor">
          <circle cx="14" cy="52" r="3.4"/><circle cx="36" cy="52" r="3.4"/>
          <circle cx="58" cy="52" r="3.4"/><circle cx="80" cy="52" r="3.4"/>
          <circle cx="36" cy="30" r="3.4"/><circle cx="58" cy="30" r="3.4"/>
          <circle cx="36" cy="8" r="3.4"/>
        </g>
      </svg>
      <figcaption><span class="demo-title">Ehrhart theory.</span> Draw your own lattice polygon and watch its counting polynomial appear.</figcaption>
    </figure>
  </a>
</div>
</div>
