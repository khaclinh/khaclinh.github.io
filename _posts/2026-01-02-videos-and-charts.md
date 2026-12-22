---
layout: post
title: "Embedding videos and interactive charts"
date: 2026-01-02
description: A template post showing how to embed videos and data visualizations
tags: tutorial visualization
categories: stories
chart:
  plotly: true
---

Markdown posts in this site can include videos, interactive charts, math, code, and more.
Copy this post as a starting point and delete what you don't need.

## Video

Embed a YouTube/Vimeo video (use the `embed` URL), or a local file placed under `assets/video/`:

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0">
        {% include video.liquid path="https://www.youtube.com/embed/jNQXAC9IVRw" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    For a local file: <code>{% raw %}{% include video.liquid path="assets/video/demo.mp4" class="img-fluid rounded z-depth-1" controls=true %}{% endraw %}</code>
</div>

## Interactive charts

### From a data file

This chart is drawn with [Plotly](https://plotly.com/javascript/) from
[`data.json`]({{ '/data.json' | relative_url }}) in the repository root, so it updates whenever you push a new
version of the file. Hover over the bars to see the values.

<div id="scenario-chart" style="height: 380px;"></div>
<script>
  window.addEventListener("load", async () => {
    const rows = await (await fetch("{{ '/data.json' | relative_url }}")).json();
    const items = [...new Set(rows.map((r) => r.item))];
    const traces = items.map((item) => {
      const sel = rows.filter((r) => r.item === item);
      return { type: "bar", name: item, x: sel.map((r) => r.user), y: sel.map((r) => r.score) };
    });
    const color = getComputedStyle(document.body).color;
    Plotly.newPlot(
      "scenario-chart",
      traces,
      {
        barmode: "stack",
        xaxis: { type: "category", title: { text: "Setting" } },
        yaxis: { title: { text: "Score (%)" } },
        paper_bgcolor: "rgba(0,0,0,0)",
        plot_bgcolor: "rgba(0,0,0,0)",
        font: { color },
        margin: { t: 20 },
      },
      { responsive: true },
    );
  });
</script>

### From Python

Make a figure with Plotly in Python, export it with `print(fig.to_json())`, and paste the JSON into a
fenced code block whose language is `plotly`:

```plotly
{
  "data": [
    {"type": "scatter", "mode": "lines+markers", "name": "baseline", "x": [1, 2, 3, 4, 5], "y": [41.2, 44.8, 46.1, 47.0, 47.3]},
    {"type": "scatter", "mode": "lines+markers", "name": "ours", "x": [1, 2, 3, 4, 5], "y": [43.5, 48.2, 50.9, 52.4, 53.1]}
  ],
  "layout": {"xaxis": {"title": {"text": "epoch"}}, "yaxis": {"title": {"text": "mAP"}}, "margin": {"t": 20}}
}
```

## Math

Inline math like $$\mathcal{L} = \sum_i \ell(f(x_i), y_i)$$ and display math:

$$
\hat{\theta} = \arg\min_\theta \; \mathbb{E}_{(x, y) \sim \mathcal{D}} \left[ \ell(f_\theta(x), y) \right]
$$

More examples (Plotly, ECharts, Chart.js, Jupyter notebooks, diagrams, galleries, ...) are in the
[al-folio sample posts](https://github.com/alshedivat/al-folio/tree/main/_posts).
