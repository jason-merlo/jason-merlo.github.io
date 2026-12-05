---
layout: page
permalink: /publications/
title: Publications & Talks
description:
years: [2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019]
nav: true
nav_order: 1
---

<!-- _pages/publications.md -->

<div class="publications">
  <ol class="bibliography" style="list-style: none; padding: 0;">
    <li>
      <div class="abbr">
        <abbr class="badge" style="margin-right: 10px;">
          <a href="https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}" target="_blank" rel="noopener">Google Scholar</a>
        </abbr>
        <abbr class="badge" style="margin-right: 10px;">
          <a href="https://ieeexplore.ieee.org/author/37087102280" target="_blank" rel="noopener">IEEE Xplore</a>
        </abbr>
        <abbr class="badge" style="margin-right: 10px;">
          <a href="https://arxiv.org/search/?query=Jason+M.+Merlo&searchtype=author" target="_blank" rel="noopener">arXiv</a>
        </abbr>
        <abbr class="badge" style="margin-right: 10px;">
          <a href="https://orcid.org/{{ site.data.socials.orcid_id }}" target="_blank" rel="noopener">ORCiD</a>
        </abbr>
      </div>
    </li>
  </ol>
</div>



<div class="publications">

{%- for y in page.years %}

  <!-- <h2 class="year">{{y}}</h2> -->

{% bibliography -f {{ site.scholar.bibliography }} -q @*[year={{y}}]* %}
{% endfor %}

</div>
