---
layout: default
title: Branching and merging with Git

---

# Participant materials

The [live command log]({{ '/material_for_participants/command.log' | relative_url }}) updates as commands are run during the workshop.

{% assign participant_pages = site.pages | where_exp: "page", "page.path contains 'material_for_participants/'" | sort: "path" %}
{% for page in participant_pages %}
## {{ page.path | split: "/" | last | remove: ".md" | replace: "_", " " | escape }}

<div class="participant-content">
  {{ page.content | markdownify }}
</div>
{% endfor %}

<script>
  document.querySelectorAll(".participant-content input[type='checkbox']").forEach((checkbox) => {
    checkbox.disabled = false;
  });
</script>
