---
layout: page
title: Projects
permalink: /projects/
---

{%- comment -%}
  Cards build themselves from the `card:` fields in each file in _projects/.
  Order: any project with `pinned: true` first, then everything else newest first (by `date`).
  To add a project: create a new file in _projects/ with a `date:` and a `card:` block. No edits needed here.
{%- endcomment -%}
{%- assign with_cards = site.projects | where_exp: "p", "p.card" -%}
{%- assign pinned = with_cards | where: "pinned", true -%}
{%- assign rest = with_cards | where_exp: "p", "p.pinned != true" | sort: "date" | reverse -%}
{%- assign ordered = pinned | concat: rest -%}

<p class="pj-intro">Hands-on IT work: mainframe systems, networking, and security governance. Each card shows the highlights; open one for the full walkthrough.</p>

<p class="pj-jump"><span>JUMP TO</span>{% for p in ordered %}<a href="#{{ p.card.code | downcase }}">{{ p.title }}</a>{% endfor %}</p>

{% for p in ordered %}{% include project-card.html project=p %}
{% endfor %}
