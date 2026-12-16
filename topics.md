---
layout: page
title: 주제별 글
permalink: /topics/
---

{%- assign order = "척추 질환 바로 알기,치료 안내,재활·운동·생활,학회 발표,나의 논문" | split: "," -%}
<p class="topics-lead">척추 이야기를 주제별로 모았습니다.</p>
<nav class="topics-nav">
{%- for c in order -%}{%- if site.categories[c] -%}<a href="#{{ c | slugify: 'raw' }}">{{ c }} <span>{{ site.categories[c].size }}</span></a>{%- endif -%}{%- endfor -%}
</nav>
{%- for c in order -%}
{%- assign ps = site.categories[c] -%}
{%- if ps -%}
<section class="topic" id="{{ c | slugify: 'raw' }}">
  <h2>{{ c }}</h2>
  <ul class="topic-list">
  {%- for p in ps -%}
    <li><a href="{{ p.url | relative_url }}">{{ p.title | escape }}</a><span class="topic-date">{{ p.date | date: "%Y.%m.%d" }}</span></li>
  {%- endfor -%}
  </ul>
</section>
{%- endif -%}
{%- endfor -%}

{%- assign yt = site.tags["마디마디톡톡"] -%}
{%- if yt -%}
<section class="topic" id="youtube">
  <h2>유튜브 '마디마디톡톡'과 함께 보는 글</h2>
  <ul class="topic-list">
  {%- for p in yt -%}
    <li><a href="{{ p.url | relative_url }}">{{ p.title | escape }}</a><span class="topic-date">{{ p.date | date: "%Y.%m.%d" }}</span></li>
  {%- endfor -%}
  </ul>
</section>
{%- endif -%}
