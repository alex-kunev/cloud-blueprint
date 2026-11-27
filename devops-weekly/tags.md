---
layout: page
title: Tags
permalink: /tags/
---
{%- assign all_tags = site.digests | map: "tags" | join: "," | split: "," | uniq | sort -%}
{%- for tag in all_tags %}
## {{ tag }}
{% for d in site.digests reversed -%}
{%- if d.tags contains tag -%}
- {{ d.date | date: "%-d %b %Y" }} — [{{ d.title }}]({{ d.url | relative_url }})
{% endif -%}
{%- endfor %}
{%- endfor %}
