

## Participant materials

<ul>
  {% assign participant_pages = site.pages | where_exp: "page", "page.path contains 'material_for_participants/'" | sort: "path" %}
  {% for page in participant_pages %}
  <li><a href="{{ page.url | relative_url }}">{{ page.path | split: "/" | last | escape }}</a></li>
  {% endfor %}
  {% assign participant_files = site.static_files | where_exp: "file", "file.path contains '/material_for_participants/'" | sort: "path" %}
  {% for file in participant_files %}
  <li><a href="{{ file.url | relative_url }}">{{ file.name | escape }}</a></li>
  {% endfor %}
</ul>

 
--- 
