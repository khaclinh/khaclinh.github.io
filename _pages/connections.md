---
layout: page
published: false # connections page hidden for now; delete this line to show it again
permalink: /connections/
title: connections
description: People I work with and have worked with. Closer and larger nodes mean closer collaboration.
nav: true
nav_order: 3
---

<!-- People, tiers and links are defined in _data/connections.yml -->

<div id="connections-legend" class="connections-legend"></div>
<div id="connections-graph" class="connections-graph" role="img" aria-label="Graph of research and professional connections"></div>
<div id="connections-tooltip" class="connections-tooltip" hidden></div>
<p class="connections-hint">Hover over a person for details, click to open their profile, drag to rearrange.</p>

<h2 class="mt-4">People</h2>

<div class="connections-people">
{% assign tier_names = "Main supervisors,Close collaborators,Collaborators,Former collaborators" | split: "," %}
{% comment %} Only tiers 1-3 are listed as text; tier 4 appears in the graph only. {% endcomment %}
  {% for t in (1..3) %}
  {% assign tier_people = site.data.connections.people | where: "tier", t %}
  {% if tier_people.size > 0 %}
    <h3 class="connections-tier">{{ tier_names[forloop.index0] }}</h3>
    <ul class="connections-list">
      {% for p in tier_people %}
        <li>
          {% capture person_name %}{% if p.highlight %}<strong>{{ p.name }}</strong>{% else %}{{ p.name }}{% endif %}{% endcapture %}
          {% if p.url %}<a href="{{ p.url }}" target="_blank" rel="noopener noreferrer">{{ person_name }}</a>{% else %}{{ person_name }}{% endif %}
          {%- if p.role != "" %}, {{ p.role }}{% endif %}
          {%- if p.relation %} <span class="connections-relation">({{ p.relation }})</span>{% endif %}
        </li>
      {% endfor %}
    </ul>
  {% endif %}
{% endfor %}
</div>

<style>
  .connections-graph {
    width: 100%;
    height: 620px;
    border: 1px solid var(--global-divider-color);
    border-radius: 8px;
    overflow: hidden;
  }
  .connections-graph svg {
    display: block;
    cursor: grab;
  }
  .connections-graph .node {
    cursor: pointer;
  }
  .connections-graph text {
    fill: var(--global-text-color);
    font-size: 12px;
    pointer-events: none;
    paint-order: stroke;
    stroke: var(--global-bg-color);
    stroke-width: 3px;
  }
  .connections-graph text.highlight {
    font-weight: 700;
    font-size: 13px;
  }
  .connections-graph text.me {
    font-weight: 700;
    font-size: 15px;
  }
  .connections-legend {
    display: flex;
    flex-wrap: wrap;
    gap: 0.4rem 1.2rem;
    margin-bottom: 0.6rem;
    font-size: 0.9rem;
  }
  .connections-legend span::before {
    content: "";
    display: inline-block;
    width: 0.8em;
    height: 0.8em;
    margin-right: 0.4em;
    border-radius: 50%;
    background: var(--swatch);
    vertical-align: -0.05em;
  }
  .connections-tooltip {
    position: fixed;
    z-index: 1000;
    max-width: 280px;
    padding: 0.5rem 0.7rem;
    border-radius: 6px;
    background: var(--global-card-bg-color, var(--global-bg-color));
    color: var(--global-text-color);
    border: 1px solid var(--global-divider-color);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.15);
    font-size: 0.85rem;
    pointer-events: none;
  }
  .connections-hint {
    font-size: 0.85rem;
    color: var(--global-text-color-light);
    margin-top: 0.4rem;
  }
  .connections-tier {
    font-size: 1.1rem;
    margin-top: 1rem;
  }
  .connections-list {
    margin-bottom: 0.5rem;
  }
  .connections-relation {
    color: var(--global-text-color-light);
  }
</style>

<script src="https://cdn.jsdelivr.net/npm/d3@7.9.0/dist/d3.min.js"></script>
<script>
  (function () {
    const data = {{ site.data.connections | jsonify }};
    const container = document.getElementById("connections-graph");
    const tooltip = document.getElementById("connections-tooltip");
    if (!container || typeof d3 === "undefined") return;

    const palette = {
      current: "#1f77b4",
      former: "#9aa5b1",
    };
    const color = (g) => palette[g] || "#7f7f7f";

    const legend = document.getElementById("connections-legend");
    const groupOrder = Object.keys(data.groups || {});
    const usedGroups = [...new Set(data.people.map((p) => p.group))].sort((a, b) => groupOrder.indexOf(a) - groupOrder.indexOf(b));
    legend.innerHTML = usedGroups
      .map((g) => `<span style="--swatch:${color(g)}">${(data.groups && data.groups[g]) || g}</span>`)
      .join("");

    // Visual encoding per tier: distance from center (fraction of available radius), node radius, line width
    const tierRadius = { 1: 0.3, 2: 0.52, 3: 0.72, 4: 0.92 };
    const tierNode = { 1: 15, 2: 12, 3: 10, 4: 7 };
    const tierLine = { 1: 5, 2: 3.5, 3: 2.2, 4: 1.2 };

    const me = { id: "__me", name: data.me.name, tier: 0, me: true };
    const nodes = [me, ...data.people.map((p) => ({ ...p }))];
    const byId = new Map(nodes.map((n) => [n.id, n]));
    const links = data.people.map((p) => ({ source: "__me", target: p.id, tier: p.tier, primary: true }));
    (data.links || []).forEach(([a, b]) => {
      if (byId.has(a) && byId.has(b)) links.push({ source: a, target: b, primary: false });
    });

    const width = container.clientWidth;
    const height = container.clientHeight;
    const maxR = Math.min(width, height) / 2 - 40;

    // Each group gets an angular sector proportional to its size, so affiliations stay clustered;
    // within a sector people are spread evenly, closest tiers first.
    let angle = -Math.PI / 2;
    usedGroups.forEach((g) => {
      const members = nodes.filter((n) => n.group === g).sort((a, b) => a.tier - b.tier);
      const span = (2 * Math.PI * members.length) / data.people.length;
      members.forEach((n, i) => {
        const a = angle + ((i + 0.5) * span) / members.length;
        const r = tierRadius[n.tier] * maxR;
        n.tx = Math.cos(a) * r;
        n.ty = Math.sin(a) * r;
        n.x = n.tx;
        n.y = n.ty;
      });
      angle += span;
    });

    const svg = d3.select(container).append("svg").attr("width", width).attr("height", height).attr("viewBox", [-width / 2, -height / 2, width, height]);
    const zoomLayer = svg.append("g");
    svg.call(
      d3
        .zoom()
        .scaleExtent([0.5, 3])
        .on("zoom", (event) => zoomLayer.attr("transform", event.transform)),
    );

    zoomLayer
      .append("g")
      .attr("fill", "none")
      .attr("stroke", "var(--global-divider-color)")
      .attr("stroke-dasharray", "3 5")
      .selectAll("circle")
      .data([1, 2, 3, 4])
      .join("circle")
      .attr("r", (t) => tierRadius[t] * maxR);

    const link = zoomLayer
      .append("g")
      .selectAll("line")
      .data(links)
      .join("line")
      .attr("stroke", (d) => (d.primary ? "var(--global-theme-color)" : "var(--global-text-color-light)"))
      .attr("stroke-opacity", (d) => (d.primary ? 0.55 : 0.3))
      .attr("stroke-width", (d) => (d.primary ? tierLine[d.tier] : 1))
      .attr("stroke-dasharray", (d) => (d.primary ? null : "4 3"));

    const node = zoomLayer
      .append("g")
      .selectAll("g")
      .data(nodes)
      .join("g")
      .attr("class", "node")
      .style("cursor", (d) => (d.url ? "pointer" : "default"));

    node
      .append("circle")
      .attr("r", (d) => (d.me ? 22 : tierNode[d.tier]))
      .attr("fill", (d) => (d.me ? "var(--global-theme-color)" : color(d.group)))
      .attr("stroke", (d) => (d.me || d.highlight ? "var(--global-text-color)" : "var(--global-bg-color)"))
      .attr("stroke-width", (d) => (d.me || d.highlight ? 2.5 : 1.5));

    node
      .append("text")
      .attr("class", (d) => (d.me ? "me" : d.highlight ? "highlight" : ""))
      .attr("text-anchor", "middle")
      .attr("dy", (d) => (d.me ? 38 : tierNode[d.tier] + 14))
      .text((d) => d.name);

    const showTip = (event, d) => {
      if (d.me) return;
      tooltip.innerHTML = `<strong>${d.name}</strong>${d.role ? `<br>${d.role}` : ""}${d.relation ? `<br><em>${d.relation}</em>` : ""}`;
      tooltip.hidden = false;
      moveTip(event);
    };
    const moveTip = (event) => {
      tooltip.style.left = `${event.clientX + 14}px`;
      tooltip.style.top = `${event.clientY + 14}px`;
    };
    node
      .on("mouseenter", showTip)
      .on("mousemove", moveTip)
      .on("mouseleave", () => (tooltip.hidden = true))
      .on("click", (event, d) => {
        if (d.url && !event.defaultPrevented) window.open(d.url, "_blank", "noopener");
      });

    const simulation = d3
      .forceSimulation(nodes)
      .force(
        "link",
        d3
          .forceLink(links)
          .id((d) => d.id)
          .distance((d) => (d.primary ? tierRadius[d.tier] * maxR : 60))
          .strength((d) => (d.primary ? 0.05 : 0.02)),
      )
      .force("charge", d3.forceManyBody().strength(-120))
      .force("collide", d3.forceCollide().radius((d) => (d.me ? 50 : tierNode[d.tier] + 22)))
      .force("x", d3.forceX((d) => (d.me ? 0 : d.tx)).strength(0.5))
      .force("y", d3.forceY((d) => (d.me ? 0 : d.ty)).strength(0.5))
      .on("tick", () => {
        link
          .attr("x1", (d) => d.source.x)
          .attr("y1", (d) => d.source.y)
          .attr("x2", (d) => d.target.x)
          .attr("y2", (d) => d.target.y);
        node.attr("transform", (d) => `translate(${d.x},${d.y})`);
      });
    me.fx = 0;
    me.fy = 0;

    node.call(
      d3
        .drag()
        .filter((event, d) => !d.me)
        .on("start", (event, d) => {
          if (!event.active) simulation.alphaTarget(0.3).restart();
          d.fx = d.x;
          d.fy = d.y;
        })
        .on("drag", (event, d) => {
          d.fx = event.x;
          d.fy = event.y;
        })
        .on("end", (event, d) => {
          if (!event.active) simulation.alphaTarget(0);
          d.fx = null;
          d.fy = null;
        }),
    );
  })();
</script>
