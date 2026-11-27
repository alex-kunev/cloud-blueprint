---
layout: page
title: Archive
permalink: /archive/
---
{%- assign by_year = site.digests | reverse | group_by_exp: "d", "d.date | date: '%Y'" -%}
{%- for year in by_year %}
## {{ year.name }}
{% for d in year.items -%}
- {{ d.date | date: "%-d %b" }} — [{{ d.title }}]({{ d.url | relative_url }})
{% endfor %}
{%- endfor %}
