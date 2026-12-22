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

<h2 class="mt-4">Manuscripts under review</h2>

{% bibliography --group_by none --query @*[status=submitted] %}

<h2 class="mt-5">Journal and conference papers</h2>

{% bibliography --query @*[status!=submitted] %}

</div>
