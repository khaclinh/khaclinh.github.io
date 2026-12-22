---
layout: page
permalink: /publications/
title: publications
description: Publications in reversed chronological order.
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

See also my [Google Scholar](https://scholar.google.com/citations?user=FtcBjx8AAAAJ) profile.

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% comment %}
Manuscripts under review are hidden for now (entries with status = {submitted} in _bibliography/papers.bib).
To show them again, delete this comment block's opening and closing tags (the lines with "comment" and "endcomment").
<h2 class="mt-4">Manuscripts under review</h2>

{% bibliography --group_by none --query @*[status=submitted] %}

<h2 class="mt-5">Journal and conference papers</h2>
{% endcomment %}

{% bibliography --query @*[status!=submitted] %}

</div>
